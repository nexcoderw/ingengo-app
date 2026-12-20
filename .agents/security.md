# Security Rules

Security requirements apply to Dart code, platform configuration, assets, logs, documentation, and commits.

## Secrets and Environment Values

- Never commit `.env`, `.env.production`, access tokens, refresh tokens, API keys, private keys, SMTP credentials, or signing credentials.
- Keep only safe placeholders in example environment files.
- Do not print secrets in terminal output, logs, exceptions, screenshots, fixtures, or commit messages.
- Treat Google client secrets and backend service keys as server-side values. The Flutter client may contain only identifiers intended for public clients.
- If a secret is exposed, stop sharing it, alert the owner privately and require immediate human revocation or rotation. Never repeat the value in a report.

## Authentication and Sessions

- Store tokens only through `SecureStorageService`; never use plain preferences or source constants for credentials.
- Clear local session data after logout, unrecoverable refresh failure, or account invalidation.
- Send bearer tokens only to the configured Ingengo API origin.
- Never place access or refresh tokens in URLs, query parameters, analytics events, or error messages.
- Do not weaken authentication checks to simplify local development.

## Network Requests

- Production API traffic must use HTTPS with a valid certificate.
- Centralize requests through `ApiClient` and endpoint paths through feature route files.
- Apply explicit timeouts when introducing long-running requests.
- Convert transport failures into safe user-facing messages without exposing response headers, stack traces, or server internals.
- Validate uploaded file type and size before sending data, and let the server validate them again.

## User Data

- Collect and display only data required for the active flow.
- Avoid retaining financial or identity data in widget logs, debug output, or unencrypted caches.
- Never expose another user's data through shared state or incorrectly reused controllers.
- Always redact email addresses, IDs, balances, tokens, raw messages and payment references from diagnostics, crash reports, analytics and PR evidence.

## Financial Messages and Account Boundaries

- Request message access only for an explicit user action with a clear purpose. Respect denial and revocation. Never upload unrelated messages or retain raw text beyond the approved flow.
- Treat messages, deep links, platform callbacks and API responses as untrusted. Validate routes, types, lengths, amounts and currencies. Never treat a parsed message as proof of payment.
- Keep Shortcut credentials separate from account tokens. Reveal a new credential only during explicit setup. Never cache it in preferences, include it in links or copy it automatically.
- Enforce authorization on the server. Hiding a button cannot grant or revoke access. Clear account-specific caches and controllers on sign-out or account change and discard late responses from the previous session.
- Never forward credentials across origins on redirects. Do not bypass certificate checks or fall back to insecure storage.
- Prevent repeated submissions while a request is pending. Retry financial writes only under a documented API idempotency contract. Reconcile an uncertain outcome before resubmitting.

## Required Verification

For affected flows, add deterministic tests with synthetic values for expired sessions,
account switching during requests, malformed messages, permission denial, duplicate taps,
failed requests and safe error display. Document remaining device checks by platform.
Keep the PR in draft while required evidence is missing.

## Platform Configuration

- Add native permissions only when a shipped feature requires them.
- Include a clear user-facing usage description for every sensitive iOS permission.
- Restrict Android intent filters and iOS URL schemes to the exact supported routes.
- Remove permissions, deep links, and plugins when their owning feature is deleted.

## Review Checklist

- No secrets or real credentials are present in the diff.
- Authentication tokens use secure storage.
- API calls use the centralized client and configured base URL.
- Errors shown to users contain no sensitive implementation details.
- New dependencies are maintained, necessary, and minimally privileged.
- Native permissions match actual application behavior.
