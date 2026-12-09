# Customs identifiers plan: `vo-customs` and `vo-customs-doctrine` 0.1.0

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Two new local repositories next to the siblings, `msstc4php/vo-customs` 0.1.0 (EORI number, MRN, customs
office code, decision reference number, IOSS number, IOSS intermediary number, SEED excise number, EMCS ARC) and
`msstc4php/vo-customs-doctrine` 0.1.0 (ORM and ODM types `customs_*`), pushed and tagged once the owner has created the
GitHub repositories. Bundle registration is a follow-up minor of vo-base-bundle (1.7.0 / 2.6.0).

**Architecture:** Every value object is a string value object (`AbstractStringValueObject`) whose canonical string is
the full identifier, so `ValueObjectMapper` and every bridge handle it with no codec. All values are short fixed-layout
ASCII strings: one check path per class (raw bound, trim, bound, upper-case, one anchored `preg_match`), accessors slice
`$this->value` (no cached state; serialization keeps only the value). Two small code lists from Regulation 2015/2447
become enums (`MrnProcedure`, `DecisionType`). Whether a class enforces (E), reports (R) or only formats (F) is fixed by
the spec and recorded once, in Task 0; later tasks implement the branch Task 0 recorded. 0.1.0 has only F classes.

**Tech Stack:** PHP 8.4, `msstc4php/vo-base ^1.4`, `msstc4php/vo-base-doctrine ^1.3`, PHPUnit, PHPStan max, Infection.

**Spec:** `vo-base/docs/brainstorms/2026-12-09-customs-requirements.md` (binding, including its four "owner rulings
needed" defaults). Research: `next-packages-research.md` (session scratchpad,
`/tmp/claude-1000/-home-user-PhpstormProjects-projects-value-objects/62b0f48f-a8c3-478f-be87-c11310606067/scratchpad/`)
and the reading of 2026-12-09 15:12Z–15:55Z UTC recorded in this plan's *Source notes outline*. Where this plan says
nothing, the as-built conventions of `../vo-software` and `../vo-software-doctrine` apply (scaffold, composer files,
`Internal\{Input,Rules,Reason,Slice,Bound}`, the contract test's `rows()`, `ApiAbsenceTest`, `docs/sources/<NAME>.md`
with its Decision table and Storage bounds, tracked `.claude/docs`, `tests/Integration/.gitkeep`, `tests/Static/`
README example types, the bridge's `tests/Support/Sqlite.php`, CI `ref: v4.5.2`, `rector/rector ^2.9.4`, no
`conflict` section). Masking follows `../vo-documents` (`Contract\Maskable`).

## Global Constraints

The family's rules, verbatim from the spec:

- Structure and checks only from a primary text that was actually read. Otherwise format only.
- Never refuse a still-valid value: where two editions of a source differ, the more permissive one decides what is
  accepted; the canonical form follows the newer text. A check found later becomes report-only (`hasValid…(): ?bool`,
  null when no rule applies) in a minor.
- `__toString()` / `jsonSerialize()` give the full canonical value.
- Exception messages carry no part of the input, not even its length. Factories never pick silently; no accessor
  decodes a field whose meaning depends on an edition the string does not carry.
- No licensed or "All rights reserved" table is embedded; rules restated in our own words. EU legal texts are reused
  under Commission Decision 2011/833/EU, Articles 4 and 6(2)(a)-(b) (acknowledge the source, do not distort the
  meaning); the two embedded code lists (MRN procedure identifiers, CL-3101) carry that acknowledgement in `NOTICE` and
  `docs/sources/CUSTOMS.md`. Commission web pages are quoted as facts only.
- Masking per class as in the spec: `Eori` and `Excise\ExciseNumber` implement vo-base `Contract\Maskable`; no other
  class does.
- Structure and canonical form only: no network, no register, no check-character computation, no country list.

Lessons from the sibling review rounds (SDD ledger of vo-software and earlier families), binding here:

- **Bound the raw input first.** `Bound::raw()` refuses any input longer than `Bound::MAX_RAW_BYTES = 1024` with
  `TOO_LONG` before `trim`, `strtoupper` or any regular expression runs (owner default; cost: a valid id wrapped in
  more than ~1 KB of whitespace is refused). Then `Input::trim()`, then `Bound::check()` against `MAX_LENGTH`. Every
  class has a **hostile 1 MiB input** test (`str_repeat('A', 1 << 20)` and 1 MiB of spaces around a valid value), both
  refused `TOO_LONG`.
- **Native functions only.** `strtoupper` (ASCII-only, locale-independent since PHP 8.2), `substr`, `strlen`,
  `preg_match` with `\A…\z`; no `ctype_*`, no `mb_*`, no `gmp_*`, no `bcmath` and no float in `src/`. (If a later
  report-only check needs bcmath, every call passes an explicit scale.) UTF-8 never needs checking: the shape regex
  admits ASCII only.
- **One canonical assembly path.** `from()` → `parse()` is the only way a value is built. 0.1.0 has no secondary
  factory; any later one builds the string and calls `from()`, and its tests prove it refuses with exactly the reason
  `from()` gives for the same content (**`from()` is the reference for refusal reasons**).
- **Never refuse what the source allows**, each with its own explicit test: lower-case input (stored upper), every
  a2 prefix including `EL`, `XI`, `GB`; an MRN whose 17th character is a digit or a letter outside the Annex B table; an
  ARC of the 684/2009 layout; a one-character EORI identifier; a decision reference with an unknown type code.
- **Generator tests** per class with `new \Random\Randomizer(new \Random\Engine\Mt19937(<fixed seed>))`, 500 values
  each: build random field values from the field table, assemble, `from()`, assert the canonical string, every
  accessor, the lower-case variant equal, and (masked classes) the mask shape. The seed is a class constant in the test.
- `MAX_LENGTH` counts characters of the longest stored value; every bound is sourced (no owner default) and recorded in
  `CUSTOMS.md` Storage bounds; the contract test's longest sample has exactly that length.
