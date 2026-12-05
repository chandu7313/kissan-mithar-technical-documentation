# Security Considerations

This document describes security design at a level suitable for public discussion. It omits configuration values, key names and infrastructure identifiers.

## Authentication

| Actor | Mechanism |
| --- | --- |
| Farmers | Phone number + SMS one-time password; JWT issued on success |
| Staff | Email/password (bcrypt-hashed) or email OTP; JWT with a separate expiry policy |
| Services | HMAC-SHA256 signature over service name, timestamp, HTTP method and path, verified by the receiving service |

Controls:

- OTPs expire, are single-use and track attempts.
- OTP issuance is limited per phone/email and per IP; verification and login have their own limits.
- Logout and authentication events are written to an audit log.

## Authorization

- **Deny by default.** Every route group is mapped to a policy; a route without an explicit grant is refused.
- **Central RBAC catalogue.** Ten business roles, `module.action` permissions, field policies and data scopes, defined once and copied into each service and the web console by a generator. CI fails if any copy drifts.
- **Guard-rails.** Certain permissions can be granted only by the founder role, and the super-admin role cannot be modified.
- **District scope.** Staff assigned to districts see only their districts' records; the gateway resolves the scope and forwards it.
- **Server-side enforcement.** The web console hides navigation the user cannot use, but the gateway and services enforce access regardless of the client.
- **Access audit.** Authorization decisions on sensitive actions are logged with the caller and client IP.

## Trust boundaries

```mermaid
flowchart LR
    C["Client<br/>(untrusted)"] -->|JWT| GW["Gateway<br/>verifies token, strips client x-user-* headers"]
    GW -->|"signed + verified context"| S["Domain services<br/>verify signature"]
    S -->|signed| ML["ML service<br/>verifies signature"]
    Q["SQS message"] -->|signed batch| N["Notification consumer<br/>drops forged messages"]
```

- Client-supplied identity headers are never forwarded; services trust user context only on signed gateway requests.
- The client IP header is honoured only on signed requests, preventing rate-limit evasion by header spoofing.
- Queue messages are signed, and the consumer drops messages that fail verification.

## Transport and edge

- HTTPS for all public traffic, terminated at API Gateway.
- CORS restricted to an explicit list of allowed headers and configured origins.
- Helmet security headers on every Express service.

## Abuse protection

- Rate limits by caller class (staff, farmers, anonymous) with Redis-backed counters so limits hold across Lambda instances.
- Assistant usage limits: burst, daily messages, daily tokens per farmer, and a shared guest cap to control LLM cost.

## Data protection

- Passwords stored only as bcrypt hashes.
- Production and demo data are separated by a data-environment flag; demo data can be removed by batch.
- Media is stored in a managed CDN; personal data stays in the managed PostgreSQL instance.
- Secrets are held in the CI secret store and injected at deploy time, not committed to images.

## Agronomic safety

- Assistant answers about treatments rely on structured tools and curated knowledge rather than free-form generation.
- ML outputs are decision support; expert review is part of the request workflows.
