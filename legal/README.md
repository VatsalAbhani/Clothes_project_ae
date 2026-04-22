# Legal

Holds trademark filings, licence documents, VAT registration, customer-facing policies, and contracts.

## Expected contents

- `tm-filings/` — UAE Class 25 + 35, UK / EU / US filings (Year 2).
- `licence/` — IFZA trade licence, FTA VAT certificate, Dubai Customs importer code.
- `contracts/` — sourcing agent agreement, print illustrator commission, photographer & model releases, factory POs, freelancer agreements.
- `policies/` — T&Cs, 14-day distance-sales return policy (UAE consumer protection), PDPL-aligned privacy policy, cookie banner text, shipping policy.

## Do not commit

- Unredacted contracts with counterparty PII.
- Signed copies with signatures visible.
- Bank details, account numbers, or IDs.

Use `/legal/` for drafts and redacted finals only. Fully signed originals live in the founder's password-protected cloud folder, not in git. The `.gitignore` already excludes `/legal/signed/` and `/legal/**/unredacted/`.