- A report-only method returns `null` when no rule applies. 0.1.0 has **no** report-only method; `ApiAbsenceTest` pins
  that (`hasValidCheckDigit`, `hasValidCheckCharacter`, `hasValidNationalFormat` absent everywhere).
- Messages carry no input. Every refusal test asserts the exact message string.
- Each task's tests use the primary sources' own examples first (`16DE9876AB889012R1`, `14DE9876AB889012X1`, the field
  examples `21` / `RO` / `9876AB889012` / `B` / `1`, `BEBRU000`, `IT0830AB`, `PL` + `2005764CL78`, the ARC field
  examples of both editions). A value marked *(derived)* was assembled by the plan author from field examples; its test
  docblock says so. No source prints a full EORI, IOSS, intermediary or decision reference example: those samples are
  all *(derived)*.
- **`#[CoversClass]` for every type** in the bridge's round-trip tests (one attribute per type class used).

Packages and tooling:

- `msstc4php/vo-customs`: namespace `MSSTC4PHP\ValueObject\Customs\`; `require`: `php >=8.4`, `msstc4php/vo-base ^1.4`.
- `msstc4php/vo-customs-doctrine`: namespace `MSSTC4PHP\ValueObject\Customs\Doctrine\`; `require`: `php >=8.4`,
  `msstc4php/vo-customs ^0.1`, `msstc4php/vo-base-doctrine ^1.3`.
- Repositories: `/home/user/PhpstormProjects/projects/value-objects/msstc4php/vo-customs` and `…/vo-customs-doctrine`,
  `git init -b main`, no remote until Task 10.
- Tool configs byte-identical to the `php84` templates of `/home/user/PhpstormProjects/msstc4symfony/bundle-standard`
  tag **`v4.5.2`** — `.php-cs-fixer.dist.php`, `rector.php`, `phpstan-ci.neon`, `phpunit.xml.dist`, `infection.json5`,
  `Makefile`, `.gitignore`; `phpstan.dist.neon` differs only by `level: max`; never edited. `require-dev` as
  vo-software's (`rector/rector ^2.9.4`). If a newer bundle-standard tag exists when Task 1 runs, stop and ask.
- `composer.json` and `composer-ci.json` install from Packagist (no `repositories`), no `conflict` section.
  `composer-local.json` (gitignored) adds path repositories with `"symlink": true`: `../vo-base` (`dev-main as 1.4.1`);
  for the bridge also `../vo-base-doctrine` (`dev-main as 1.3.1`) and `../vo-customs` (`dev-main as 0.1.0`).
- CI `EXTENSIONS`: `mbstring, xml, ctype, iconv, intl, bcmath` (bcmath for vo-base); the bridge's the same plus
  `mongodb, pdo_sqlite`. Cron (unused slots): `'19 5 * * 1'`, bridge `'22 5 * * 1'`.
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
- Every class cites its source with `@see` (cs-fixer rewrites `@link`) and the `CUSTOMS.md` section. Code comments in
  English, minimal. Strict PHPStan types. Dates in UTC.

## Decisions this plan makes

- **Exception:** one family, `Exception\InvalidCustomsIdentifierException` (`final`, extends vo-base
  `InvalidValueObjectException`). Messages are `<type> <reason>.`; reasons in `Internal\Reason`: `INVALID_FORMAT` `has an
  invalid format`, `OTHER_SCHEME` `carries the prefix of another identifier` (only `IossNumber` ⇄ `IntermediaryNumber`),
  `TOO_LONG` `is longer than this library stores` (raw bound and `MAX_LENGTH`). Type names: `EORI number`, `MRN`,
  `customs office code`, `decision reference number`, `IOSS number`, `IOSS intermediary number`, `excise number`,
  `ARC`.
- **Check order:** `Bound::raw` (`TOO_LONG`); `Input::trim`; `Bound::check(MAX_LENGTH)` (`TOO_LONG`); `strtoupper`;
  scheme prefix (`OTHER_SCHEME`, IOSS / intermediary only); shape (`INVALID_FORMAT`).
- **Shapes** (after upper-casing; `[A-Z0-9]` for every `an` field per owner ruling 1 default):
  - `Eori`: `\A[A-Z]{2}[A-Z0-9]{1,15}\z`.
  - `Mrn`: `\A[0-9]{2}[A-Z]{2}[A-Z0-9]{12}[A-Z0-9][A-Z0-9]\z` (position 17 alphanumeric, not `a1`: Editions).
  - `CustomsOfficeCode`: `\A[A-Z]{2}[A-Z0-9]{6}\z`.
  - `DecisionReferenceNumber`: `\A[A-Z]{2}[A-Z0-9]{4,33}\z` (type an3–4 + reference an1–29, total ≤ 35).
  - `IossNumber`: `\AIM[0-9]{3}[0-9]{6}[0-9]\z`; `IntermediaryNumber`: `\AIN[0-9]{10}\z`; the other's prefix →
    `OTHER_SCHEME` *(never picks: `IossNumber::from('IN…')` is refused, not converted)*.
  - `ExciseNumber`: `\A[A-Z]{2}[A-Z0-9]{11}\z`.
  - `AdministrativeReferenceCode`: `\A[0-9]{2}[A-Z]{2}[A-Z0-9]{16}[0-9]\z` (both editions).
- **Accessors** (all return `non-empty-string` slices unless stated): `Eori::countryPrefix()`, `identifier()`;
  `Mrn::year(): int<0, 99>` (two digits as printed; no century guess), `countryPrefix()`, `uniqueIdentifier()`
  (positions 5–16), `procedureCharacter()` (17), `procedureUnderAnnexB(): ?MrnProcedure`, `checkCharacter()` (18);
  `CustomsOfficeCode::countryPrefix()`, `officeNumber()`; `DecisionReferenceNumber::countryPrefix()`,
  `decisionType(): ?DecisionType`, `reference(): ?non-empty-string` (null when `decisionType()` is null: the split is
  unknown); `IossNumber` / `IntermediaryNumber::countryOfIdentificationCode()` (n3), `countryOfIdentification():
  ?CountryCode` (vo-base `CountryCode::fromNumeric()`, its `InvalidCountryCodeException` caught → null),
  `serialNumber()` (n6), `checkDigit()`; `ExciseNumber::countryPrefix()`, `nationalCode()`;
  `AdministrativeReferenceCode::year(): int<0, 99>`, `countryPrefix()`, `nationalCode()` (positions 5–20, both
  editions), `checkDigit()`. No movement-type accessor (spec, Editions).
- **`DecisionType` split:** after the country prefix, a 4-character CL-3101 code is tried, then a 3-character one; the
  first exact match wins only if Task 0 has recorded that no CL-3101 code is a prefix of another (true for the list
  read: the only 4-character codes are `AEOC`, `AEOS`, `AEOF` and `AEO` is not a code). If Task 0 finds a prefix pair,
  `decisionType()` returns null for a string matching both. A string whose type is unknown is accepted (`decisionType()`
  null) — never refused, never guessed.
- **`MrnProcedure`:** string-backed enum of the Annex B table (A, B, C, D, E, J, K, L, M, P, R, S, T, U, V, W, Z), case
  names in English from the table (`ExportOnly`, `ExportAndExitSummaryDeclaration`, …), docblock noting that Annex C
  and older MRNs use other meanings; `procedureUnderAnnexB()` = `MrnProcedure::tryFrom(procedureCharacter())`.
- **Masking:** `masked()` keeps the two-letter prefix and the last 4 characters of the identifier part (last 3 when the
  part has 5–8 characters, none when it has 4 or fewer), every other identifier character `*`; result length equals the
  value's length. `ExciseNumber` (11-character part) → `PL*******CL78`.
- **Storage bounds (all sourced, recorded in `CUSTOMS.md`):** `Eori` 17 (Annex 12-01 Title I D.E. 1 `an..17`; Title
  II a2 + an..15), `Mrn` 18 (field table), `CustomsOfficeCode` 8 (DEF-3107 a2 + an6; 2022/1636 code list 4),
  `DecisionReferenceNumber` 35 (DEF-3106 "cannot exceed the maximum of 35"), `IossNumber` 12 and `IntermediaryNumber`
  12 (format strings), `ExciseNumber` 13 (code list 1 a2 + an11; 2022/1636 Annex I `an13`), `AdministrativeReferenceCode`
  21 (2022/1636 Annex I `an21`; code list 2 of both editions).
- **Doctrine:** type names `customs_eori`, `customs_mrn`, `customs_office_code`, `customs_decision_reference_number`,
  `customs_ioss_number`, `customs_intermediary_number`, `customs_excise_number`, `customs_excise_arc`; type classes flat
  (`Orm\EoriType`, `Orm\MrnType`, `Orm\CustomsOfficeCodeType`, `Orm\DecisionReferenceNumberType`, `Orm\IossNumberType`,
  `Orm\IntermediaryNumberType`, `Orm\ExciseNumberType`, `Orm\AdministrativeReferenceCodeType`); `columnLength()`
  returns the class's `MAX_LENGTH`; the test samples carry the length as a literal. The full (unmasked) value is stored.
- **Out of this plan:** everything in the spec's "Left out" list; the vo-base-bundle minors (Task 11, after release);
  the showcase use.

## Review Focus

1. Editions: `05ES7R19YTE17UIC8J4P9` *(derived, 2022/1636 fields)* and `05ES7R19YTE17UIC8J459` *(derived, 684/2009
   fields)* both accepted; `AdministrativeReferenceCode` has no movement-type method; `14DE9876AB889012X1` (2015/2447
   original Annex B example) accepted with `procedureUnderAnnexB()` null; an MRN with a digit at position 17 accepted;
   `16DE9876AB889012R1` (Annex C example) gives `MrnProcedure::ImportDeclarationOnly`.
2. Never pick: `IossNumber::from('IN3720000014')` refused `IOSS number carries the prefix of another identifier.`;
   `DecisionReferenceNumber::from('DEXYZ1234')` accepted with `decisionType()` and `reference()` null;
   `DEAEOF1234567` *(derived)* gives `DecisionType::AEOF`, reference `1234567`.
3. Masking: `Eori::from('it' . <16-character codice-fiscale-shaped identifier>)` *(derived)* masked keeps `IT` and the
   last four; `__toString()` and `jsonSerialize()` give the full value; `Mrn`, `AdministrativeReferenceCode`,
   `IossNumber` do not implement `Maskable`.
4. Hostile input: a 1 MiB string and a valid value wrapped in 1 MiB of spaces refused `TOO_LONG` by every class, with
   no regex run on them (a test asserts the raw bound is checked before `trim` by using input that would trim to a
   valid value).
5. Messages: no refused sample's message contains any character run of the input longer than the type name (a helper
   assertion in the contract test, as in vo-software).

---

### Task 0: Primary sources and the decision table

**Files:** `vo-customs/` (`git init -b main`, nothing else yet), `vo-customs/docs/sources/CUSTOMS.md`,
`vo-customs/NOTICE`.

**Interfaces:** Produces the **Decision table** at the top of `CUSTOMS.md` (class, E/R/F, section link, read time UTC),
the **Storage bounds** subsection, the **Code lists** subsection (MRN procedure identifiers, CL-3101 in full) and the
**Test vectors** appendix later tasks copy from. Later tasks read their branch from the table; none re-opens a
decision.

- [ ] Re-fetch every source in the *Source notes outline* below (text only; `allowed_domains` per row; EUR-Lex only via
  `publications.europa.eu`, consolidated versions found with the SPARQL query in the outline), record the re-read
  window in UTC, and fill the outline. If a newer consolidated version of 2015/2447 or 2022/1636 exists, read it and
  record any change; where a re-read differs from this plan, record the quote and flip the affected task's decision in
  the same commit, saying so.
- [ ] Trace the Annex B MRN table and the D.E. 13 16 034 000 IOSS / SEED text to the amending act that inserted them
  (consolidated texts have no legal value; cite the Official Journal act by CELEX).
- [ ] **Bounded check-character search** (at most 30 minutes, official hosts only: `taxation-customs.ec.europa.eu`,
  `circabc.europa.eu`, `ec.europa.eu`, national customs administrations): the MRN check character (NCTS-P5 DDNTA / AES /
  ICS2 functional specifications), the EMCS ARC check digit (FESS), the IOSS check digit. Record every URL tried and its
  status (reached / unreachable / not confirmed). If an official text with an algorithm is read, record it verbatim (EU
  reuse) and add a plan amendment: the class gains report-only `hasValidCheckCharacter(): ?bool` (MRN) /
  `hasValidCheckDigit(): ?bool` (ARC, IOSS) in its task, with that text's worked examples as tests, and the absence row
  is removed. Otherwise the classes stay F and `CUSTOMS.md` says "not found" with the URLs.
- [ ] Header as `SOFTWARE.md` (rule, branch words, status words reached / archive / not confirmed / unreachable, read
  windows, text only, licence handling with the 2011/833/EU reuse basis) and the spec's four owner-ruling defaults with
  the owner's answers if given by then.
- [ ] Decision table, fixed by the spec: F `Eori`, `Mrn`, `CustomsOfficeCode`, `DecisionReferenceNumber`,
  `Vat\IossNumber`, `Vat\IntermediaryNumber`, `Excise\ExciseNumber`, `Excise\AdministrativeReferenceCode`; rows
  `MrnProcedure`, `DecisionType` ("—").
- [ ] **Code lists** subsection: the Annex B procedure-identifier table (17 codes, with the Annex C differences side by
  side), and CL-3101 extracted in full (code, description, former Annex A column), with the prefix check ("no code is a
  prefix of another": yes / no, which pairs).
- [ ] **Editions** subsection: the ARC tables of 684/2009 and 2022/1636 side by side; the Annex B / Annex C MRN codes;
  the pre-UCC MRN layout marked **not read** unless Task 0 reads Regulation (EEC) No 2454/93 (then quote it).
- [ ] **Storage bounds** with the source line for each bound (Decisions).
- [ ] **Test vectors** appendix: every example printed in the texts (MRN `16DE9876AB889012R1`, `14DE9876AB889012X1`;
  the field examples of the Annex B MRN table and both ARC tables; `BEBRU000`; `IT0830AB`; `PL` / `2005764CL78`), each
  with source and line; then the *(derived)* samples later tasks use, each marked.
- [ ] `NOTICE`: "msstc4php/vo-customs, Copyright (c) 2026 Maxim Shamaev (MIT License, see LICENSE)"; "Identifier
  structures and the code lists in `src/MrnProcedure.php` and `src/DecisionType.php` are taken from Commission
  Implementing Regulation (EU) 2015/2447, Commission Delegated Regulation (EU) 2022/1636, Commission Regulation (EU)
  No 612/2013 and Commission Regulation (EC) No 684/2009, © European Union, https://eur-lex.europa.eu/, reused under
  Commission Decision 2011/833/EU". `.gitattributes` keeps `NOTICE` in the package.
- [ ] "Format only" and "Left out" lists with reasons (spec).
- [ ] Commit `docs: customs identifier sources and decisions`.

### Task 1: Scaffold both repositories

**Files:**
- `vo-customs/`: tool configs (Global Constraints), `composer.json`, `composer-ci.json`, `composer-local.json`,
  `deptrac.yaml`, `.editorconfig`, `.gitattributes`, `LICENSE`, `phpstan-baseline.neon`, `SECURITY.md`,
  `.github/workflows/checks.yml`, `CLAUDE.md` (stub), `src/Exception/InvalidCustomsIdentifierException.php`,
  `src/Internal/{Reason,Input,Rules,Slice,Bound,Mask}.php`, `tests/Unit/CustomsContractTest.php`,
  `tests/Unit/ApiAbsenceTest.php`, `tests/Unit/Internal/{InputTest,RulesTest,SliceTest,BoundTest,MaskTest}.php`,
  `tests/Integration/.gitkeep`;
- `vo-customs-doctrine/` (`git init -b main`): the same set from `vo-software-doctrine` (with
  `tools/check-autoload-isolation.php`, its `deptrac.yaml`, its workflow with the MongoDB service,
  `tests/Support/Sqlite.php`), empty registrars `src/{Orm,Odm}/TypeRegistrar.php`, `tests/Integration/.gitkeep`.

**Interfaces:** Produces:
- `Input::trim(string $value): string` (space, tab, CR, LF at both ends only).
- `Rules::fail(non-empty-string $type, non-empty-string $reason): InvalidCustomsIdentifierException`.
- `Slice::of(string $value, int $offset, ?int $length = null): non-empty-string` (`\LogicException` on empty).
- `Bound::MAX_RAW_BYTES = 1024`; `Bound::raw(string $value, non-empty-string $type): void` (`strlen` >
  `MAX_RAW_BYTES` → `TOO_LONG`); `Bound::check(string $value, positive-int $max, non-empty-string $type): void`.
- `Mask::keepPrefixAndTail(non-empty-string $value, positive-int $prefixLength): non-empty-string` (the Decisions rule;
  same length as the input).
- `CustomsContractTest::rows()`: `array<class-string<AbstractStringValueObject>, array{non-empty-string,
  list<non-empty-string>}>` = class ⇒ [longest accepted sample, refused samples, one per reason the class gives]; the
  generic tests: longest sample length = `MAX_LENGTH`, every refused sample's message free of input, the 1 MiB hostile
  inputs refused `TOO_LONG`, round trip through `jsonSerialize()`; later tasks add rows. `ApiAbsenceTest::absent()`:
  rows `[class, method]`.

- [ ] Copy the tool configs from the `v4.5.2` templates; run the `templates` job's compare script locally: no output,
  exit 0. `composer*.json` as vo-software's without `ext-bcmath`, with this name, description ("Value objects for EU
  customs and excise identifiers: EORI, MRN, customs office code, decision reference number, IOSS and intermediary
  numbers, SEED excise number and EMCS ARC."), keywords (`value-object`, `customs`, `eori`, `mrn`, `ioss`, `excise`,
  `emcs`, `arc`, `seed`, `aeo`, `union-customs-code`, `ddd`), `suggest` the bridge. `.gitattributes` from vo-software
  (NOTICE not export-ignored). `SECURITY.md`: "No version is released yet; `main` is supported until 1.0."
  `checks.yml`: vo-software's with `EXTENSIONS`, `ref: v4.5.2`, cron per Global Constraints.
- [ ] Tests: `InputTest` (vo-software's three cases); `RulesTest` (`INVALID_FORMAT`, `OTHER_SCHEME` messages);
  `SliceTest`; `BoundTest` (raw: 1024 bytes pass, 1025 refused, 1 MiB refused; check: 3 with max 3 passes, 4 refused
  `X is longer than this library stores.`); `MaskTest` (parts of 1, 4, 5, 8, 9, 15 characters; length preserved);
  `CustomsContractTest` (the exception is final and extends the vo-base base; row tests skip on an empty `rows()`);
  `ApiAbsenceTest` with an empty provider that skips.
- [ ] Gates in both repositories (the bridge's contract tests come in Task 8); commit `chore: scaffold` in each.

### Task 2: EORI number and customs office code

**Files:** `src/{Eori,CustomsOfficeCode}.php`, tests (incl. generator tests), contract and absence rows.

**Interfaces:** Both `final`, extend `AbstractStringValueObject`; `Eori implements Maskable`.
- `Eori` (type `EORI number`; F; `MAX_LENGTH = 17`): shape and accessors per Decisions; `masked()`.
- `CustomsOfficeCode` (type `customs office code`; F; `MAX_LENGTH = 8`).

- [ ] Tests: `BEBRU000` and `IT0830AB` accepted unchanged, country `BE` / `IT`, office `BRU000` / `0830AB`; `bebru000`
  stored upper; 7 and 9 characters refused; `BE-BRU000` refused. EORI *(derived)*: `DE1` (one-character identifier)
  accepted; `GB123456789000`, `XI123456789000`, `ELABC123` accepted with their prefixes; 17 characters accepted, 18
  `TOO_LONG`; `1E123` and `DE` refused; `de 123` refused (inner space); masked `DE1` → `DE*`, `NL123456789` → `NL*****6789`
  (9-character part keeps 4), `ITABCDEF85T10A562S` → `IT************562S`. Hostile 1 MiB inputs. Generator tests
  (identifier length 1–15 from `[A-Z0-9]`).
- [ ] Contract rows: `Eori` [`'DE' . str_repeat('9', 15)`, [`'DE'`, `'DE' . str_repeat('9', 16)`]];
  `CustomsOfficeCode` [`'BEBRU000'`, [`'BEBRU00'`, `'BEBRU0000'`]]. Absence: `Eori` has no `hasValidNationalFormat`,
  `exists`, `country`; `CustomsOfficeCode` has no `masked`, `unLocode`.
- [ ] Implement; gates; commit `feat: EORI number and customs office code`.

### Task 3: MRN

**Files:** `src/{Mrn,MrnProcedure}.php`, tests (incl. generator tests), contract and absence rows.

**Interfaces:**
- `enum MrnProcedure: string` (Annex B codes, Task 0's table; English case names).
- `Mrn` (type `MRN`; F; `MAX_LENGTH = 18`; not `Maskable`): shape and accessors per Decisions.

- [ ] Tests: `16DE9876AB889012R1` year 16, `DE`, `9876AB889012`, `R`, `ImportDeclarationOnly`, check `1`;
  `14DE9876AB889012X1` accepted, `procedureUnderAnnexB()` null, `procedureCharacter()` `X`; `21RO9876AB889012B1`
  *(derived from the Annex B field examples)*; every Annex B letter decodes to its case (data provider from the Task 0
  table); an MRN with `5` at position 17 *(derived)* accepted, null procedure; `M` decodes to the Annex B meaning (test
  docblock cites the Annex C difference); lower-case stored upper; 17 and 19 characters refused; letters in the year,
  digits in the country refused. Hostile 1 MiB inputs. Generator tests.
- [ ] Contract row [`'26DE9876AB889012A1'`, [`'26DE9876AB889012A'`, `'2XDE9876AB889012A1'`, 19 characters]]. Absence:
  `Mrn` has no `masked`, `hasValidCheckCharacter`, `procedure`, `century`, `fullYear`.
- [ ] Implement; gates; commit `feat: MRN`.

### Task 4: Decision reference number

**Files:** `src/{DecisionReferenceNumber,DecisionType}.php`, tests (incl. generator tests), contract and absence rows.

**Interfaces:**
- `enum DecisionType: string` (CL-3101 from Task 0; case names = codes, e.g. `AEOF`; `description(): non-empty-string`
  restating the table in English, `isAuthorisedEconomicOperator(): bool` for `AEOC` / `AEOS` / `AEOF`).
- `DecisionReferenceNumber` (type `decision reference number`; F; `MAX_LENGTH = 35`; not `Maskable`): shape, split and
  accessors per Decisions.

- [ ] Tests *(all derived; no source prints a full number)*: `DEAEOF1234567` → `AEOF`, `1234567`; `NLBTI0001` → `BTI`,
  `0001`; `FRCW1X` → `CW1`, `X`; `DEXYZ1234` accepted, type and reference null; `DEAEO1` accepted (no `AEO` code) with
  null type; 35 characters accepted, 36 `TOO_LONG`; 5 characters (`DEBTI`) refused; lower-case stored upper; every
  CL-3101 code round-trips as `XX<code>1` (data provider); the prefix-check result of Task 0 asserted. Hostile inputs.
  Generator tests (known and unknown type codes).
- [ ] Contract row [`'DEAEOF' . str_repeat('9', 29)`, [`'DEBTI'`, `'DEAEOF' . str_repeat('9', 30)`]]. Absence: no
  `masked`, `exists`, `holder`.
- [ ] Implement; gates; commit `feat: decision reference number`.

### Task 5: IOSS number and intermediary number

**Files:** `src/Vat/{IossNumber,IntermediaryNumber}.php`, tests (incl. generator tests), contract and absence rows.

**Interfaces:** both `final`, not `Maskable`; shape, `OTHER_SCHEME` and accessors per Decisions.

- [ ] Tests *(derived)*: `IM3720000014` → code `372`, `CountryCode::IE`, serial `000001`, check `4`;
  `im5280000123` stored upper, `NL`; `IM9990000011` accepted, `countryOfIdentification()` null; `IN3720000014` as an
  intermediary number accepted; each class refuses the other's prefix with `OTHER_SCHEME`; `EU3720000012` (non-Union
  scheme, 11 characters) refused `INVALID_FORMAT` by both; 11 and 13 characters, a letter in the digits, `IM 372…`
  refused. Hostile inputs. Generator tests.
- [ ] Contract rows: `IossNumber` [`'IM3720000014'`, [`'IN3720000014'`, `'IM372000001'`]]; `IntermediaryNumber`
  [`'IN3720000014'`, [`'IM3720000014'`, `'IN372000001'`]]. Absence: no `masked`, `hasValidCheckDigit`, `vatNumber`.
- [ ] Implement; gates; commit `feat: IOSS and intermediary numbers`.

### Task 6: SEED excise number and EMCS ARC

**Files:** `src/Excise/{ExciseNumber,AdministrativeReferenceCode}.php`, tests (incl. generator tests), contract and
absence rows.

**Interfaces:** `ExciseNumber` (type `excise number`; F; `MAX_LENGTH = 13`; `Maskable`); `AdministrativeReferenceCode`
(type `ARC`; F; `MAX_LENGTH = 21`; not `Maskable`). Accessors per Decisions.

- [ ] Tests: `PL2005764CL78` *(derived from code list 1 fields)* → `PL`, `2005764CL78`, masked `PL*******CL78`;
  `EL00000000001` *(derived)* accepted; 12 and 14 characters refused; lower-case stored upper. ARC: Review Focus 1
  (both editions, year 5, `ES`, national code `7R19YTE17UIC8J4P` / `7R19YTE17UIC8J45`, check `9`); a letter as the last
  character refused; 20 and 22 characters refused. Hostile inputs. Generator tests (both editions).
- [ ] Contract rows: `ExciseNumber` [`'PL2005764CL78'`, [`'PL2005764CL7'`, `'PL2005764CL789'`]];
  `AdministrativeReferenceCode` [`'05ES7R19YTE17UIC8J4P9'`, [`'05ES7R19YTE17UIC8J4PX'`, 22 characters]]. Absence:
  `AdministrativeReferenceCode` has no `movementType`, `isReleasedForConsumption`, `isUnderDutySuspension`, `masked`,
  `hasValidCheckDigit`; `ExciseNumber` has no `exists`, `operatorType`.
- [ ] Implement; gates; commit `feat: SEED excise number and EMCS ARC`.

### Task 7: Package documentation

**Files:** `vo-customs/{README.md,CHANGELOG.md,CLAUDE.md}`, `tests/Static/ReadmeExampleTypes.php`,
`.claude/docs/{README,architecture,domain-model,integrations,known-issues,conventions}.md` (tracked, as in
vo-software).

- [ ] `README.md` in vo-software's order: intro (source rule, "structure and canonical form only", link to
  `CUSTOMS.md`); Status ("0.1.0, pre-1.0: a minor may break, each break listed in the CHANGELOG"); Install; Usage (an
  import declaration with `Eori`, `Mrn`, `CustomsOfficeCode`; an IOSS parcel; an e-AD with `ExciseNumber` and the ARC;
  `masked()` in a log line); Classes (class, source, branch, canonical form, accessors, masked yes/no); Editions (ARC,
  MRN) and why there is no movement-type / unconditional procedure accessor; Check characters (not verified, why);
  Masking; What is not checked; Left out; Backward compatibility; With the bridges; License, NOTICE and the EU reuse
  basis.
- [ ] `CHANGELOG.md` `## [Unreleased]` → `### Added` per class. `CLAUDE.md` in vo-software's shape (commands, Standard
  with `v4.5.2`, Decision table authority, gotchas: raw bound before trim, Annex B vs Annex C `M`, two ARC editions,
  `an` = `[A-Z0-9]` ruling, CL-3101 prefix split, `CountryCode::fromNumeric()` throws). `.claude/docs` with what cost
  time in `known-issues.md`. README examples go through `from()` and `tests/Static/ReadmeExampleTypes.php` before they
  are committed.
