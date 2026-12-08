# Software identifiers plan: `vo-software` and `vo-software-doctrine` 0.1.0

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Two new local repositories next to the siblings, `msstc4php/vo-software` 0.1.0 (Package URL, CPE 2.3
formatted string, CVE / CWE / GHSA / OSV / EUVD ids, CVSS v3.0 / v3.1 / v4.0 vector strings with the v3 base score,
SPDX license expressions) and `msstc4php/vo-software-doctrine` 0.1.0 (ORM and ODM types `sw_*`), pushed and tagged
once the owner has created the GitHub repositories. Bundle registration is a follow-up minor of vo-base-bundle.

**Architecture:** Every value object is a string value object (`AbstractStringValueObject`) whose canonical string is
the full identifier, so `ValueObjectMapper` and every bridge handle it with no codec. Parsing lives in small
`Internal\` classes (percent codec, PURL parser and builder, CPE field splitter, CVSS metric tables, SPDX tokenizer and
recursive-descent parser) tested against the sources' own examples before any public class uses them. Accessors
re-parse `$this->value` (no cached state; serialization keeps only the value). Whether a class enforces (E), reports (R)
or only formats (F) is fixed by the spec and recorded once, in Task 0; later tasks implement the branch Task 0 recorded.

**Tech Stack:** PHP 8.4, `msstc4php/vo-base ^1.4` (`ext-bcmath` through it), `msstc4php/vo-base-doctrine ^1.3`,
PHPUnit, PHPStan max, Infection.

**Spec:** `vo-base/docs/brainstorms/2026-12-08-software-requirements.md` (binding, including its two "owner rulings
needed" defaults). Research: `next-packages-research.md` (session scratchpad,
`/tmp/claude-1000/-home-user-PhpstormProjects-projects-value-objects/62b0f48f-a8c3-478f-be87-c11310606067/scratchpad/`)
and the re-read of 2026-12-08 17:49Z–17:58Z UTC recorded in this plan's *Source notes outline*. Where this plan says
nothing, the as-built conventions of `../vo-crypto` and `../vo-crypto-doctrine` apply (scaffold, composer files,
`Internal\{Input,Rules,Reason,Slice}`, the contract test's `rows()`, `ApiAbsenceTest`, `docs/sources/<NAME>.md` with
its Decision table and Storage bounds, tracked `.claude/docs`, `tests/Integration/.gitkeep`, `tests/Static/` README
example types, the bridge's `tests/Support/Sqlite.php`).

## Global Constraints

The family's rules, verbatim from the spec:

- Structure and checks only from a primary text that was actually read. Otherwise format only.
- Never refuse a still-valid value: where two editions of a source differ, the more permissive one decides what is
  accepted; the canonical form follows the newer recommendation. A check found later becomes report-only
  (`hasValid…(): ?bool`, null when no rule applies) in a minor.
- `__toString()` / `jsonSerialize()` give the full canonical value.
- Exception messages carry no part of the input, not even its length. Factories never pick silently.
- No licensed or "All rights reserved" table is embedded; rules are restated in our own words. 0.1.0 embeds no data
  table. Attribution for FIRST (CVSS), Ecma / purl authors, MITRE (CWE terms), SPDX (Community-Spec-1.0 / CC-BY-3.0) and
  the CVE schema (CC0) goes into `NOTICE` and `docs/sources/SOFTWARE.md`.
- No masking: every value is a public identifier *(designer's call)*.
- Syntax, canonical form and spec arithmetic only: no network, no registry, no list, no matching.

Lessons from the sibling review rounds, binding here:

- A report-only method returns `null` when no rule applies. 0.1.0 has **no** report-only method (none of the read
  sources gives a later check on an accepted value); `ApiAbsenceTest` pins that.
- `MAX_LENGTH` counts characters of the longest stored (canonical) value; the contract test checks it with `mb_strlen`.
  Every bound is a ruling in `SOFTWARE.md` with its source or, for the three unsourced ones, the words "owner default".
- Input trimming removes only space, tab, CR and LF at both ends (`Input::trim()`); nothing else is cleaned; an inner
  space is refused by the shape check (SPDX: inner spaces are part of the grammar, runs collapse in the canonical form).
- Every secondary factory (`PackageUrl::fromParts()`) normalises exactly like `from()` and has a test proving it.
- Messages carry no input. No `ctype_*`, no `mb_*` in `src/` (UTF-8 validity via `preg_match('//u', …)`); character
  classes are `preg_match`.
- Every never-refuse and every canonicalisation case has its own explicit test.
- Each task's tests use the primary sources' own examples (ECMA-427 examples, purl-spec `tests/spec` and the
  core-relevant rows of `tests/types`, IR 7695 clauses 5.3.2 / 6.2.2.3 / 6.2.3.3, the CVE schema examples, GitHub's
  GHSA examples, the OSV spec examples, ENISA's EUVD examples, the CVSS v3.0 / v3.1 / v4.0 vector examples and the
  v3.1 / v3.0 "examples" documents' base scores, the SPDX annex examples). A vector marked *(derived)* was computed by
  the plan author; its test docblock says so.

Packages and tooling:

- `msstc4php/vo-software`: namespace `MSSTC4PHP\ValueObject\Software\`; `require`: `php >=8.4`, `ext-bcmath *`,
  `msstc4php/vo-base ^1.4`.
- `msstc4php/vo-software-doctrine`: namespace `MSSTC4PHP\ValueObject\Software\Doctrine\`; `require`: `php >=8.4`,
  `msstc4php/vo-software ^0.1`, `msstc4php/vo-base-doctrine ^1.3`.
- Repositories: `/home/user/PhpstormProjects/projects/value-objects/msstc4php/vo-software` and `…/vo-software-doctrine`,
  `git init -b main`, no remote until Task 12.
- Tool configs byte-identical to the `php84` templates of `/home/user/PhpstormProjects/msstc4symfony/bundle-standard`
  tag **`v4.5.2`** (spec owner-ruling 2; the siblings are still on `v4.2.0`, whose `rector.php` differs only in the
  Rector 2.9.3 cleanup) — `.php-cs-fixer.dist.php`, `rector.php`, `phpstan-ci.neon`, `phpunit.xml.dist`,
  `infection.json5`, `Makefile`, `.gitignore`; `phpstan.dist.neon` differs only by `level: max`; never edited.
  `require-dev` has `rector/rector ^2.9.4`. If the owner keeps `v4.2.0`, copy that tag's files and `^2.1` instead.
- `composer.json` and `composer-ci.json` install from Packagist (no `repositories`), as vo-crypto does, with no
  `conflict` section (the PHPStan < 2.4 hold was dropped on 2026-12-06/07 UTC once Rector 2.9.3 shipped).
  `composer-local.json` (gitignored) adds path repositories with `"symlink": true`: `../vo-base` (`dev-main as 1.4.0`);
  for the bridge also `../vo-base-doctrine` (`dev-main as 1.3.0`) and `../vo-software` (`dev-main as 0.1.0`).
- CI `EXTENSIONS`: `mbstring, xml, ctype, iconv, intl, bcmath`; the bridge's `mbstring, xml, ctype, iconv, intl, bcmath,
  mongodb, pdo_sqlite`. Cron (unused slots): `'13 5 * * 1'`, bridge `'16 5 * * 1'`.
- **Gates** (every task that touches PHP, run in the repository root):
  1. `COMPOSER=composer-local.json make check`;
  2. `vendor/bin/phpunit`;
  3. `XDEBUG_MODE=coverage vendor/bin/phpunit --coverage-text` with no warning, risky, deprecation or notice;
  4. `TMPDIR=$(mktemp -d) XDEBUG_MODE=coverage nice vendor/bin/infection --threads=8 --no-interaction --min-msi=75
     --min-covered-msi=75` (never `make infection`; `php -d memory_limit=-1 vendor/bin/infection …` if the reporter
     runs out of memory).
- Before every push: refresh the local tools with `COMPOSER=composer-local.json composer update
  --ignore-platform-req=php`, then run the gates again. Delete a `composer-ci.lock` an install leaves; never commit it.
- One agent at a time: no parallel subagents, in implementation and in review.
- Commit identity `TZ=UTC git -c user.name="Maxim Shamaev" -c user.email="maxim.shamaev@gmail.com" commit`, message
  ending `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Commits without asking; pushes as soon as the
  remotes exist; a tag only after green CI and the owner's confirmation. GitHub repositories and Packagist are the
  owner's. In vo-base and vo-base-bundle stage named files only, never `git commit -a`, never `.claude/docs` there.
