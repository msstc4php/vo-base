# Postal codes and addresses: value objects for national postcodes and a composite postal address

Date: 2026-12-04 (UTC). Status: approved direction (the owner: "поисследуй, запланируй и сделай"; third of three
packages after vo-einvoicing and vo-crypto). Research with every quote, URL, terms and access time: `postal-research.md`
(session scratchpad; the plan's Task 0 moves what it needs into `docs/sources/POSTAL.md`).

## Why

KYC, invoices and payouts carry postal addresses. Each project validates the postcode with a regex per country (or not
at all) and stores the address as loose strings. A developer should type a property as `PostalCode` or `PostalAddress`,
get the country's official shape, a canonical form, decoded parts and masking for personal data.

## Decision: a new package `msstc4php/vo-postal`

Namespace `MSSTC4PHP\ValueObject\Postal\`, PHP 8.4, `msstc4php/vo-base ^1.4` (reuses `I18n\CountryCode`,
`Contract\Maskable`), plus `msstc4php/vo-postal-doctrine` (ORM + ODM types for the postcode classes; the composite
address as a JSON/embeddable per the family's codec pattern). *(Designer's call.)*

## Rules (the family's, unchanged)

- Shape rules only from official sources (national postal operators, national authorities, the UPU — an
  intergovernmental organisation — and ISO). Otherwise format only.
- Never refuse a still-valid value: postcode systems change; when a source is old or unclear, the rule is report-only.
- `__toString()` / `jsonSerialize()` give the full canonical value; an address is personal data: `masked()` hides it.
- Exception messages carry no part of the input, not even its length. The country is always required, never guessed.
- No licensed data: no postcode lists, no PAF, no Eircode database, no GeoNames, no UPU tables or examples copied.

## Catalogue

E = shape enforced, R = report-only, F = format only (generic: 1–10 alphanumerics with inner single space or hyphen).

| Class / row | Shape | Branch | Source |
|---|---|---|---|
| `PostalCode` | `of(string, CountryCode)`: applies the country's rule; `matchesNationalFormat(): ?bool`; `masked()` | per country | — |
| `PostalCodeFormat` (internal registry) | per-country pattern, canonical form, branch, source URL | — | — |
| RU, IN, CN, BY | 6 digits | E | Gov. Decree 725 (RU); UPU sheets |
| DE, FR, IT, ES, UA, TR, MX | 5 digits | E | UPU sheets |
| CH, LI, AT, BE | 4 digits | E | UPU sheets; Swiss Post |
| AU | 4 digits | R | Australia Post policy (UPU lists a second unexplained type) |
| `Gb\Postcode` (GB, JE, GG, IM) | the six PAF outward shapes + inward NAA, GIR 0AA; canonical with one space | E shapes; PAF letter positions R | Royal Mail PAF Programmers' Guide; gov.uk ILR (OGL) |
| `Us\ZipCode` (US + territories) | 5 or 5-4 digits, canonical with hyphen | E | USPS FAQ, Pub 28 |
| `Ca\PostalCode` | `ANA NAN`, canonical with space | E (excluded letters not applied) | Canada Post |
| `Nl\Postcode` | 4 digits + 2 letters, canonical `1234 AB`, 0001–0999 accepted | E | Staatscourant 2025-13802 |
| `Ie\Eircode` | 3 + 4 characters, canonical with space | E shape; character set R | eircode.ie |
| `Kz\PostalCode` | 6 digits or `A99A9A9` | E | UPU sheet |
| `Jp\PostalCode`, `Br\Cep`, `Pl\KodPocztowy`, `Se\Postnummer` | 7 / 8 / 5 / 5 digits, separator optional on input, canonical with it | E | Japan Post; Correios; UPU sheets |
| every other country (incl. BQ, HK, GB territories) | generic shape | F | — |
| `PostalAddress` | `country` required; `locality` and `addressLines` (1–4) required; `postalCode`, `dependentLocality`, `administrativeArea` optional; no addressee, no rendering | composite; `masked()` hides lines and dependent locality, keeps only the outward part of the postcode | ISO 19160-4 / UPU S42 as design input only |

**Controller rulings (2026-12-04 UTC):**

1. UPU country sheets are an official source for a format fact; rules are stated in this package's own words with the
   URL and date, quoting at most a few words; no sheet text, table or example is copied (the sheets say "All rights
   reserved").
2. No "countries without postcodes" list is shipped (it would be a UPU table); a postcode is optional in `PostalAddress`
   for every country.
3. AU is report-only; BQ is format only; IN and KZ rest on UPU sheets alone (the operators publish no format text).
4. vo-finance's `QrBillAddress` stays; a later vo-finance minor may add `fromPostalAddress()`.

## Doctrine bridge

`vo-postal-doctrine`: string types for `PostalCode` (stored with the country? — the plan decides: a `PostalCode` needs
its country, so it is stored as `CC:code` or the bridge offers an embeddable), and the codec-based JSON type for
`PostalAddress`, as vo-documents' composite names do. The Symfony bundle's `domain_types` learns the registrar in a
bundle minor.

## Order

Plan → implement (one agent at a time) → review → 0.1.0 (owner creates `msstc4php/vo-postal` and
`msstc4php/vo-postal-doctrine`, publishes on Packagist) → bridge 0.1.0 → bundle minor.