- [ ] Commit `docs: vo-customs`.

### Task 8: Doctrine types

**Files:** `vo-customs-doctrine/src/{Orm,Odm}/<Class>Type.php` (8 each), `src/{Orm,Odm}/TypeRegistrar.php`,
`tests/Support/{Samples.php,Orm/Declaration.php,Odm/Declaration.php}`, `tests/Unit/{Orm,Odm}/{TypeRegistrarTest,
StringTypesTest}.php`, `tests/Unit/Contract/{EveryCustomsClassHasATypeTest,ColumnLengthsFollowTheLibraryBoundsTest}.php`,
`tests/Integration/{OrmRoundTripTest,OdmRoundTripTest}.php` (the `.gitkeep` stays).

**Interfaces:** Names, classes and lengths (`NAME` constant; `columnLength()` returns `MAX_LENGTH`): `customs_eori`
`EoriType` 17, `customs_mrn` `MrnType` 18, `customs_office_code` `CustomsOfficeCodeType` 8,
`customs_decision_reference_number` `DecisionReferenceNumberType` 35, `customs_ioss_number` `IossNumberType` 12,
`customs_intermediary_number` `IntermediaryNumberType` 12, `customs_excise_number` `ExciseNumberType` 13,
`customs_excise_arc` `AdministrativeReferenceCodeType` 21. Both registrars: `registerAll(): void` (idempotent),
`types(): array<non-empty-string, class-string<Type>>`, same keys, same order.