- Every class cites its source with `@see` (cs-fixer rewrites `@link`) and the `SOFTWARE.md` section. Code comments in
  English, minimal. Strict PHPStan types. Dates in UTC.

## Decisions this plan makes

- **Exception:** one family, `Exception\InvalidSoftwareIdentifierException` (`final`, extends vo-base
  `InvalidValueObjectException`). Messages are `<type> <reason>.`; reasons in `Internal\Reason`: `INVALID_FORMAT` `has an
  invalid format`, `MISSING_PART` `lacks a required part`, `DUPLICATE_PART` `repeats a part`, `WRONG_ORDER` `has its
  parts out of order`, `TOO_LONG` `is longer than this library stores` (only the storage bounds give it). Type names:
  `Package URL`, `CPE name`, `CVE ID`, `CWE ID`, `GHSA ID`, `OSV ID`, `EUVD ID`, `CVSS v3 vector`, `CVSS v4 vector`,
  `CVSS vector` (the parser's own refusal), `SPDX license expression`.
- **Check order:** trim; storage bound (`TOO_LONG`, checked on the trimmed input and again on the canonical result);
  shape (`INVALID_FORMAT`); required parts (`MISSING_PART`); duplicates (`DUPLICATE_PART`); order (`WRONG_ORDER`, v4
  only).
- **Case:** identifier prefixes `CVE-`, `CWE-`, `GHSA-`, `EUVD-` are accepted in any case and stored upper; the GHSA body
  is stored lower (GitHub: "All letters are lowercase"); OSV ids as given (the schema is case-sensitive and prefixes
  such as `openSUSE-SU` are mixed-case). PURL scheme, type and qualifier keys lower-cased (purl-spec parse rules and
  tests: `pkg:Maven`, `repositorY_url`); namespace, name, version, values and subpath keep their case. CPE `cpe:2.3:`
  prefix and part lower-cased (ABNF literals are case-insensitive), other fields as given (IR 7695 unbinding keeps
  case). CVSS metric names and values case-sensitive (v4.0 says so; v3 abbreviations as defined; a lower-case vector is
  refused). SPDX: case-insensitive input (the `support/3.0` text: "completely case-insensitive"), canonical casing per
  the newer recommendation.
- **PURL leniency (never refuse):** accepted as purl-spec "How to parse" and its tests do — `pkg://` and `pkg:///`,
  upper-case scheme / type / keys, unencoded `/` and `:` inside qualifier values, empty qualifier values (dropped),
  empty / `.` / `..` subpath segments (dropped), empty namespace segments (dropped), leading and trailing slashes.
  Refused (ECMA-427 "shall" and both texts agree): no `pkg:`, type empty / not starting with a letter / other than
  `[a-z0-9.-]`, no name, a key outside `[a-z0-9._-]` or not starting with a letter after lower-casing, a duplicate key
  (`DUPLICATE_PART`: never pick one), a bad `%` sequence, decoded bytes that are not UTF-8, a decoded `/` in a
  namespace or subpath segment, a raw byte outside printable ASCII `0x21–0x7E` (a valid PURL never has one; ECMA-427
  clause 5.2).
- **PURL canonical encoding:** ECMA-427 clause 5.4: alphanumerics, `.-_~` and `:` never encoded, everything else
  percent-encoded from UTF-8 with upper-case hex, `/` kept only as namespace / subpath separator; qualifiers sorted
  lexicographically by key (purl-spec "How to build"); the `checksum` value kept as one string (its commas encode as
  `%2C`, matching spec test `specification-018`).
- **CPE:** field split on unescaped `:`; exactly 11 fields after `cpe:2.3:` (`MISSING_PART` for fewer, `INVALID_FORMAT`
  for more); each field `*`, `-`, or a value string obeying clause 5.3.2 (unquoted `*` / `?` only at either end, never
  `**`, `?` alone allowed, a quoted character after `\` from the punctuation set or `\\` `\*` `\?` `\.` `\-` `\_`); the
  language field `*`, `-` or `language["-"region]` per Figure 6-3. `\.` `\-` `\_` are accepted (the unbinding
  algorithm keeps them) and stored unquoted (`bind_to_fs` drops them).
- **CVSS:** `V3Vector` covers 3.0 and 3.1 (same metric set and values; `version()` tells them apart); any metric order
  accepted, canonical Table 15 order. `V4Vector` refuses out-of-order metrics (`WRONG_ORDER`). Explicit `X` values are
  accepted and dropped from the canonical form (both specs: omitted means Not Defined) *(designer's call; cost if wrong:
  a round trip removes `/E:X`)*. `VectorParser::parse(string): Vector` dispatches only on the `CVSS:3.0` / `CVSS:3.1` /
  `CVSS:4.0` label the value carries; no label or another label is refused `CVSS vector has an invalid format.`; CVSS
  v2 is not parsed.
- **CVSS v3 base score:** bcmath at scale 20 for ISS, Impact, Exploitability (the `^15` power by `bcpow`), then the
  v3.1 Appendix A Roundup (`round_to_nearest_integer(x * 100000)`, then the integer rule) for both 3.0 and 3.1 (v3.0
  defines the same "Round up"; Appendix A is its float-safe form) *(ruling recorded in `SOFTWARE.md`; cost if wrong: a
  v3.0 score off by 0.1 in a rounding edge case)*. Returns vo-base `Finance\Decimal` with one decimal; `baseSeverity()`
  from Table 14 (0.0 None, 0.1–3.9 Low, 4.0–6.9 Medium, 7.0–8.9 High, 9.0–10.0 Critical).
- **SPDX grammar accepted** (union of 3.0.1 and the `support/3.0` text): operators `AND`, `OR`, `WITH` in any case;
  required whitespace around `WITH`; around `AND` / `OR` whitespace or a parenthesis (3.0.1); `+` directly after a
  non-ref identifier; `NONE` / `NOASSERTION` only alone or as `AND` operands (`support/3.0`); idstring
  `[A-Za-z0-9.-]+` with at least one alphanumeric; refs `DocumentRef-<id>:LicenseRef-<id>` / `AdditionRef-<id>` with
  the prefixes in any case; a `WITH` right operand is an idstring or an addition-ref, its left a simple expression;
  balanced parentheses; one line. Canonical: one space around operators, no space inside parentheses, the user's
  parentheses kept (no regrouping, no sorting), operators and special identifiers upper-case, prefixes in their spec
  casing, idstrings as given.
- **Storage bounds (rulings recorded in `SOFTWARE.md`):** `PackageUrl` 2048 and `Cpe\Name` 2048 (CVE Record Format
  `uriType` / `cpe23` `maxLength`), `CveId` 28 (`CVE-` + 4 + `-` + 19 digits), `CweId` 9 (schema `cweId` `maxLength`),
  `GhsaId` 19, `V3Vector` 117 and `V4Vector` 178 (the longest canonical vectors, all metrics set, `U:Clear`), owner
  defaults `OsvId` 255, `EuvdId` 28, `Spdx\LicenseExpression` 2048.
- **Doctrine:** type names `sw_<snake_class>`; type classes flat (`Orm\PackageUrlType`, `Orm\CvssV3VectorType`);
  `columnLength()` returns the class's `MAX_LENGTH`; the test samples carry the length as a literal.
- **Out of this plan:** everything in the spec's "Left out" list; the vo-base-bundle minors (Task 13, after release);
  the showcase use.

## Review Focus

1. PURL canonical form: `pkg:Maven/org.apache.xmlgraphics/batik-anim@1.9.1?repositorY_url=https://repo.spring.io/release&classifier=sources`
   is stored `pkg:maven/org.apache.xmlgraphics/batik-anim@1.9.1?classifier=sources&repository_url=https:%2F%2Frepo.spring.io%2Frelease`;
   `pkg:///maven/org.apache.commons/io` equals `from('pkg:maven/org.apache.commons/io')`; `pkg:npm/a?x=1&x=2` is
   refused `Package URL repeats a part.`; `pkg:composer/Laravel/Laravel@5.5.0` keeps its case (no type rules).
2. CPE: `cpe:2.3:a:microsoft:internet_explorer:8.\*:sp?:*:*:*:*:*:*` accepted unchanged; `…:7.4.*.1570:…` refused
   (embedded `*`, IR 7695 6.2.3.3.3); `cpe:2.3:a:foo\.bar:x:*:*:*:*:*:*:*:*` stored with `foo.bar`; 10 fields refused
   `CPE name lacks a required part.`
3. CVSS: `CVSS:3.1/S:U/AV:N/AC:L/PR:H/UI:N/C:L/I:L/A:N/E:F/RL:X` accepted and stored
   `CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:U/C:L/I:L/A:N/E:F`; the v4.0 spec's six invalid vectors refused with the matching
   reasons; `CVSS:4.0/…/E:X` stored without `/E:X`; `V3Vector::baseScore()` of `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`
   is `9.8`, severity Critical *(derived from the equations)*.
4. SPDX: `mit aNd NoaSSerTion AnD (bSd-3-clausE OR licenseref-NAME)` accepted (the `support/3.0` example) and stored
   `mit AND NOASSERTION AND (bSd-3-clausE OR LicenseRef-NAME)`; `MIT OR NONE` refused; `LicenseRef-x+` refused;
   `(MIT)AND(Apache-2.0)` accepted (3.0.1) and stored `(MIT) AND (Apache-2.0)`.
5. Ids: `cve-2021-44228` stored `CVE-2021-44228`; `CVE-21-1234` refused; `GHSA-VP9C-FPXX-744V` stored
   `GHSA-vp9c-fpxx-744v`; `GHSA-abcd-fpxx-744v` refused (`a`, `b`, `d` outside the alphabet); `EUVD-2025-4893` accepted;
   `x_CUSTOM-0001` accepted as an `OsvId`; `CWE-0` refused.

---

### Task 0: Primary sources and the decision table

**Files:** `vo-software/` (`git init -b main`, nothing else yet), `vo-software/docs/sources/SOFTWARE.md`,
`vo-software/NOTICE`.

**Interfaces:** Produces the **Decision table** at the top of `SOFTWARE.md` (class, E/R/F, section link, read time UTC),
the **Storage bounds** subsection, and the **Test vectors** appendix later tasks copy from. Later tasks read their
branch from the table; none re-opens a decision.

- [ ] Re-fetch every source in the *Source notes outline* below (text only; `allowed_domains` per row; EUR-Lex only via
  `publications.europa.eu`), record the re-read window in UTC, and fill the outline. Where a re-read differs from this
  plan (for example ECMA-427 gains a 3rd edition, or SPDX 3.0.2 is published), record the quote and flip the affected
  task's decision in the same commit, saying so.
- [ ] Header as `CRYPTO.md` (rule, branch words, status words reached / archive / not confirmed / unreachable, read
  windows, text only) and the spec's two owner-ruling defaults with the owner's answer if given by then.
- [ ] Decision table, fixed by the spec: E `PackageUrl` (core syntax), `Cpe\Name`, `Vulnerability\GhsaId`,
  `Cvss\V3Vector`, `Cvss\V4Vector`, `Spdx\LicenseExpression` (syntax); F `Vulnerability\CveId`, `CweId`, `OsvId`,
  `EuvdId`; rows `Cvss\Version`, `Cvss\Severity`, `Cvss\Vector`, `Cvss\VectorParser`, `Cpe\Part`, `Cpe\Attribute`
  ("—").
- [ ] Sections per outline row, each with quotes restated in our own words where the source is "All rights reserved"
  (FIRST pages, Ecma copyright notice, GitHub Docs, ENISA) and verbatim only for open texts (CC0 schema, MIT purl-spec,
  Apache-2.0 OSV, Community-Spec / CC-BY SPDX annex with attribution, US-government IR 7695).
- [ ] **Storage bounds** subsection with the arithmetic (117 and 178 computed from the metric tables; 28 for CVE).
- [ ] **Test vectors** appendix: ECMA-427 examples 1–3 and Annex B examples; purl-spec `tests/spec/specification-test.json`
  (all rows, MIT) and the rows of `tests/types/{generic,maven,npm}-test.json` whose expected output needs no
  type-specific normalisation (list the excluded rows with the reason); IR 7695 5.3.2 value strings, 6.2.2.3 examples
  1–5, 6.2.3.3 examples 1–4 (and the erroring variant); CVE schema `packageURL` examples; GHSA ids from GitHub Docs and
  the OSV spec; OSV `id` examples (`OSV-2020-111`, `CVE-2021-3114`, `GHSA-vp9c-fpxx-744v`, `x_CUSTOM-0001`,
  `OSV-2026-X7Y2`); EUVD `EUVD-2025-4893`, `EUVD-2021-9696`; CVSS v3.0 / v3.1 section 6 examples; the 28 "CVSS v3.1 Base
  Score" rows of first.org/cvss/v3.1/examples (vector reconstructed from the metric table of each example, score as
  printed) and the same for /cvss/v3.0/examples; CVSS v4.0 four valid and six invalid vectors; SPDX annex examples
  (3.0.1 and `support/3.0`). Licence line per block.
- [ ] `NOTICE`: "msstc4php/vo-software, Copyright (c) 2026 Maxim Shamaev (MIT License, see LICENSE)"; CVSS: "CVSS is
  owned by FIRST.Org, Inc. and used by permission; the CVSS v3.0 / v3.1 base equations and constants are implemented
  from the FIRST specifications (https://www.first.org/cvss/)"; "Package-URL (PURL) syntax per ECMA-427 (Ecma
  International) and the purl-spec documents, Copyright (c) the purl authors (MIT)"; "SPDX license expression syntax per
  the SPDX Specification 3.0.1, Annex B, SPDX Workgroup, Community Specification License 1.0 / CC-BY-3.0,
  https://spdx.github.io/spdx-spec/v3.0.1/annexes/spdx-license-expressions/". No data is bundled. `.gitattributes`
  keeps `NOTICE` in the package.
- [ ] "Format only" and "Left out" lists with reasons (spec "Left out").
- [ ] Commit `docs: software identifier sources and decisions`.

### Task 1: Scaffold both repositories

**Files:**
- `vo-software/`: tool configs (Global Constraints), `composer.json`, `composer-ci.json`, `composer-local.json`,
  `deptrac.yaml`, `.editorconfig`, `.gitattributes`, `LICENSE`, `phpstan-baseline.neon`, `SECURITY.md`,
  `.github/workflows/checks.yml`, `CLAUDE.md` (stub), `src/Exception/InvalidSoftwareIdentifierException.php`,
  `src/Internal/{Reason,Input,Rules,Slice,Bound}.php`, `tests/Unit/SoftwareContractTest.php`,
  `tests/Unit/ApiAbsenceTest.php`, `tests/Unit/Internal/{InputTest,RulesTest,SliceTest,BoundTest}.php`,
  `tests/Integration/.gitkeep` (committed: `phpunit.xml.dist` names the directory);
- `vo-software-doctrine/` (`git init -b main`): the same set from `vo-crypto-doctrine` (with
  `tools/check-autoload-isolation.php`, its `deptrac.yaml`, its workflow with the MongoDB service,
  `tests/Support/Sqlite.php`), empty registrars `src/{Orm,Odm}/TypeRegistrar.php`, `tests/Integration/.gitkeep`.

**Interfaces:** Produces:
- `Input::trim(string $value): string` (space, tab, CR, LF at both ends only).
- `Rules::fail(non-empty-string $type, non-empty-string $reason): InvalidSoftwareIdentifierException`.
- `Slice::of(string $value, int $offset, ?int $length = null): non-empty-string` (`\LogicException` on empty).
- `Bound::check(string $value, positive-int $max, non-empty-string $type): void` (`strlen` > max → `TOO_LONG`; all
  inputs are ASCII after the shape check, so bytes equal characters; the docblock says so).
- `SoftwareContractTest::rows()`: `array<class-string<AbstractStringValueObject>, array{non-empty-string,
  list<non-empty-string>}>` = class ⇒ [longest accepted sample, refused samples, one per reason the class gives];
  later tasks add rows. `ApiAbsenceTest::absent()`: rows `[class, method]`.

- [ ] Copy the tool configs from the `v4.5.2` templates (not from a sibling); run the `templates` job's compare script
  locally: no output, exit 0. `composer*.json` as vo-crypto's with this name, description ("Value objects for software
  supply-chain identifiers: Package URL (ECMA-427), CPE 2.3, CVE, CWE, GHSA, OSV and EUVD ids, CVSS v3/v4 vectors and
  SPDX license expressions."), keywords (`value-object`, `purl`, `package-url`, `cpe`, `cve`, `cwe`, `ghsa`, `osv`,
  `euvd`, `cvss`, `spdx`, `sbom`, `cyber-resilience-act`, `vulnerability`, `ddd`). `.gitattributes` from vo-crypto
  (NOTICE not export-ignored). `SECURITY.md`: "No version is released yet; `main` is supported until 1.0."
  `checks.yml`: vo-crypto's with `EXTENSIONS`, `ref: v4.5.2`, cron per Global Constraints.
