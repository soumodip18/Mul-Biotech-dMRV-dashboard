# API Security Framework (draft)

## 1. Authentication
- People: OpenID Connect using the Mul OS or company identity provider. No custom password store.
- Services (Prerna's module, Power BI, GIS): separate client credentials with narrow scopes.
- Access tokens last 15 minutes or less; verify signature, issuer, audience and expiry.
- The public static dashboard cannot hold a secret. It needs user sign-in, or a separately approved public aggregate feed.

## 2. Authorization
Roles follow `powerbi_architecture.md` (Admin, Validator, Farm Manager), plus Enumerator, Analyst and Service.

| Action | Enumerator | Farm Manager | Analyst | Validator | Admin | Service |
|---|---|---|---|---|---|---|
| Read project data | Assigned | Assigned | Assigned | Assigned | All | Scoped |
| Submit observations, evidence | Yes | Yes | Yes | No | Yes | Scoped |
| Run calculations | No | No | Yes | No | Yes | No |
| Review calculations | No | No | No | Yes | No | No |
| Manage access | No | No | No | No | Yes | No |

Default deny. Every query is filtered by project on the server. Review statuses stay separate (events: `PENDING`/`VERIFIED`; evidence: `PENDING`/`UNDER_REVIEW`/`ACCEPTED`/`REJECTED`; calculations: `PENDING`/`APPROVED`/`REJECTED`). No self-review on any workflow. Automated validation or quality checks never imply human verification.

## 3. Input validation
- Strict Pydantic models: unknown fields rejected, no text-to-number coercion, NaN and infinity rejected.
- Allow-listed `methodology_id`; server-generated IDs and file names; clients never supply paths.
- `classification` (`MEASURED`, `ESTIMATED`, `SYNTHETIC`) required on every record; `SYNTHETIC` rejected outside `development` and `test`.
- `quality_status` (`NOT_CHECKED`, `PASS`, `WARNING`, `FAIL`) checked before calculation; `FAIL` blocks calculation.
- `units` must be an object with known keys.
- Request body limit 1 MB; uploads 20 MB (proposed).
- Evidence: allow JPEG, PNG, PDF, KML and GeoJSON; check content, not just extension; malware scan; safe XML parsing for KML.
- Parameterised database queries; neutralise spreadsheet formulas in exports.

## 4. Data protection and operations
- TLS everywhere; encrypted database, storage and backups.
- Secrets in the host's secret manager, never in Git. Enable secret scanning.
- CORS allow-list; rate limits per user and client.
- Append-only audit log of writes, reviews, downloads and access changes; no tokens or personal data in logs.
- Back up record files and database together, and test restores.
- Pinned dependencies with vulnerability scanning.
- Personal data is collected by the forms. Retention, consent and obligations under India's DPDP law should be confirmed by a qualified adviser.

## 5. Main risks
| Risk | Control |
|---|---|
| Public repository publishes data | Private API repository; restrict the Pages upload to dashboard files (owner approval) |
| Unreviewed results shown as verified | Return review status everywhere |
| Duplicate records | Lock, unique source reference, idempotency |
| Altered records or evidence | Store and check hashes. Hashes detect change; they are not third-party verification |
| Cross-project access | Server-side scoping with tests |