- [ ] Tests, as vo-software-doctrine's: `Samples::strings()` rows `[name, canonical sample, literal length, BAD_STORED,
  at-max]`; `TypeRegistrarTest::testNamesFollowThePrefixConvention` with `/^customs_[a-z0-9]+(?:_[a-z0-9]+)*$/`;
  `StringTypesTest` round trip, null, refused stored value without echoing it, foreign class and plain string refused
  on write; the full value stored for `Eori` / `ExciseNumber` (never the mask); `EveryCustomsClassHasATypeTest` (one type
  per value object per branch; `Internal\`, `Exception\`, the enums `MrnProcedure`, `DecisionType` excluded; count 8);
  `ColumnLengthsFollowTheLibraryBoundsTest`: `VARCHAR(MAX_LENGTH)` on SQLite via `tests/Support/Sqlite.php`
  (DriverManager; never name `SQLitePlatform`); `OrmRoundTripTest` with `#[CoversClass]` for **every** type class: a
  lower-case MRN stored upper, the 684/2009-layout ARC survives, the 35-character decision reference survives a flush
  and reload; `OdmRoundTripTest` the same with MongoDB (skips without `MONGODB_URI`), also `#[CoversClass]` for every
  type class. `php tools/check-autoload-isolation.php src/Orm …` and `src/Odm` pass.