- [ ] Tests: `InputTest` (vo-crypto's three cases); `RulesTest`: `'X has an invalid format.'`, `Reason::DUPLICATE_PART`
  gives `'X repeats a part.'`; `SliceTest`; `BoundTest`: 3 chars with max 3 passes, 4 refused `X is longer than this
  library stores.`; `SoftwareContractTest` (vo-crypto's with the class and exception renamed, without the interface
  test): the exception is final and extends the vo-base base; row tests skip on an empty `rows()`; `ApiAbsenceTest`
  with an empty provider that skips.
- [ ] Gates in both repositories (the bridge's contract tests come in Task 10); commit `chore: scaffold` in each.

### Task 2: Vulnerability and weakness ids

**Files:** `src/Vulnerability/{CveId,CweId,GhsaId,OsvId,EuvdId}.php`, tests, contract and absence rows.

**Interfaces:** All `final`, extend `AbstractStringValueObject`, implement vo-base `Comparable` only where noted.
- `CveId` (type `CVE ID`; F; `MAX_LENGTH = 28`): trimmed input matches `\A[Cc][Vv][Ee]-[0-9]{4}-[0-9]{4,19}\z`;
  stored with `CVE-`. `year(): int<0, 9999>`; `sequence(): numeric-string` (19 digits exceed `PHP_INT_MAX`; leading
  zeros kept). No year range check (the schema has none).
- `CweId` (type `CWE ID`; F; `MAX_LENGTH = 9`): `\A[Cc][Ww][Ee]-[1-9][0-9]{0,4}\z`; stored `CWE-`; `number():
  positive-int`; `fromInt(positive-int)` (same normalisation, `from('CWE-' . $n)`).
- `GhsaId` (type `GHSA ID`; E; `MAX_LENGTH = 19`): case-insensitive `\AGHSA(-[23456789cfghjmpqrvwx]{4}){3}\z` after
  lower-casing the body; stored `GHSA-` + lower body.
- `OsvId` (type `OSV ID`; F; `MAX_LENGTH = 255`): `\A[a-zA-Z0-9:_.-]+\z`, at least one alphanumeric; as given. No
  `prefix()` accessor: `openSUSE-SU`, `SUSE-SU`, `ASB-A`, `PUB-A` contain `-`, `x_` has none, so the boundary is not
  derivable without the (changing, Apache-2.0) prefix list *(designer's call)*.
- `EuvdId` (type `EUVD ID`; F; `MAX_LENGTH = 28`): `\A[Ee][Uu][Vv][Dd]-[0-9]{4}-[0-9]{1,19}\z`; stored `EUVD-`;
  `year()`, `sequence(): numeric-string`.

- [ ] Tests: CVE schema description and examples (`CVE-2021-44228` year 2021 sequence `'44228'`, `CVE-2014-0001`
  sequence `'0001'`, 19-digit sequence accepted, 3 and 20 digits refused, `cve-2021-44228` stored upper, `CVE 2021-1234`
  refused); `CWE-79` number 79, `cwe-1035` stored `CWE-1035`, `CWE-0`, `CWE-079`, `CWE-123456` refused, `fromInt(79)`
  equals `from('cwe-79')`; GHSA ids from GitHub Docs and the OSV spec (`GHSA-vp9c-fpxx-744v`, `GHSA-r9p9-mrjm-926w`,
  `GHSA-g98m-96g9-wfjq`), upper-case input stored lower, `GHSA-abcd-…` and a 3-group id refused; OSV examples incl.
  `x_CUSTOM-0001`, `openSUSE-SU-2024:0001-1` *(derived)*, a space or `/` refused, a 256-character id `TOO_LONG`; EUVD
  `EUVD-2025-4893`, `euvd-2021-9696` stored upper, `EUVD-25-1` refused.
- [ ] Contract rows: `CveId` [`'CVE-2026-' . str_repeat('9', 19)`, [`'CVE-26-1234'`]]; `CweId` [`'CWE-99999'`,
  [`'CWE-0'`]]; `GhsaId` [`'GHSA-xxxx-xxxx-xxxx'`, [`'GHSA-aaaa-xxxx-xxxx'`]]; `OsvId` [`str_repeat('a', 255)`,
  [`'a b'`, `str_repeat('a', 256)`]]; `EuvdId` [`'EUVD-2026-' . str_repeat('9', 19)`, [`'EUVD-1-1'`]]. Absence: none has
  `hasValidCheckDigit`, `masked`, `exists`; `OsvId` has no `prefix`.
- [ ] Implement; gates; commit `feat: CVE, CWE, GHSA, OSV and EUVD ids`.

### Task 3: Package URL

**Files:** `src/Internal/{PercentCodec,PurlParts,PurlParser,PurlBuilder}.php`, `src/PackageUrl.php`, tests, contract
and absence rows.

**Interfaces:**
- `PercentCodec::decode(string $raw): ?string` (null on `%` not followed by two hex digits or on non-UTF-8 result);
  `encode(string $decoded, bool $keepSlash): string` (keep `[A-Za-z0-9.\-_~:]`, and `/` when `$keepSlash`, encode every
  other byte as `%XX` upper-case).
- `final readonly class PurlParts` (`@internal`): `non-empty-string $type`, `?non-empty-string $namespace` (decoded,
  segments joined by `/`), `non-empty-string $name`, `?non-empty-string $version`, `array<non-empty-string,
  non-empty-string> $qualifiers` (sorted by key), `?non-empty-string $subpath` (decoded, joined by `/`).
- `PurlParser::parse(string $trimmed): PurlParts` throwing `Rules::fail('Package URL', …)`: the purl-spec right-to-left
  algorithm (`#`, then `?`, then `pkg:` with leading `/` stripped, type, `@` from the right, name, namespace) with the
  refusals of *Decisions*; raw-character check first (`\A[\x21-\x7E]+\z`).
- `PurlBuilder::build(PurlParts $parts): non-empty-string` (purl-spec "How to build" with ECMA-427 clause 5.4
  encoding).
- `PackageUrl` (type `Package URL`; E; `MAX_LENGTH = 2048`): `parse()` = build(parse(trim)), `Bound` on input and result;
  `fromParts(string $type, string $name, ?string $namespace = null, ?string $version = null, array $qualifiers = [],
  ?string $subpath = null): self` (decoded components, `@param array<string, string> $qualifiers`; builds a string and
  calls `from()`, so it refuses exactly what `from()` refuses); accessors `type()`, `namespace(): ?string`, `name()`,
  `version(): ?string`, `qualifiers(): array<non-empty-string, non-empty-string>`, `qualifier(string $key): ?string`,
  `subpath(): ?string`, `withoutVersion(): self` (a PURL as the CVE schema's `packageURL` wants: "MUST NOT include a
  version").

- [ ] Tests (sources first): every `tests/spec` row (parse failures refused, the checksum round trip unchanged); the
  selected `tests/types` rows with their expected components; ECMA-427 examples 1–3 accepted unchanged; Annex B
  examples (vcs_url with `%2B`, `%40`, `%2F`) accepted and re-encoded identically; Review Focus 1;
  `pkg:npm/%40angular/core@1.0` has namespace `@angular`, name `core` and keeps `%40`; a qualifier value `a b` given to `fromParts()` is stored `%20`; `pkg:generic/x#a/./b/../c//d` stored
  `pkg:generic/x#a/b/c/d`; `pkg:generic/x#a%2Fb` refused; `pkg:generic/x?k=` stored `pkg:generic/x`; `pkg:generic/x?1k=v`
  and `pkg:3nginx/x` refused; `pkg:generic/x?k=%C3%28` (bad UTF-8) and `%G1` refused; raw `é`, space, tab inside refused;
  `withoutVersion()` of example 1 drops `@7.50.3-1` and keeps the qualifiers; `fromParts()` equals `from()` for every
  ECMA example.
- [ ] Contract row [2048-character PURL *(derived: `pkg:generic/` + name padding)*, [`'npm/foo@1'`, `'pkg:npm/a?x=1&x=2'`,
  a 2049-character PURL]]. Absence: no `hasValidTypeRules`, `masked`, `toUrl`, `matches`.
- [ ] Implement; gates; commit `feat: Package URL (ECMA-427)`.

### Task 4: CPE 2.3 formatted string

**Files:** `src/Cpe/{Name,Part,Attribute}.php`, `src/Internal/CpeFields.php`, tests, contract and absence rows.

**Interfaces:**
- `enum Attribute: int` in binding order: `Part = 0`, `Vendor`, `Product`, `Version`, `Update`, `Edition`,
  `Language`, `SwEdition`, `TargetSw`, `TargetHw`, `Other` (values 0–10).
- `enum Part: string { Application = 'a'; OperatingSystem = 'o'; Hardware = 'h'; Any = '*'; NotApplicable = '-'; }`.
- `CpeFields::split(string $afterPrefix): ?list<string>` (split on `:` not preceded by an odd run of `\`; null on a
  trailing lone `\`); `CpeFields::isValidValue(string $field): bool` (clause 5.3.2 rules over the field, with the fs
  quoting set); `CpeFields::rebind(string $field): string` (drops `\` before `.`, `-`, `_`).
- `Cpe\Name` (type `CPE name`; E; `MAX_LENGTH = 2048`): prefix `cpe:2.3:` in any case; 11 fields; part per `Part`;
  language per Figure 6-3; `part(): Part`; `field(Attribute $a): non-empty-string` (bound form); `isAny(Attribute)`,
  `isNotApplicable(Attribute)`; `vendor()`, `product()`, `version()` shortcuts returning `field()`.

- [ ] Tests (IR 7695 first): 6.2.2.3 examples 1–5 accepted unchanged; 6.2.3.3 examples 1–4 accepted, the embedded-`*`
  variant refused; 5.3.2 value strings bound to fs form (`foo\-bar` → `foo-bar`, `\"oh_my\!\"`, `g\+\+`, `9.?`, `sr*`,
  `big\$money`, `foo\:bar`, `back\\slash_software`, `with_quoted\~tilde`, `*SOFT*`, `8.??`, `*8.??`) accepted in a
  field; `**x`, `x*y`, `?x?y` refused; `?` and `??` alone accepted; a field that is exactly `\-` is refused (clause 5.3.2
  item 6: a quoted hyphen alone; rebinding it would turn it into NA); Review Focus 2; the CVE
  schema `cpe23` regex agrees on every accepted test value; language `en-us` and `fra` accepted, `english` refused;
  `CPE:2.3:A:…` stored `cpe:2.3:a:…`; `cpe:/a:…` (2.2 URI) refused.
- [ ] Contract row [2048-character name *(derived)*, [`'cpe:2.3:a:b'`, `'cpe:2.3:a:x*y:*:*:*:*:*:*:*:*:*'`, 2049
  characters]]. Absence: no `toUri`, `fromUri`, `matches`, `masked`.
- [ ] Implement; gates; commit `feat: CPE 2.3 formatted string`.

### Task 5: CVSS v3 vectors

**Files:** `src/Cvss/{Version,Vector,V3Vector}.php`, `src/Internal/CvssV3Metrics.php`, tests, contract and absence
rows.

**Interfaces:**
- `enum Version: string { V3_0 = '3.0'; V3_1 = '3.1'; V4_0 = '4.0'; }`.
- `interface Vector extends StringConvertible, ValueObject` with `version(): Version`, `metric(non-empty-string $name):
  ?non-empty-string` (null when absent or `X`; `\InvalidArgumentException('Unknown CVSS metric.')` for a name the
  version does not define), `metrics(): array<non-empty-string, non-empty-string>` (canonical order, `X` omitted).
- `CvssV3Metrics` (`@internal`): Table 15 as an ordered `array<non-empty-string, non-empty-list<non-empty-string>>`
  (`AV` N,A,L,P; `AC` L,H; `PR` N,L,H; `UI` N,R; `S` U,C; `C`/`I`/`A` H,L,N; `E` X,H,F,P,U; `RL` X,U,W,T,O; `RC`
  X,C,R,U; `CR`/`IR`/`AR` X,H,M,L; `MAV` X,N,A,L,P; `MAC` X,L,H; `MPR` X,N,L,H; `MUI` X,N,R; `MS` X,U,C; `MC`/`MI`/`MA`
  X,N,L,H) and the base set.
- `V3Vector` (type `CVSS v3 vector`; E; `MAX_LENGTH = 117`): `\ACVSS:3\.[01](/[A-Z]+:[A-Z]+)+\z` shape; unknown metric
  or value → `INVALID_FORMAT`; a base metric missing → `MISSING_PART`; a metric twice → `DUPLICATE_PART`.

- [ ] Tests: the v3.0 and v3.1 section 6 examples (preferred order stored unchanged; the non-preferred one reordered,
  `RL:X` dropped); `version()` V3_0 / V3_1; `metric('AV')` `'N'`, `metric('E')` null when absent or `X`,
  `metric('AT')` throws; lower-case vector, `CVSS:3.2/…`, missing `A`, `AV` twice, `AV:Z` refused with their reasons;
  every vector of the Task 0 v3 examples appendix accepted.
- [ ] Contract row [117-character canonical v3.1 vector with every metric non-X, [`'CVSS:3.1/AV:N'`,
  `'CVSS:3.1/AV:N/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:N'`, `'CVSS:3.1/AV:Z/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:N'`]]. Absence:
  no `masked`, `score`, `temporalScore`, `environmentalScore`.
- [ ] Implement; gates; commit `feat: CVSS v3.0 and v3.1 vectors`.

### Task 6: CVSS v3 base score and severity

**Files:** `src/Cvss/Severity.php`, `src/Internal/CvssV3Score.php`, `V3Vector` additions, tests.

**Interfaces:**
- `enum Severity: string { None = 'none'; Low = 'low'; Medium = 'medium'; High = 'high'; Critical = 'critical'; }` with
  `static fromScore(Decimal $score): self` (Table 14 bounds).
- `CvssV3Score::base(array<non-empty-string, non-empty-string> $metrics): non-empty-string` (one decimal): Table 16
  constants (AV N 0.85 A 0.62 L 0.55 P 0.2; AC L 0.77 H 0.44; PR N 0.85, L 0.62 / 0.68 changed, H 0.27 / 0.5 changed; UI
  N 0.85 R 0.62; C/I/A H 0.56 L 0.22 N 0), section 7.1 equations, Appendix A Roundup; bcmath only (no float).
- `V3Vector::baseScore(): Decimal` (vo-base `Finance\Decimal`), `baseSeverity(): Severity`.

- [ ] Tests: every base score of the first.org v3.1 and v3.0 examples appendix (data provider); Review Focus 3;
  `C:N/I:N/A:N` gives `0.0` None; Scope Changed maximum `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` `10.0`; an
  Appendix A edge case whose exact value is within 1e-5 above a tenth *(derived; the test docblock shows the
  arithmetic)*; v3.0 and v3.1 of the same metrics give the same base score; `Severity::fromScore()` at 0.0, 0.1, 3.9,
  4.0, 6.9, 7.0, 8.9, 9.0, 10.0.
- [ ] Absence: still no `temporalScore`, `environmentalScore`.
- [ ] Implement; gates; commit `feat: CVSS v3 base score and severity`.

### Task 7: CVSS v4.0 vector and `VectorParser`

**Files:** `src/Cvss/{V4Vector,VectorParser}.php`, `src/Internal/CvssV4Metrics.php`, tests, contract and absence
rows.

**Interfaces:**
- `CvssV4Metrics`: Table 23 in order (`AV` N,A,L,P; `AC` L,H; `AT` N,P; `PR` N,L,H; `UI` N,P,A; `VC`/`VI`/`VA`/`SC`/
  `SI`/`SA` H,L,N; `E` X,A,P,U; `CR`/`IR`/`AR` X,H,M,L; `MAV` X,N,A,L,P; `MAC` X,L,H; `MAT` X,N,P; `MPR` X,N,L,H; `MUI`
  X,N,P,A; `MVC`/`MVI`/`MVA`/`MSC` X,N,L,H; `MSI`/`MSA` X,N,L,H,S; `S` X,N,P; `AU` X,N,Y; `R` X,A,U,I; `V` X,D,C; `RE`
  X,L,M,H; `U` X,Clear,Green,Amber,Red).
- `V4Vector` (type `CVSS v4 vector`; E; `MAX_LENGTH = 178`): shape `\ACVSS:4\.0(/[A-Za-z]+:[A-Za-z]+)+\z`; unknown name or
  value (case-sensitive) → `INVALID_FORMAT`; base missing → `MISSING_PART`; twice → `DUPLICATE_PART`; out of Table 23
  order → `WRONG_ORDER`. No score (spec decision).
- `VectorParser` (`final`, private constructor): `static parse(string $value): Vector` — after `Input::trim()`, a value
  starting `CVSS:3.0/` or `CVSS:3.1/` goes to `V3Vector::from()`, `CVSS:4.0/` to `V4Vector::from()`, anything else
  `Rules::fail('CVSS vector', Reason::INVALID_FORMAT)`; the class's refusal propagates unchanged.

- [ ] Tests (v4.0 spec first): the base example and its `/E:A` variant, the four valid samples accepted unchanged; the
  six invalid ones refused: `AV:F` and `ui:N` → `INVALID_FORMAT`, `E` twice → `DUPLICATE_PART`, no prefix →
  `INVALID_FORMAT`, `VA` missing → `MISSING_PART`, the reordered BTE → `WRONG_ORDER`; `…/U:Clear` accepted, `U:clear`
  refused; `…/MVC:X` stored without it; `VectorParser::parse()` returns `V4Vector` / `V3Vector` per label, refuses
  `AV:N/AC:L/Au:N/C:P/I:P/A:P` (v2) with the parser's message; `metric('U')`.
- [ ] Contract row [178-character canonical vector *(derived: every metric non-X, `U:Clear`)*,
  [`'CVSS:4.0/AV:F/AC:L/AT:N/PR:N/UI:N/VC:N/VI:L/VA:N/SC:N/SI:N/SA:N'`, the VA-missing vector, the `E` twice vector, the
  reordered vector]]. Absence: `V4Vector` has no `baseScore`, `baseSeverity`, `masked`; `VectorParser` has no `guess`,
  `detect`, `tryParse`.
- [ ] Implement; gates; commit `feat: CVSS v4.0 vector and VectorParser`.

### Task 8: SPDX license expression

**Files:** `src/Spdx/LicenseExpression.php`, `src/Internal/{SpdxToken,SpdxTokenizer,SpdxParser}.php`, tests, contract
and absence rows.

**Interfaces:**
- `SpdxTokenizer::tokens(string $trimmed): ?list<SpdxToken>` (`(`, `)`, operator, identifier with optional `+`, ref);
  null on a character outside `[A-Za-z0-9.+:() -]`, a line break, or a malformed ref.
- `SpdxParser::canonical(list<SpdxToken> $tokens): ?non-empty-string` — recursive descent over the accepted grammar of
  *Decisions* (precedence `+`, `WITH`, `AND`, `OR`), producing the canonical string; null on any grammar breach
  (`INVALID_FORMAT`).
- `LicenseExpression` (type `SPDX license expression`; E syntax; `MAX_LENGTH = 2048`): `identifiers():
  list<non-empty-string>` (license ids with `+` and license refs, in order of appearance, canonical casing),
  `exceptions(): list<non-empty-string>` (WITH right operands), `isSpecial(): bool` (`NONE` or `NOASSERTION` alone),
  `usesUserDefinedReference(): bool`.

- [ ] Tests (annex first): every example of both texts (`CDDL-1.0`, `CDDL-1.0+`, `LicenseRef-23`,
  `LicenseRef-MIT-Style-1`, `DocumentRef-spdx-tool-1.2:LicenseRef-MIT-Style-2`, `LGPL-2.1-only OR MIT OR BSD-3-Clause`,
  `GPL-2.0-or-later WITH Bison-exception-2.2`, `LGPL-2.1-only OR BSD-3-Clause AND MIT`, `(LGPL-2.1-or-later OR
  BSD-3-Clause) AND MIT`) accepted unchanged; Review Focus 4; `MIT  OR   Apache-2.0` stored with single spaces;
  `( MIT )` stored `(MIT)`; `MIT +` and `MIT WITH NONE`, `NONE WITH x`, `MIT OR`, `(MIT`, `MIT)`, `MIT/Apache` refused;
  `AdditionRef-x` as WITH operand accepted, as a left operand refused; `MIT WITH Classpath-exception-2.0+` refused;
  `identifiers()` of the precedence example `['LGPL-2.1-only', 'BSD-3-Clause', 'MIT']`; an inner line break refused.
- [ ] Contract row [2048-character expression *(derived: `MIT OR …` padding)*, [`'MIT OR'`, 2049 characters]].
  Absence: no `isKnown`, `hasValidIdentifiers`, `normalize`, `masked`, `satisfies`.
- [ ] Implement; gates; commit `feat: SPDX license expression syntax`.

### Task 9: Package documentation

**Files:** `vo-software/{README.md,CHANGELOG.md,CLAUDE.md}`, `tests/Static/ReadmeExampleTypes.php`,
`.claude/docs/{README,architecture,domain-model,integrations,known-issues,conventions}.md` (tracked, as in vo-crypto).

- [ ] `README.md` in vo-crypto's order: intro (source rule, "syntax and canonical form only", link to `SOFTWARE.md`,
  the CRA dates with Article 71); Status ("0.1.0, pre-1.0: a minor may break, each break listed in the CHANGELOG");
  Install; Usage (an SBOM component with `PackageUrl` and `Spdx\LicenseExpression`, an advisory with `CveId`,
  `GhsaId`, `EuvdId` and `VectorParser::parse()`, `V3Vector::baseScore()`); Classes (class, source, E/R/F, canonical
  form, accessors); Canonical forms and accepted input; What is not checked (PURL type rules, SPDX List membership,
  record existence) and why; CVSS attribution sentence ("CVSS is owned by FIRST and used by permission"); credentials in
  PURL qualifiers warning; Left out; Backward compatibility; With the bridges; License and NOTICE.
- [ ] `CHANGELOG.md` `## [Unreleased]` → `### Added` per class. `CLAUDE.md` in vo-crypto's shape (commands, Standard
  with `v4.5.2`, Decision table authority, gotchas: PURL lenient parse vs strict canonical, the checksum `%2C`, CPE
  `\.` rebinding, v3 any order vs v4 fixed order, X dropped, Appendix A Roundup over bcmath, SPDX 3.0.1 vs `support/3.0`
  case rules, unsourced storage bounds). `.claude/docs` with what cost time in `known-issues.md`. README examples go
  through `from()` and `tests/Static/ReadmeExampleTypes.php` before they are committed.
- [ ] Commit `docs: vo-software`.

### Task 10: Doctrine types

**Files:** `vo-software-doctrine/src/{Orm,Odm}/<Class>Type.php` (10 each), `src/{Orm,Odm}/TypeRegistrar.php`,
`tests/Support/{Samples.php,Orm/Component.php,Odm/Component.php}`, `tests/Unit/{Orm,Odm}/{TypeRegistrarTest,
StringTypesTest}.php`, `tests/Unit/Contract/{EverySoftwareClassHasATypeTest,ColumnLengthsFollowTheLibraryBoundsTest}.php`,
`tests/Integration/{OrmRoundTripTest,OdmRoundTripTest}.php` (the `.gitkeep` stays).

**Interfaces:** Names, classes and lengths (`NAME` constant; `columnLength()` returns `MAX_LENGTH`): `sw_package_url`
`PackageUrlType` 2048, `sw_cpe_name` `CpeNameType` 2048, `sw_cve_id` `CveIdType` 28, `sw_cwe_id` `CweIdType` 9,
`sw_ghsa_id` `GhsaIdType` 19, `sw_osv_id` `OsvIdType` 255, `sw_euvd_id` `EuvdIdType` 28, `sw_cvss_v3_vector`
`CvssV3VectorType` 117, `sw_cvss_v4_vector` `CvssV4VectorType` 178, `sw_spdx_license_expression`
`SpdxLicenseExpressionType` 2048. Both registrars: `registerAll(): void` (idempotent), `types(): array<non-empty-string,
class-string<Type>>`, same keys, same order.

- [ ] Tests, as vo-crypto-doctrine's: `Samples::strings()` rows `[name, canonical sample, literal length, BAD_STORED,
  at-max]`; `TypeRegistrarTest::testNamesFollowThePrefixConvention` with `/^sw_[a-z0-9]+(?:_[a-z0-9]+)*$/`;
  `StringTypesTest` round trip, null, refused stored value without echoing it, foreign class and plain string refused on
  write; `EverySoftwareClassHasATypeTest` (one type per value object per branch; `Internal\`, `Exception\`, the enums
  `Cvss\Version`, `Cvss\Severity`, `Cpe\Part`, `Cpe\Attribute`, the interface `Cvss\Vector` and `Cvss\VectorParser`
  excluded; count 10); `ColumnLengthsFollowTheLibraryBoundsTest`: `VARCHAR(MAX_LENGTH)` on SQLite via
  `tests/Support/Sqlite.php` (DriverManager; never name `SQLitePlatform`, Rector 2.9.3 renames it onto itself);
  `OrmRoundTripTest`: `cve-2021-44228` stored `CVE-2021-44228`, the reordered v3.1 vector stored canonical, the
  2048-character PURL survives a flush and reload; `OdmRoundTripTest` the same with MongoDB (skips without
  `MONGODB_URI`). `php tools/check-autoload-isolation.php src/Orm …` and `src/Odm` pass.
- [ ] Implement; gates with the local profile; `README.md`, `CHANGELOG.md`, `CLAUDE.md` ("Adding a class of
  vo-software"; release order: domain tag first), `.claude/docs`; commit `feat: Doctrine types for vo-software`.

### Task 11: Review

The controller runs this task itself, one agent at a time.

- [ ] PhpStorm `get_inspections` on every PHP file of both repositories if the MCP is reachable (otherwise say so);
  fix actionable findings.
- [ ] `/acc:code-review high` on each repository; fix every finding, Suggestions included; re-run when the fixes are
  non-trivial. Check by hand: every refused sample's message against the input, every `@see` against `SOFTWARE.md`,
  every branch against the Decision table, every vector against the Task 0 appendix (and every *derived* one marked),
  no `ctype_*`, `mb_*`, `gmp_*`, float arithmetic in `src/Internal/CvssV3Score.php`, no data table in `src/`, NOTICE
  present and not export-ignored, every `MAX_LENGTH` equal to its longest sample in characters.
- [ ] Refresh the local tools; gates in both repositories; commit `fix: review of 0.1.0`.

### Task 12: Push, CI and tag 0.1.0

Gated on the owner: `msstc4php/vo-software` and `msstc4php/vo-software-doctrine` do not exist on GitHub yet. Until the
owner says they exist, stop here and ask (`spd-say "Need review"`).

- [ ] `git remote add origin git@github.com:msstc4php/vo-software.git` (and `…-doctrine.git`); refresh the local tools;
  gates; `git push -u origin main`; all CI jobs green (templates, check, PHPUnit 8.4/8.5 highest and 8.4 lowest, BC
  check skips without a tag, Infection).
- [ ] `vo-software` `CHANGELOG.md` `## [0.1.0] - <date UTC>`, README status line, commit `docs: changelog for 0.1.0`,
  push, green CI; **ask the owner**, then tag `v0.1.0` and push the tag; the owner publishes it on Packagist (or the
  Packagist API token route of the memory note, which the owner allows for new msstc4php packages).
- [ ] `vo-software-doctrine`: CI resolves `msstc4php/vo-software ^0.1` only after the domain tag is on Packagist: push,
  re-run the failed jobs once it is; changelog `0.1.0`, push, green CI; **ask the owner**, then tag `v0.1.0`. GitHub
  release pages if `gh` is authenticated.

### Task 13 (follow-up, after release): bundle minors and the family table

Not part of 0.1.0. Starts once both packages are on Packagist; use the next free minor on each branch (today 1.x is at
`v1.5.0`, 2.x at `v2.4.0`, so `1.6.0` / `2.5.0` unless another package registers first).

- [ ] `vo-base-bundle` branch `main` (1.x), as `6b5351b` did for e-invoicing / crypto / postal: `SoftwareOrmRegistrar` /
  `SoftwareOdmRegistrar` appended to `DOMAIN_ORM_REGISTRARS` / `DOMAIN_ODM_REGISTRARS`, `domain_types` info text,
  `suggest`, `composer-ci.json`, the lowest-dependencies CI cell, README, `CHANGELOG.md` ("`msstc4php/vo-software-doctrine`
  joins … (type names `sw_*`)"), the ORM and ODM kernel tests asserting one `sw_*` type each; gates; commit; push; green
  CI; **ask the owner**, tag. The same on `2.x` (cherry-pick).
- [ ] `vo-base/README.md` family table rows for `msstc4php/vo-software` and `msstc4php/vo-software-doctrine` 0.1.0 and
  the bundle versions as tagged. Stage `README.md` only; commit `docs: family table with vo-software 0.1.0`; push.

---

## Source notes outline: `docs/sources/SOFTWARE.md`

Read window of this plan: 2026-12-08, 17:49Z to 17:58Z UTC (text only; HTML and PDF converted locally with
`pdftotext` / Python `-I`; nothing executed). Task 0 re-reads and adds its own window. Hosts: `www.ecma-international.org`
/ `ecma-international.org`, `ecma-tc54.github.io`, `raw.githubusercontent.com`, `api.github.com`, `nvlpubs.nist.gov`,
`csrc.nist.gov`, `docs.github.com`, `cwe.mitre.org`, `euvd.enisa.europa.eu`, `euvdservices.enisa.europa.eu`,
`www.first.org`, `spdx.github.io`, `spdx.org`, `publications.europa.eu`.

1. **Why now (legal):** Regulation (EU) 2024/2847 (CRA), `https://publications.europa.eu/resource/celex/32024R2847`
   (xhtml, read 17:51Z): Article 71(2) application dates (11 Dec 2027; Article 14 from 11 Sep 2026; Chapter IV from
   11 Jun 2026); Article 3 SBOM definition; Annex I Part II point (1). Directive (EU) 2022/2555 (NIS2),
   `https://publications.europa.eu/resource/celex/32022L2555` (read 17:51Z): Article 12(2) European vulnerability
   database. Licence: EU reuse (Commission Decision 2011/833/EU), quoted facts only.
2. **PURL:** ECMA-427 2nd edition, December 2026: `https://ecma-international.org/publications-and-standards/standards/ecma-427/`
   (page `dateModified` 2026-12-08T16:08:37Z, read 17:49Z) and the HTML text `https://ecma-tc54.github.io/ECMA-427/`
   (title "Draft ECMA-427 2nd Edition / December 8, 2026"; read 17:49Z): clauses 2 (canonical representation, reject
   invalid), 5.2–5.7, Annex B, Annex C ABNF (informative). Ecma copyright notice (derivative works limited; BSD for
   embedded software): restate, do not copy. purl-spec repository `https://github.com/package-url/purl-spec` commit
   `df21d206934757db4615b4887f83754cc3287459` (2026-12-03), MIT: `docs/specification/how-to-parse.md`,
   `how-to-build.md`, `ECMA-427-2nd_Edition-Release_notes.md` (5.6.1 "shall" → "should" for `pkg://`; new 5.7),
   `tests/spec/specification-test.json`, `tests/types/*.json` (42 files). Status: reached. Note: the 1st edition
   (December 2025) named in the research is superseded.
3. **CPE:** NIST IR 7695, "Common Platform Enumeration: Naming Specification Version 2.3", August 2011,
   `https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir7695.pdf` (read 17:50Z), landing page
   `https://csrc.nist.gov/pubs/ir/7695/final`: clauses 5.2, 5.3.1, 5.3.2 (Figure 5-1), 5.3.3, 6.2 (Figure 6-3),
   6.2.2.2 `process_quoted_chars`, 6.2.3.2 `add_quoting`, examples 6.2.2.3 and 6.2.3.3. Licence: US government work
   (not separately confirmed on the page). Cross-check: CVE schema `cpe23` pattern (CC0).
4. **CVE / CWE:** CVE Record Format schema, `CVEProject/cve-schema` `schema/CVE_Record_Format.json`, main commit
   `ce5f5c865f14dc40a6548d36b74751abca1c588a` = release `v5.2.0` (2025-10-29), CC0-1.0 (read 17:49Z): `cveId` pattern and
   description, `cweId` pattern and lengths, `uriType` / `cpe23` / `cpe22and23` `maxLength` 2048, `packageURL` examples
   ("MUST NOT include a version"). cve.org ID-syntax page: **unreachable** (JavaScript application; `cve.mitre.org`
   redirects there). CWE Terms of Use `https://cwe.mitre.org/about/termsofuse.html` (read 17:50Z): free use with
   MITRE's copyright designation reproduced when copying CWE content; we copy none (ID shape only).
5. **GHSA:** GitHub Docs, "GitHub Advisory database",
   `https://docs.github.com/en/code-security/concepts/vulnerability-reporting-and-management/github-advisory-database`
   (read 17:50Z): "GHSA-xxxx-xxxx-xxxx", alphabet `23456789cfghjmpqrvwx`, "All letters are lowercase", the regular
   expression. GitHub Docs licence (CC-BY-4.0 for docs) **not confirmed** this session: restate only.
6. **OSV:** OSV schema 1.9.3 (2026-11-30), `ossf/osv-schema` commit `55b2125a1ad8d0fbf636057952b302ecc40ef3b9`,
   Apache-2.0: `docs/schema.md` "id, modified fields" and "Character set constraints", `validation/schema.json`
   `idFormat` and `prefix` patterns, CVSS v3 / v4 vector patterns (cross-check). Read 17:50Z.
7. **EUVD:** ENISA EUVD API documentation text served inside `https://euvd.enisa.europa.eu/` (static bundle
   `main.e83abc22.js`, read 17:51Z): "an EUVD ID … e.g., id=EUVD-2025-4893", "euvdId — EUVD identifier (e.g.,
   EUVD-2021-9696)"; API sample `https://euvdservices.enisa.europa.eu/api/lastvulnerabilities` (ids `EUVD-2026-148200`
   …). No written grammar exists: **format only**, status "not confirmed" for any rule beyond the examples. ENISA terms
   not read: examples quoted as facts.
