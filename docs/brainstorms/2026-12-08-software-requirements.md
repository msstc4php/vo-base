# Software supply-chain identifiers: value objects for PURL, CPE, CVE, CWE, GHSA, OSV, EUVD, CVSS and SPDX

Date: 2026-12-08 (UTC). Status: proposed direction (first of the 2027 candidates in
`next-packages-research.md`, session scratchpad; the owner's scope and binding rules came with the brief). Sources were
re-read for this document on 2026-12-08 between 17:49Z and 17:58Z UTC (text only, nothing executed); the plan's Task 0
moves quotes, URLs and vectors into `docs/sources/SOFTWARE.md`.

## Why

The EU Cyber Resilience Act, Regulation (EU) 2024/2847 (EUR-Lex text read via the Publications Office, CELEX
32024R2847), applies from **11 December 2027**; its Article 14 (reporting of actively exploited vulnerabilities) from
**11 September 2026** (Article 71(2)). Annex I Part II point (1) asks manufacturers to "identify and document
vulnerabilities and components ... including by drawing up a software bill of materials in a commonly used and
machine-readable format". Directive (EU) 2022/2555 (NIS2, CELEX 32022L2555) Article 12(2) makes ENISA keep the European
vulnerability database (EUVD). Every PHP shop that sells software into the EU will store package URLs, CPE names, CVE /
GHSA / EUVD ids, CVSS vectors and licence expressions in tickets, SBOM tooling and advisories. Today these are strings
checked by a regex, if at all. A developer should type a property as `PackageUrl`, `CveId` or `Cvss\V4Vector` and get
the spec's own syntax, a canonical form and every existing bridge.

## Decision: a new package `msstc4php/vo-software`

Namespace `MSSTC4PHP\ValueObject\Software\`, PHP 8.4, `msstc4php/vo-base ^1.4` (its `Finance\Decimal` carries the CVSS
v3 base score; bcmath through vo-base), plus `msstc4php/vo-software-doctrine` (ORM + ODM types `sw_<name>`). The
Symfony bundle registers the bridge later, in a vo-base-bundle minor (owner's standard; a follow-up, not part of 0.1.0).

Syntax, canonical form and spec-defined arithmetic only: no network access, no lookup of whether a CVE, GHSA, EUVD or
OSV record exists, no CPE dictionary, no PURL type registry, no SPDX License List, no vulnerability matching.

## Rules (the family's, unchanged)

- Structure and checks only from a primary text that was actually read: ECMA-427 and the purl-spec documents of the
  same editors, NIST IR 7695, the CVE Record Format schema, GitHub's GHSA documentation, the OSV schema, FIRST's CVSS
  specifications, the SPDX specification, ENISA's own EUVD service text. Otherwise format only.
- Never refuse a still-valid value: where two editions of a source differ, the more permissive one decides what is
  accepted; the canonical form follows the newer recommendation. A check found later becomes report-only
  (`hasValid…(): ?bool`, null when no rule applies) in a minor.
- `__toString()` / `jsonSerialize()` give the full canonical value.
- Exception messages carry no part of the input, not even its length. Factories never pick silently: a CVSS vector's
  version comes from its own `CVSS:x.y` label; nothing guesses which identifier family a bare string belongs to.
- Licensed or "All rights reserved" tables are not embedded; rules are restated in our own words; open-licensed data only
  with NOTICE and attribution. 0.1.0 embeds **no data table at all** (see Licences).
- Masking: none. Every value here is a public identifier of software or of a published vulnerability; none names a
  natural person *(designer's call)*. A PURL qualifier may carry a URL with credentials (ECMA-427 B.3.5 says tools
  "should" report it); 0.1 neither masks nor refuses it, the README warns.

## Catalogue

E = rule enforced, R = report-only, F = format only. "Canonical" is what `__toString()` returns.

| Class | Value | Branch | Canonical | Primary source |
|---|---|---|---|---|
| `PackageUrl` | `pkg:type/namespace/name@version?qualifiers#subpath` | E core syntax (ECMA-427 clause 5); type-specific rules not checked | scheme and type lower-case, leading `//` and empty / `.` / `..` path segments dropped, qualifier keys lower-case and sorted, empty qualifier values dropped, every component re-encoded with upper-case hex | ECMA-427 2nd ed. (Dec 2026), purl-spec "How to parse / build" (MIT) |
| `Cpe\Name` | CPE 2.3 formatted string, 11 attributes | E (Figure 6-3 grammar, clause 5.3.2 special-character rules) | prefix and part lower-case; `\.` `\-` `\_` unquoted (bind_to_fs); other characters as given | NIST IR 7695 |
| `Vulnerability\CveId` | `CVE-YYYY-NNNN…` (4–19 digits) | F (the schema's pattern is the whole rule) | upper-case prefix | CVE Record Format 5.2.0 schema (CC0) |
| `Vulnerability\CweId` | `CWE-<positive integer>` | F | upper-case prefix | CVE Record Format schema `cweId` (CC0) |
| `Vulnerability\GhsaId` | `GHSA-xxxx-xxxx-xxxx` | E alphabet `23456789cfghjmpqrvwx` | `GHSA-` + lower-case body | GitHub Docs, "GitHub Advisory Database" |
| `Vulnerability\OsvId` | `<DB>-<ENTRYID>` | F (character set `[a-zA-Z0-9:_.-]`; home-database prefix not checked) | as given | OSV schema 1.9.3 (Apache-2.0) |
| `Vulnerability\EuvdId` | `EUVD-YYYY-N…` | F (no written grammar exists; shape of ENISA's own API examples) | upper-case prefix | ENISA EUVD API documentation text, NIS2 Art. 12(2) |
| `Cvss\V3Vector` | `CVSS:3.0/…`, `CVSS:3.1/…` | E metrics and values, all eight Base metrics, no duplicate; any order accepted (the spec says so) | metrics in Table 15 order, explicit `X` dropped | FIRST CVSS v3.0 and v3.1 specifications |
| `Cvss\V4Vector` | `CVSS:4.0/…` | E metrics, values (case-sensitive), all eleven Base metrics, no duplicate, fixed order (the spec says every other ordering is invalid) | explicit `X` dropped | FIRST CVSS v4.0 specification |
| `Cvss\Version`, `Cvss\Severity` (enums), `Cvss\Vector` (interface), `Cvss\VectorParser` | — | — | — | — |
| `Spdx\LicenseExpression` | SPDX license expression | E syntax (identifiers are not checked against the List) | operators and `NONE` / `NOASSERTION` upper-case, `LicenseRef-` / `DocumentRef-` / `AdditionRef-` prefixes in that casing, one space around operators, none inside parentheses, identifiers as given | SPDX 3.0.1 Annex B, SPDX spec `support/3.0` branch |

**CVSS score decision.** `V3Vector::baseScore(): Decimal` and `baseSeverity(): Severity` are computed: the v3.0 and
v3.1 texts give the Base equations, the metric constants and the qualitative scale, v3.1 Appendix A gives the
float-safe Roundup, and FIRST "licenses it to the public freely for use" with attribution ("CVSS is owned by FIRST and
used by permission"). Temporal and Environmental scores are left out of 0.1 (same source, more surface; a minor). CVSS
v4.0 gets **no score** in 0.1: its text defines MacroVector interpolation but delegates the 270 MacroVector scores to
`cvss_lookup.js` in FIRST's calculator repository (BSD-2-Clause), so the spec text alone does not give the score. A
later minor may embed that table with NOTICE if the owner wants it.

**SPDX License List decision.** The List's data licence could not be confirmed: `spdx/license-list-data` has no LICENSE
file and no licence statement in its README, the List page on spdx.org states none, and the `spdx/license-list-XML`
LICENSE file holds no licence text. So 0.1 is syntax only: any `idstring` is accepted where the grammar wants a
license-id or license-exception-id, `+` only after a non-ref identifier, `LicenseRef-` / `AdditionRef-` /
`DocumentRef-…:` handled by their own grammar. No `SpdxLicenseId` class: without the List it would be a bare idstring
*(designer's call)*.

**Owner rulings needed** (the plan uses the stated default until the owner says otherwise):

1. Storage bounds with no source: `OsvId` 255, `EuvdId` 28 (CVE's 19-digit sequence budget mirrored),
   `Spdx\LicenseExpression` 2048. Sourced: `PackageUrl` and `Cpe\Name` 2048 (CVE Record Format `uriType` and `cpe23`
   `maxLength`), `CweId` 9 (schema `maxLength`), `CveId` 28, `GhsaId` 19, `V3Vector` 117, `V4Vector` 178 (longest
   canonical vectors). Doctrine column lengths are frozen per major, so these defaults are generous.
2. Template pin: bundle-standard `v4.5.2` (released 2026-12-08) instead of the siblings' `v4.2.0`; its `rector.php`
   needs Rector >= 2.9.3, so `require-dev` says `rector/rector ^2.9.4` (2.9.4 fixes the case-only class rename).

## Left out of 0.1, with reasons

- PURL type definitions (registered-type rules, per-type normalisation such as PyPI or Composer lower-casing): the
  registry changes continuously (ECMA-427 clause 5.7); MIT data, a candidate for a minor as report-only
  `hasValidTypeRules(): ?bool`.
- CPE 2.2 URI binding and 2.3 WFN conversion: the owner's scope names the 2.3 formatted string; a minor can add
  `toUri()` / `fromUri()` from IR 7695 clause 6.1.
- CPE matching (NIST IR 7696), CPE dictionary, CVSS v2, CVSS v4 score, CVSS v3 Temporal / Environmental scores.
- SPDX License List lookup (licence unconfirmed), SPDX expression semantics (commutativity is not normalised: `MIT OR
  Apache-2.0` and `Apache-2.0 OR MIT` are different stored values).
- Existence of a CVE / GHSA / EUVD / OSV record, OSV home-database prefix list (Apache-2.0, changes monthly), any
  "vulnerability id" parser that guesses the family of a bare string.
- SemVer: vo-base `Format\SemVer` already exists. PURL `vers` ranges: a separate draft Ecma standard.

## Doctrine bridge

`vo-software-doctrine`: one string type per value object for ORM and ODM, column length = `MAX_LENGTH`, canonical value
stored: `sw_package_url`, `sw_cpe_name`, `sw_cve_id`, `sw_cwe_id`, `sw_ghsa_id`, `sw_osv_id`, `sw_euvd_id`,
`sw_cvss_v3_vector`, `sw_cvss_v4_vector`, `sw_spdx_license_expression` (10 per branch). The Symfony bundle's
`domain_types` learns the registrar in a bundle minor (follow-up).

## Order

Plan → implement (one agent at a time) → review → 0.1.0 (owner creates `msstc4php/vo-software` and
`msstc4php/vo-software-doctrine`, publishes on Packagist) → bridge 0.1.0 → vo-base-bundle minors (follow-up) → vo-base
README family table.