- [ ] Implement; gates with the local profile; `README.md`, `CHANGELOG.md`, `CLAUDE.md` ("Adding a class of
  vo-customs"; release order: domain tag first), `.claude/docs`; commit `feat: Doctrine types for vo-customs`.

### Task 9: Review

The controller runs this task itself, one agent at a time.

- [ ] PhpStorm `get_inspections` on every PHP file of both repositories if the MCP is reachable (otherwise say so);
  fix actionable findings.
- [ ] `/acc:code-review high` on each repository; fix every finding, Suggestions included; re-run when the fixes are
  non-trivial. Check by hand: every refused sample's message against the input, every `@see` against `CUSTOMS.md`,
  every branch against the Decision table, every example against the Task 0 appendix (and every *derived* one marked),
  the raw bound before `trim` in every `parse()`, no `ctype_*`, `mb_*`, `gmp_*`, `bc*`, float in `src/`, the two enums
  equal to the Task 0 code lists, NOTICE present and not export-ignored, every `MAX_LENGTH` equal to its longest sample.
- [ ] Refresh the local tools; gates in both repositories; commit `fix: review of 0.1.0`.

### Task 10: Push, CI and tag 0.1.0

Gated on the owner: `msstc4php/vo-customs` and `msstc4php/vo-customs-doctrine` do not exist on GitHub yet. Until the
owner says they exist, stop here and ask (`spd-say "Need review"`).

- [ ] `git remote add origin git@github.com:msstc4php/vo-customs.git` (and `…-doctrine.git`); refresh the local tools;
  gates; `git push -u origin main`; all CI jobs green (templates, check, PHPUnit 8.4/8.5 highest and 8.4 lowest, BC
  check skips without a tag, Infection).
- [ ] `vo-customs` `CHANGELOG.md` `## [0.1.0] - <date UTC>`, README status line, commit `docs: changelog for 0.1.0`,
  push, green CI; **ask the owner**, then tag `v0.1.0` and push the tag; Packagist by the owner or the API-token route
  of the memory note (allowed for new msstc4php packages).
- [ ] `vo-customs-doctrine`: CI resolves `msstc4php/vo-customs ^0.1` only after the domain tag is on Packagist: push,
  re-run the failed jobs once it is; changelog `0.1.0`, push, green CI; **ask the owner**, then tag `v0.1.0`. GitHub
  release pages if `gh` is authenticated.

### Task 11 (follow-up, after release): bundle minors and the family table

Not part of 0.1.0. Starts once both packages are on Packagist; next free minors today: `1.7.0` on `main` (1.x is at
`v1.6.0`) and `2.6.0` on `2.x` (at `v2.5.0`), unless another package registers first.

- [ ] `vo-base-bundle` branch `main` (1.x), as `168502d` did for vo-software: `CustomsOrmRegistrar` /
  `CustomsOdmRegistrar` appended to `DOMAIN_ORM_REGISTRARS` / `DOMAIN_ODM_REGISTRARS`, `domain_types` info text,
  `suggest`, `composer-ci.json`, the lowest-dependencies CI cell, README, `CHANGELOG.md` ("`msstc4php/vo-customs-doctrine`
  joins … (type names `customs_*`)"), the ORM and ODM kernel tests asserting one `customs_*` type each; gates; commit;
  push; green CI; **ask the owner**, tag `v1.7.0`. The same on `2.x` (cherry-pick of `1679515`'s counterpart), tag
  `v2.6.0`.
- [ ] `vo-base/README.md` family table rows for `msstc4php/vo-customs` and `msstc4php/vo-customs-doctrine` 0.1.0 and the
  bundle versions as tagged. Stage `README.md` only; commit `docs: family table with vo-customs 0.1.0`; push.

---

## Source notes outline: `docs/sources/CUSTOMS.md`

Read window of this plan: 2026-12-09, 15:12Z to 15:55Z UTC (text only; XHTML converted locally with a Python `-I`
script, the BMF PDF with `pdftotext`; nothing executed). Task 0 re-reads and adds its own window. Hosts:
`publications.europa.eu` (cellar and SPARQL endpoint `https://publications.europa.eu/webapi/rdf/sparql`, query
`cdm:resource_legal_id_celex` with `STRSTARTS(…, "02015R2447")` lists the consolidated versions),
`taxation-customs.ec.europa.eu`, `vat-one-stop-shop.ec.europa.eu`, `www.bmf.gv.at`, `www.gov.uk`, and for Task 0's
search `circabc.europa.eu`, `ec.europa.eu`.

1. **UCC implementing rules:** Commission Implementing Regulation (EU) 2015/2447, consolidated version
   `https://publications.europa.eu/resource/celex/02015R2447-20260701` (xhtml, 35.6 MB, read 15:13Z; consolidated versions
   listed by SPARQL: latest 2026-07-01) and the original `…/celex/32015R2447` (read 15:12Z):
   - Annex 12-01 Title I D.E. 1 "EORI number an..17", D.E. 9 consent to disclosure of points 1–3, D.E. 12 type of
     person (1 natural person); Title II "EORI number is structured as follows": a2 + an..15.
   - Annex B D.E. 12 01 001 000: MRN field table (YY n2, country a2, unique an12, procedure a1, check an1; field 3 up to
     6 characters may carry the office reference; field 5 "a check digit for the whole MRN") and the 17-code procedure
     table; D.E. 13 16 034 000: IOSS `IMxxxyyyyyyz` (xxx ISO numeric MS code, yyyyyy six digits, z check digit) and
     the SEED number (a2 + an11, citing 612/2013 Annex II code list 1).
   - Annex C (Article 2(4a) of 2015/2446): same MRN layout, older code list (`M` = proof of Union status / customs goods
     manifest), example `16DE9876AB889012R1`. Original 2015 Annex B example `14DE9876AB889012X1`.
   - Annex A Title III: DEF-3106 decision reference number (a2 + an..4 + an..29, total ≤ 35), DEF-3107 customs office
     code (a2 + an6; UN/LOCODE + subdivision "suggested"; example `BEBRU000`), CL-3101 decision type codes.
   - Annex intros: `an` = "alphanumeric", no character set (owner ruling 1).
   Licence: EU reuse (Decision 2011/833/EU); consolidated texts are documentation only (Task 0 traces the amending acts).
2. **Excise:** Commission Delegated Regulation (EU) 2022/1636, `https://publications.europa.eu/resource/celex/02022R1636-20260212`
   (read 15:13Z; original `…/32022R1636` read 15:12Z): Annex I Trader Excise Number `an13`, ARC `an21`; Annex II code
   list 2 ARC (year n2, MS a2, an15 "digits and capital letters", type of movement an1 `P` / other, check digit n1;
   field examples `05`, `ES`, `7R19YTE17UIC8J4`, `P`, `9`), code list 3 country codes (2020/1470, `EL` for Greece), code
   list 4 COR (`IT0830AB`). Commission Regulation (EC) No 684/2009, `…/celex/32009R0684` (read 15:54Z): Annex II code
   list 2, earlier ARC (an16 `7R19YTE17UIC8J45`, check n1). Commission Regulation (EU) No 612/2013,
   `…/celex/32013R0612` (read 15:42Z): Annex II code list 1 Trader Excise Number / Tax Warehouse Reference (MS a2 +
   an11, example `PL`, `2005764CL78`), code list 2 temporary authorisation reference (same structure). Licence: EU reuse.
3. **Reuse basis:** Commission Decision 2011/833/EU, `https://publications.europa.eu/resource/celex/32011D0833`
   (read 15:52Z): Article 4 (reuse for commercial or non-commercial purposes, without charge, without application),
   Article 6(2)(a)-(b) (acknowledge the source; do not distort the meaning).
4. **Commission pages:** EORI page
   `https://taxation-customs.ec.europa.eu/customs/customs-procedure-imports-and-exports/customs-operations/economic-operators-registration-and-identification-number-eori_en`
   (read 15:43Z): "Format of EORI": country code of the issuing EU country (2 letters) followed by an identifier unique
   in that country (up to 15 alphanumeric characters); assignment rules for non-EU operators. One-stop-shop
   "register" page `https://vat-one-stop-shop.ec.europa.eu/one-stop-shop/register-oss_en` (read 15:43Z): `IMxxxyyyyyyz`
   for IOSS numbers, `INxxxyyyyyyz` for an intermediary ("not a VAT number"), one IOSS number per represented taxable
   person, `EUxxxyyyyyz` for the non-Union scheme (left out). The research's IOSS URL
   (`…/declare-and-pay-oss/import-one-stop-shop-ioss_en`) returned 404. Site legal notices **not read**: facts only.
5. **Check characters (not found):** Austrian BMF e-zoll "Prüfungen V3.47",
   `https://www.bmf.gv.at/dam/jcr:7c554ed4-08b1-4015-b908-c4918bc034a7/Pr%C3%BCfungen_V3.47.pdf` (read 15:44Z): MRN
   positions used (office number in positions 5–10 for Austria), no check algorithm. Web searches (between 15:14Z and 15:44Z)
   found the ISO 6346-style MRN computation only on third-party sites (not used). HMRC NCTS newsletter index
   `https://www.gov.uk/government/publications/community-common-transit-and-tir-newsletters/…` (read 15:15Z): nothing on
   the check. Status: **not confirmed**; Task 0's bounded search continues.
6. **Not read (left out or format-only consequences):** Regulation (EEC) No 2454/93 (pre-UCC MRN layout), national EORI
   format pages, HMRC EORI / CDS format rules (`https://www.gov.uk/eori`, read 15:43Z, states no format), WCO UCR
   recommendation, DG TAXUD functional specifications (DDNTA, FESS), ICS2 reference formats.
7. **Already covered elsewhere:** EU VAT numbers (vo-organisations `EU\VatNumber`, which refuses the `IM` / `IN`
   prefixes), HS codes (vo-identifiers `Trade\HsCode`).

Each section ends with "Used for" (class and rule) and "Not used for" (what the source says that 0.1 leaves out).