8. **CVSS:** FIRST, `https://www.first.org/cvss/v4.0/specification-document`, `…/v3.1/specification-document`,
   `…/v3.0/specification-document` (read 17:52Z): licensing paragraph (v4.0 and v3.1 pages; absent on the v3.0 page),
   v3.x section 6 (any order valid, Table 15), v3.1 section 7 equations, Table 16 constants, Appendix A Roundup, v3.0
   section 8 and its "Round up" definition, Table 14 severity; v4.0 "Vector String" (fixed order, case-sensitive, Table
   23, valid and invalid examples) and "Scores of all MacroVectors" pointing to `FIRSTdotorg/cvss-v4-calculator`
   `cvss_lookup.js` (BSD-2-Clause per the GitHub API; not embedded). Examples: `https://www.first.org/cvss/v3.1/examples`
   (28 base scores, read 17:53Z); `…/v3.0/examples` to be read in Task 0. Pages are "Copyright … FIRST … All Rights
   Reserved": rules restated, constants are facts of the equations, attribution in NOTICE.
9. **SPDX:** SPDX Specification 3.0.1, Annex B, `https://spdx.github.io/spdx-spec/v3.0.1/annexes/spdx-license-expressions/`
   (read 17:54Z): operators all-upper or all-lower, identifiers case-insensitive, `LicenseRef-` prefix case-sensitive,
   whitespace and/or parentheses around AND / OR. `spdx/spdx-spec` branch `support/3.0` commit
   `34217620f03dac43fbe00b717c13fc3f4505a6bb` (2026-11-14), `docs/annexes/spdx-license-expressions.md`: "completely
   case-insensitive", `NONE` / `NOASSERTION`, complete grammar with precedence; `develop` adds the casing
   recommendation for 3.1. Licence: Community-Spec-1.0 and CC-BY-3.0 (repository LICENSE, read). SPDX License List data:
   `spdx/license-list-data` (no LICENSE, README silent), `https://spdx.org/licenses/` (version 3.29.0, 2026-09-16, no
   licence statement), `spdx/license-list-XML` LICENSE (a shell script): **not confirmed** → not embedded.
10. **Already covered elsewhere:** SemVer (vo-base `Format\SemVer`).

Each section ends with "Used for" (class and rule) and "Not used for" (what the source says that 0.1 leaves out).
