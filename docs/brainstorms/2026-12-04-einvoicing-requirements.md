# E-invoicing identifiers: value objects for Peppol, national e-invoicing addresses and EN 16931 codes

Date: 2026-12-04 (UTC). Status: approved direction (the owner: "поисследуй, запланируй и сделай"; first of three
packages, then vo-crypto, then vo-postal). Research with every quote, URL, licence and access time:
`step-einvoicing-research.md` (session scratchpad; the plan's Task 0 moves what it needs into
`docs/sources/EINVOICING.md`).

## Why

EU e-invoicing becomes mandatory between 2026 and 2028 (Poland KSeF from February 2026, France from September 2026,
Belgium B2B 2026, Germany in stages to 2028), and Peppol is the common delivery network. A B2B biller, a partner-payout
platform or a marketplace has to store and validate the recipient's electronic address, the national routing ids and
the invoice's codes. Each project writes a regex today. A developer should type a property as `LeitwegId`,
`KsefNumber` or `Peppol\ParticipantIdentifier` and get validation, decoded parts and every existing bridge for free.

## Decision: a new package `msstc4php/vo-einvoicing`

Namespace `MSSTC4PHP\ValueObject\EInvoicing\`, PHP 8.4, `msstc4php/vo-base ^1.4`, plus `msstc4php/vo-einvoicing-doctrine`
(ORM + ODM types, `einv_<cc>_<snake_name>` / `einv_<snake_name>`). No dependency on vo-organisations: a Peppol
participant value is opaque to this package (the scheme says which national number it is; validating that number is
the caller's job with vo-organisations). *(Designer's call.)*

## Rules (the family's, unchanged)

- Checksums and structural rules only from official sources (standards body, regulator, tax authority, OpenPeppol,
  KoSIT, Agenzia delle Entrate, the Polish Ministry of Finance, DGFiP, the European Commission). Otherwise format only.
- Never refuse a still-valid value; a check found later becomes report-only in a minor.
- `__toString()` / `jsonSerialize()` give the full canonical value; `formatted()` where a printed form is published.
- Exception messages carry no part of the input, not even its length. Factories never pick silently.
- Licensed or third-party tables are not embedded; no online lookups (Peppol SML/SMP, IPA, KSeF API).
- These are addresses and document ids, not personal data; no `masked()` *(designer's call)*.

## Catalogue

E = check enforced, R = report-only check, F = format only.

| Class | Identifier | Branch | Official source |
|---|---|---|---|
| `Peppol\ParticipantIdentifier` | `<ICD>:<value>`, value 1–130 of `[A-Za-z0-9._~-]`; optional `iso6523-actorid-upis::` prefix accepted and dropped; case-insensitive equality | F; never refuses an unknown, deprecated or removed scheme | OpenPeppol Policy for use of Identifiers v4.4.0 |
| `Peppol\SchemeCode` | ISO/IEC 6523 ICD, 4 digits; `isPeppolExtension()` for 99xx | F | Policy v4.4.0; 6523 RA (archive copy) |
| `En16931\ElectronicAddress` | BT-34/BT-49: EAS scheme + identifier | F | EN 16931 / EC registry |
| `DE\LeitwegId` | 2–12 digits, optional `-` + 1–30 `[A-Z0-9]`, `-NN`; 5–46; upper-cased | **R** (ISO/IEC 7064 MOD 97-10); `fromParts()` computes it; `stateCode()`, `coarseAddress()`, `fineAddress()` | KoSIT Format-Spezifikation v2.0.2 |
| `DE\Geba` | `DE` + 9 digits, optional `-` + 5 digits, optional `.` + 1–8 alphanumerics | F; decoders | KoSIT GEBA Formatspezifikation v1.0.1 |
| `IT\CodiceDestinatario` | 6 (PA office, IPA) or 7 (SdI) `[A-Z0-9]`; constants `0000000`, `XXXXXXX` | F; `isPublicAdministrationOffice()` | Agenzia delle Entrate Allegato A v1.9.1; FatturaPA XSD |
| `PL\KsefNumber` | KSeF 2.0: 35 characters, NIP-date-technical-CRC | **E** (CRC-8, poly 0x07, init 0x00) for 35 chars; the 36-char KSeF 1.0 form accepted, check `null` | MF / CIRF ksef-docs (MIT) |
| `FR\AddressingIdentifier` | SIREN, SIREN_SIRET, SIREN_SIRET_routing, SIREN_suffix; ≤130 | F; decoders | DGFiP Spécifications externes v3.2, Annexes 3 and 7 |
| `FR\RoutingCode` | 1–100 of `[0-9A-Za-z_-]` | F | same |
| `En16931\InvoiceTypeCode` | UNTDID 1001, 1–3 digits | F; constants for the common codes only | EN 16931 |
| `En16931\PaymentMeansCode` | UNTDID 4461, 1–3 alphanumerics | F; constants for the common codes only | EN 16931 |
| `En16931\VatCategoryCode` | UNCL 5305, 1–2 upper-case letters | F; constants for the 9 EN 16931 codes | EN 16931 |
| `En16931\VatExemptionReasonCode` | `VATEX-XX-…` | F; report-only `isListed()` against bundled VATEX v9 code values (EU-owned, CC BY 4.0, attribution) | EC registry |

**Controller rulings (2026-12-04 UTC):**

- `DE\LeitwegId` is R, not E: KoSIT v2.0 changed the check ("Verbessertes Prüfzifferverfahren"); IDs issued under
  v1.x may still be live and must not be refused.
- UNTDID 1001 / 4461 and UNCL 5305 are UN material ("All rights reserved"); the EC's CC BY 4.0 excludes third-party
  material. So no bundled list and no `isListed…()` for them: format plus a few constants (e.g. 380, 381, 384, 389,
  326; 30, 31, 48, 49, 58, 59; the 9 VAT categories), which are facts quoted in EN 16931 usage, not the list.
- The Peppol participant-scheme list and the ICD list are not bundled (no licence stated; dynamic).

**Left out**, with reasons: the KSeF "identyfikator zbiorczy" (structure only as an image); NL OIN, ES DIR3, AT ERB
(no official structure read); BE-specific rules (use `ParticipantIdentifier` with vo-organisations); online checks.

## Doctrine bridge

`vo-einvoicing-doctrine`: one string type per class for ORM and ODM, column length = `MAX_LENGTH`, canonical value
stored. The Symfony bundle's `domain_types` learns the new registrar in a bundle minor.

## Order

Plan → implement (one agent at a time) → review → 0.1.0 (owner creates `msstc4php/vo-einvoicing` and
`msstc4php/vo-einvoicing-doctrine`, then publishes on Packagist) → bridge 0.1.0 → bundle minor → showcase use.
