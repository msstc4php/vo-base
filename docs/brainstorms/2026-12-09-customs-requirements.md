# Customs and excise identifiers: value objects for EORI, MRN, customs office and decision numbers, IOSS, SEED and ARC

Date: 2026-12-09 (UTC). Status: proposed direction (second of the 2027 candidates in `next-packages-research.md`,
session scratchpad; the owner's scope and binding rules came with the brief). Sources were read for this document on
2026-12-09 between 15:12Z and 15:55Z UTC (text only, nothing executed); the plan's Task 0 moves quotes, URLs and
examples into `docs/sources/CUSTOMS.md`.

## Why

Every EU import, export, transit and excise movement is keyed by a handful of identifiers that the Union Customs Code
(UCC) implementing rules and the excise rules define field by field. Commission Implementing Regulation (EU) 2015/2447
(consolidated version 2026-07-01, read via the Publications Office, CELEX `02015R2447-20260701`) gives the EORI number
(Annex 12-01, Title II), the movement reference number MRN (Annex B, D.E. 12 01 001 000, and Annex C), the customs
office code and the decision reference number (Annex A, Title III, DEF-3106 / DEF-3107), the IOSS VAT identification
number and the SEED excise number (Annex B, D.E. 13 16 034 000). Commission Delegated Regulation (EU) 2022/1636
(consolidated 2026-02-12, CELEX `02022R1636-20260212`) gives the EMCS administrative reference code ARC (Annex II, code
list 2) and the customs office reference number (code list 4). Shops, 3PLs, brokers and excise warehouses that write
these into declarations, ICS2 filings, IOSS parcels and e-AD messages keep them as strings checked by a regex, if at
all; Packagist has regex-only EORI checkers (davidvandertuijn/eori, slimad/eori, richbarrett/eori-validator) and no
MRN, ARC, IOSS or SEED value object. A developer should type a property as `Mrn`, `Eori` or
`Excise\AdministrativeReferenceCode` and get the legal text's structure, a canonical form and every existing bridge.

## Decision: a new package `msstc4php/vo-customs`

Namespace `MSSTC4PHP\ValueObject\Customs\`, PHP 8.4, `msstc4php/vo-base ^1.4` (no arithmetic: no bcmath call in this
package), plus `msstc4php/vo-customs-doctrine` (ORM + ODM types `customs_<name>`). The Symfony bundle registers the
bridge later, in vo-base-bundle minors 1.7.0 / 2.6.0 (owner's standard; a follow-up, not part of 0.1.0).

Structure and canonical form only: no network access, no EORI validation service, no SEED or AEO database lookup, no
check-character computation (see "Check characters"), no country-code list, no tariff codes.

## Rules (the family's, unchanged)

- Structure and checks only from a primary text that was actually read: the UCC implementing and delegated rules, the
  excise delegated regulations, the Commission's own customs and one-stop-shop pages. Otherwise format only.
- Never refuse a still-valid value: where two editions of a source differ, the more permissive one decides what is
  accepted; the canonical form follows the newer text. A check found later becomes report-only
  (`hasValid…(): ?bool`, null when no rule applies) in a minor.
- `__toString()` / `jsonSerialize()` give the full canonical value.
- Exception messages carry no part of the input, not even its length. Factories never pick silently: an IOSS number is
  never taken for an intermediary number, and no accessor decodes a field whose meaning depends on an edition the
  string does not carry.
- Licensed or "All rights reserved" tables are not embedded; rules restated in our own words. **Reuse basis for the EU
  texts:** Commission Decision 2011/833/EU on the reuse of Commission documents (CELEX `32011D0833`, read 15:52Z),
  Article 4 (all documents available for reuse, commercial or not, without charge and without application) and
  Article 6(2)(a)-(b) (acknowledge the source, do not distort the meaning). The two small code lists this package
  embeds (MRN procedure identifiers, decision type codes CL-3101) are taken from Regulation 2015/2447 under that basis
  and acknowledged in `NOTICE`. The Commission web pages (EORI page, one-stop-shop page) are quoted as facts only (their
  site legal notice was not read).
- Masking: decided per class (see Masking).

## Catalogue

E = rule enforced, R = report-only, F = format only. "Canonical" is what `__toString()` returns. Every input is
trimmed (space, tab, CR, LF at both ends) and ASCII-upper-cased; an inner space or any other character outside the
class's set is refused.

| Class | Value | Branch | Canonical | Primary source |
|---|---|---|---|---|
| `Eori` | country a2 + identifier an..15 (3–17 chars) | F (no national rule enforced; no check character exists in the EU text) | upper case | 2015/2447 Annex 12-01 Title II "EORI number"; Commission EORI page ("2 letters" + "up to 15 alphanumeric characters") |
| `Mrn` | YY n2, country a2, unique an12, procedure a1, check an1 (18 chars) | F (check character not verified, see below; position 17 accepted as alphanumeric, see "Editions") | upper case | 2015/2447 Annex B D.E. 12 01 001 000 (field table, procedure code list); Annex C (same layout, older code list) |
| `MrnProcedure` (enum) | Annex B field 4 codes A, B, C, D, E, J, K, L, M, P, R, S, T, U, V, W, Z | — | — | 2015/2447 Annex B |
| `CustomsOfficeCode` | country a2 + office an6 (8 chars) | F (the UN/LOCODE + subdivision layout is only "suggested") | upper case | 2015/2447 Annex A Title III DEF-3107 (`BEBRU000`); 2022/1636 Annex II code list 4 COR (`IT0830AB`) |
| `DecisionReferenceNumber` | country a2 + decision type an..4 + reference an..29, at most 35 | F (type code decoded against CL-3101, never enforced) | upper case | 2015/2447 Annex A Title III DEF-3106 and CL-3101 |
| `DecisionType` (enum) | CL-3101 codes (`BTI`, `BOI`, `AEOC`, `AEOS`, `AEOF`, `CVA`, `CGU`, …; Task 0 extracts the full list) | — | — | 2015/2447 Annex A Title III CL-3101 |
| `Vat\IossNumber` | `IM` + ISO numeric MS code n3 + n6 + check digit n1 (12 chars) | F (check digit algorithm unpublished) | upper case | 2015/2447 Annex B D.E. 13 16 034 000 ("IMxxxyyyyyyz"); Commission OSS page |
| `Vat\IntermediaryNumber` | `IN` + n3 + n6 + check digit n1 (12 chars) | F | upper case | Commission OSS page "register" ("INxxxyyyyyyz", "not a VAT number") |
| `Excise\ExciseNumber` | SEED excise number / tax warehouse reference: MS a2 + an11 (13 chars) | F | upper case | 2015/2447 Annex B D.E. 13 16 034 000; Regulation 612/2013 Annex II code list 1 (`PL` + `2005764CL78`); 2022/1636 Annex I (an13) |
| `Excise\AdministrativeReferenceCode` | EMCS ARC: YY n2, MS a2, 16 alphanumerics, check digit n1 (21 chars) | F | upper case | 2022/1636 Annex II code list 2 (current: an15 + movement type an1); Regulation 684/2009 Annex II code list 2 (earlier: an16) |

`MAX_LENGTH` (characters of the longest stored value, every bound sourced): `Eori` 17, `Mrn` 18, `CustomsOfficeCode` 8,
`DecisionReferenceNumber` 35, `IossNumber` 12, `IntermediaryNumber` 12, `ExciseNumber` 13,
`AdministrativeReferenceCode` 21. No owner default is needed.

**Editions (never refuse, never pick).** Two identifiers changed layout between editions that both left valid values
in circulation:

- ARC: Regulation 684/2009 has field 3 an16 then the check digit; Regulation 2022/1636 splits that into an15 plus a
  "type of movement" character (`P` = released for consumption, any other value = duty suspension). Both are
  `\d{2}[A-Z]{2}[A-Z0-9]{16}\d`. A string does not say which edition allocated it, so 0.1 has **no** movement-type
  accessor *(designer's call; cost: users decode position 20 themselves)*.
- MRN: Annex B and Annex C of 2015/2447 share the layout but give letter `M` different meanings (Annex B: transit +
  exit + entry summary declaration; Annex C: proof of Union status / customs goods manifest, which Annex B codes `P`).
  MRNs allocated before the UCC data requirements (NCTS phase 4, pre-2016 ECS) are reported to have no procedure field
  (**not read**: Regulation (EEC) No 2454/93 was not fetched). So position 17 is accepted as any alphanumeric, and the
  only decoding is the explicitly named `procedureUnderAnnexB(): ?MrnProcedure` (null for a character outside the
  Annex B table) next to the raw `procedureCharacter()` *(designer's call, owner ruling 2)*.

**Check characters.** The MRN (an1, "a check digit for the whole MRN"), the ARC (n1) and the IOSS / intermediary number
(`z`, "a check digit") each end in a check character, but none of the texts read gives the algorithm. The ISO 6346-style
MRN computation is reported only by third parties and national documents not on an official host (the Austrian BMF
e-zoll "Prüfungen V3.47" PDF, read 15:44Z, has none). So 0.1 checks only the character class of that position and has
no `hasValidCheck…()` method; Task 0 makes one bounded search of the DG TAXUD functional specifications (NCTS-P5
DDNTA, EMCS FESS, public CIRCABC libraries) and, if an official text with the algorithm is read, adds a report-only
method in that task. Never enforced.

**Country prefixes.** Every a2 field accepts any two letters: `EL` (Greece in excise and VAT), `XI` (Northern
Ireland) and `GB` (UK EORIs and MRNs) occur in real values, and the country list is a Commission regulation that changes
(2020/1470). Accessors return the prefix as written (`countryPrefix(): non-empty-string`); no class maps it to vo-base
`CountryCode` *(designer's call: `EL` / `XI` would need a pick)*. The IOSS / intermediary `xxx` is an ISO numeric code:
`countryOfIdentification(): ?CountryCode` via vo-base `CountryCode::fromNumeric()`, null when vo-base has no such code.

## Masking

| Class | `masked()` | Reason |
|---|---|---|
| `Eori` | yes: country prefix kept, last four of the identifier kept (three when it has 5–8 characters, none when 4 or fewer), the rest `*` | Annex 12-01 Title II type of person `1` = natural person, and D.E. 9 makes publication of points 1–3 (EORI number, name, address) subject to the person's consent: the regulation itself treats the number as personal data. Several Member States derive it from a personal tax number (e.g. an Italian codice fiscale encodes birth date and sex; **national formats not read**). |
| `Excise\ExciseNumber` | yes, same rule (11-character national code: `PL*******CL78`) | Registered consignees and consignors can be natural persons; the national code is nationally assigned and may derive from a personal tax number *(designer's call)*. |
| `Mrn`, `AdministrativeReferenceCode` | no | Movement references allocated by the authority; they identify a declaration, not a person. |
| `CustomsOfficeCode` | no | Public office reference. |
| `DecisionReferenceNumber` | no | Authorisations (AEO, BTI …) are published decisions held mostly by legal persons; the reference is allocated by the authority *(designer's call)*. |
| `IossNumber`, `IntermediaryNumber` | no | Sequential numbers allocated by the Member State of identification, printed on parcel data. |

`__toString()` and `jsonSerialize()` stay full (family rule); masking is the explicit `masked()` call of vo-base's
`Contract\Maskable`.

## Owner rulings needed (the plan uses the stated default until the owner says otherwise)

1. **Character set of "an" fields.** The UCC annexes define `an` only as "alphanumeric" without a character set; the
   ARC text alone says "digits and capital letters". Default: `[A-Z0-9]` after upper-casing for every class. Cost if
   wrong: a national EORI or decision reference containing `-`, `/` or a space is refused. Alternative: accept a
   printable ASCII set for `Eori` and `DecisionReferenceNumber`.
2. **MRN procedure decoding.** Default as above (`procedureCharacter()` + `procedureUnderAnnexB()`). Alternative: no
   decoding in 0.1.
3. **Scope of the class set.** Default: the eight value objects above. Left out with reasons below: LRN, UCR, the
   non-Union OSS number `EUxxxyyyyyz`, CN / TARIC codes, UK-specific rules.
4. **Masking of `ExciseNumber`** (designer's call above); alternative: not masked.

## Left out of 0.1, with reasons

- **LRN** (an..22) and **UCR** (an..35, D.E. 12 09 / 12 08): free references with no structure in the texts read and
  an undefined character set; a value object would be a bounded string. The WCO UCR recommendation was not read.
- **Non-Union OSS number** `EUxxxyyyyyz` (same Commission page): a VAT identifier that never appears in customs
  declarations; a candidate for a vo-organisations minor next to `EU\VatNumber` (which refuses `IM` / `IN` / `EU`
  prefixes, so the packages do not overlap).
- **National EORI formats** (27 national pages, not read) and the UK HMRC rules for GB / XI (not read): a later minor
  may add report-only `hasValidNationalFormat(): ?bool`.
- **Check-character algorithms** (above), **CN 8-digit / TARIC 10-digit** codes (a vo-identifiers `Trade\HsCode`
  minor), **AEO / EORI / SEED existence** (online services), the ARC movement type (Editions), the UN/LOCODE inside a
  customs office code ("suggested" only), ICS2 house / master consignment references (not read).

## Doctrine bridge

`vo-customs-doctrine`: one string type per value object for ORM and ODM, column length = `MAX_LENGTH`, canonical value
stored: `customs_eori`, `customs_mrn`, `customs_office_code`, `customs_decision_reference_number`,
`customs_ioss_number`, `customs_intermediary_number`, `customs_excise_number`, `customs_excise_arc` (8 per branch).
The Symfony bundle's `domain_types` learns the registrar in bundle minors 1.7.0 / 2.6.0 (follow-up).

## Order

Plan → implement (one agent at a time) → review → 0.1.0 (owner creates `msstc4php/vo-customs` and
`msstc4php/vo-customs-doctrine` on GitHub; Packagist via the owner or the API-token route) → bridge 0.1.0 →
vo-base-bundle minors (follow-up) → vo-base README family table.
