# E-invoicing plan: `vo-einvoicing` and `vo-einvoicing-doctrine` 0.1.0

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Two new local repositories next to the siblings, `msstc4php/vo-einvoicing` 0.1.0 (Peppol participant
identifiers, EN 16931 electronic addresses and codes, the German Leitweg-ID and GEBA, the Italian codice destinatario,
the Polish KSeF number, the French addressing identifier and routing code) and `msstc4php/vo-einvoicing-doctrine` 0.1.0
(ORM and ODM types), pushed and tagged once the owner has created the GitHub repositories, then registered by a
vo-base-bundle minor.

**Architecture:** Every value object is a string value object (`AbstractStringValueObject`) whose canonical string is
the full identifier, so `ValueObjectMapper` and every bridge handle it with no codec. The two checks (ISO/IEC 7064
MOD 97-10 for the Leitweg-ID, CRC-8 for the KSeF number) and the bundled VATEX code values live in small `Internal\`
classes. Whether a class enforces (E), reports (R) or only formats (F) is fixed by the spec and recorded once, in Task
0; later tasks implement the branch Task 0 recorded.

**Tech Stack:** PHP 8.4, `msstc4php/vo-base ^1.4`, `msstc4php/vo-base-doctrine ^1.3`, PHPUnit, PHPStan max, Infection.

**Spec:** `vo-base/docs/brainstorms/2026-12-04-einvoicing-requirements.md` (binding, including its controller rulings
of 2026-12-04 UTC); research with sources and quotes: `step-einvoicing-research.md` (session scratchpad,
`/tmp/claude-1000/-home-user-PhpstormProjects-projects-value-objects/62b0f48f-a8c3-478f-be87-c11310606067/scratchpad/`;
Task 0 moves what it needs into `docs/sources/EINVOICING.md`). Where this plan says nothing, the as-built conventions of
`../vo-organisations` and `../vo-organisations-doctrine` apply.

## Global Constraints

The family's rules, verbatim from the spec:

- Checksums and structural rules only from official sources (standards body, regulator, tax authority, OpenPeppol,
  KoSIT, Agenzia delle Entrate, the Polish Ministry of Finance, DGFiP, the European Commission). Otherwise format only.
- Never refuse a still-valid value; a check found later becomes report-only in a minor.
- `__toString()` / `jsonSerialize()` give the full canonical value; `formatted()` where a printed form is published.
- Exception messages carry no part of the input, not even its length. Factories never pick silently.
- Licensed or third-party tables are not embedded; no online lookups (Peppol SML/SMP, IPA, KSeF API).
- These are addresses and document ids, not personal data; no `masked()` *(designer's call)*.
- Controller rulings: `DE\LeitwegId` is R, not E; no bundled list and no `isListed…()` for UNTDID 1001 / 4461 and
  UNCL 5305 (format plus a few constants); the Peppol participant-scheme list and the ICD list are not bundled.

Packages and tooling:

- `msstc4php/vo-einvoicing`: namespace `MSSTC4PHP\ValueObject\EInvoicing\`; `require`: `php >=8.4`,
  `msstc4php/vo-base ^1.4`. No dependency on vo-organisations (a Peppol participant value is opaque here).
- `msstc4php/vo-einvoicing-doctrine`: namespace `MSSTC4PHP\ValueObject\EInvoicing\Doctrine\`; `require`: `php >=8.4`,
  `msstc4php/vo-einvoicing ^0.1`, `msstc4php/vo-base-doctrine ^1.3`.
- Repositories: `/home/user/PhpstormProjects/projects/value-objects/msstc4php/vo-einvoicing` and
  `…/vo-einvoicing-doctrine`, `git init -b main`, no remote until Task 11.
- Tool configs byte-identical to the `php84` templates of `/home/user/PhpstormProjects/msstc4symfony/bundle-standard`
  tag `v4.2.0` (`.php-cs-fixer.dist.php`, `rector.php`, `phpstan-ci.neon`, `phpunit.xml.dist`, `infection.json5`,
  `Makefile`, `.gitignore`; `phpstan.dist.neon` differs only by `level: max`), never edited.
- `composer.json` and `composer-ci.json` install from Packagist (no `repositories`), as vo-organisations does today.
  `composer-local.json` (gitignored) adds path repositories with `"symlink": true`: `../vo-base` (`dev-main as
  1.4.0`); for the bridge also `../vo-base-doctrine` (`dev-main as 1.3.0`) and `../vo-einvoicing` (`dev-main as
  0.1.0`).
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
- Every class cites its source with `@see` (cs-fixer rewrites `@link`) and the `EINVOICING.md` section. Tests use the
  source's own examples. Code comments in English, minimal. Strict PHPStan types. Dates in UTC.

## Decisions this plan makes

- **Exception:** one family, `Exception\InvalidEInvoicingIdentifierException` (`final`, extends vo-base
  `InvalidValueObjectException`). Messages are `<type> <reason>.`; reasons in `Internal\Reason`: `INVALID_FORMAT`
  `has an invalid format`, `WRONG_CHECKSUM` `has a wrong checksum`. The type names are fixed per class below.
- **Input:** two helpers, nothing else is cleaned. Classes whose value is case-insensitive by their source and whose
  printed form may contain spaces use `Input::compact()` (drop ASCII spaces and the listed separators, ASCII-uppercase):
  `LeitwegId`, `Geba`, `CodiceDestinatario`, `KsefNumber`, `SchemeCode`, the four code classes. Classes whose value
  keeps its case use `Input::trim()` (ASCII spaces at both ends only; an inner space is refused by the shape check):
  `ParticipantIdentifier`, `ElectronicAddress`, `AddressingIdentifier`, `RoutingCode`. Never zero-padding.
- **E / R / F:** E refuses a wrong check and has `fromParts()` computing it (`KsefNumber`, 35-character form); R
  accepts it and reports (`LeitwegId::hasValidCheckDigits(): bool`, the v2.0 rule applies to every shape; plus
  `fromParts()` because the spec asks for it); F has neither. A report that has no published rule for a shape returns
  `null` (`KsefNumber::hasValidChecksum(): ?bool` for the 36-character KSeF 1.0 form).
- **Case-insensitive equality:** only `ParticipantIdentifier` overrides `equals()` (Peppol POLICY 2); it stores the
  value with its case as given, so a unique index on the column is case-sensitive (README and known-issues say so).
- **Every non-empty substring** is taken with `Internal\Slice::of()`; no `str_pad`, casts or `?: throw` tricks.
- **Doctrine:** type names `einv_<cc>_<snake_name>` for country classes, `einv_<snake_name>` for Peppol and
  EN 16931; type classes flat, prefixed with their namespace segment (`Orm\PeppolParticipantIdentifierType`,
  `Orm\DeLeitwegIdType`, `Orm\En16931VatCategoryCodeType`); `columnLength()` returns the class's `MAX_LENGTH`, the test
  samples carry the length as a literal.
- **Out of this plan:** `smlHashLabel()` (Peppol POLICY 7, a 0.2 candidate), the KSeF collective identifier, NL OIN,
  ES DIR3, AT ERB, BE-specific rules, the showcase use (after the bundle minors).

## Review Focus

1. Peppol case and prefix: `iso6523-actorid-upis::0088:ABc` is stored `0088:ABc` and `equals(ParticipantIdentifier::
   from('0088:abc'))` is true; `0010:abc` is not equal to `0088:abc`; `ISO6523-ACTORID-UPIS::0088:abc` (the meta
   scheme is case-sensitive) and `0088:a b` are refused; a removed or unknown scheme (`9999:x`, `0000:x`) is accepted.
2. A Leitweg-ID issued under v1.x with a check the v2.0 rule rejects is accepted (`04011000-1234512345-07`,
   `hasValidCheckDigits()` false); lowercase fine addressing `992-abc123-79` is stored `992-ABC123-79`; `04011000--06`
   (empty fine part) is refused.
3. KSeF: `5265877635-20250826-0100001af629-af` is stored upper-case and valid; `…-AE` is refused `KSeF number has a
   wrong checksum.`; the 36-character KSeF 1.0 form is accepted with `hasValidChecksum()` null; `20250230` (not a
   calendar date) is refused.
4. French addressing ambiguity: a 14-digit second part is a SIRET (`732829320_73282932000074`, mesh `SIRET`); a routing
   code keeps its underscores (`…_00074_SERVICE_A` → routing `SERVICE_A`); a `.` after a SIRET is refused (G1.93 /
   G1.95); a suffix keeps its case (`732829320_Achats.Nord`).
5. Codes never refuse a delisted or unknown value: `VatCategoryCode::from('B')`, `InvoiceTypeCode::from('999')`,
   `VatExemptionReasonCode::from('VATEX-XX-NONE')` (`isListed()` false), `CodiceDestinatario::from('0000000')` and
   `'XXXXXXX'` are accepted.

---

### Task 0: Official sources and the decision table

**Files:** `vo-einvoicing/` (`git init -b main`, nothing else yet), `vo-einvoicing/docs/sources/EINVOICING.md`.

**Interfaces:** Produces the **Decision table** at the top of `EINVOICING.md`: one row per class (class, E/R/F, section
link, read time UTC), as `ORGANISATIONS.md` has it. Later tasks read their branch from it; none re-opens a decision.

- [ ] Write the header as `ORGANISATIONS.md` does (rule, branch words E/R/F, status words reached / archive /
  not confirmed / unreachable, the read window: 2026-12-04 06:30Z–07:05Z UTC, text only, nothing executed) and the three
  controller rulings of the spec, verbatim.
- [ ] Decision table, fixed by the spec: R `DE\LeitwegId`; E `PL\KsefNumber` (35 characters; 36 accepted, check
  null); F every other class: `Peppol\ParticipantIdentifier`, `Peppol\SchemeCode`, `En16931\ElectronicAddress`,
  `DE\Geba`, `IT\CodiceDestinatario`, `FR\AddressingIdentifier`, `FR\RoutingCode`, `En16931\InvoiceTypeCode`,
  `En16931\PaymentMeansCode`, `En16931\VatCategoryCode`, `En16931\VatExemptionReasonCode` (with report-only
  `isListed()` against VATEX v9.0).
- [ ] One section per row of the research's Decision table, moving its quotes (original language plus an English
  line), URL, issuer, version and date, licence / terms and status: Peppol participant identifier (POLICY 1, 2, 3, 4a,
  5, 6, 7) and code list v9.8; ISO/IEC 6523 ICD (archive); DE Leitweg-ID v2.0.2 (the worked example
  `04011000-1234512345-06`, "04011000123451234500 mod 97 = Rest = 92", "98 – 92 = 06", change log 3.4); DE GEBA v1.0.1;
  IT Allegato A v1.9.1 and FPA12 XSD v1.2.4 / tabular v1.5; PL ksef-docs `numer-ksef.md`, OpenAPI `KsefNumber`
  (pattern, 35/36) and the MF leaflet, example `5265877635-20250826-0100001AF629-AF`; FR Spécifications externes v3.2
  (Annexe 3 forms, Annexe 7 G1.73, G1.83, G1.91, G1.93, G1.95, G1.115, 0224 ≤ 100, 0225 ≤ 130); EN 16931 registry
  (v18 code lists 2026-11-15, VATEX v9.0, EAS v17.0) with the Commission legal notice (CC BY 4.0, third-party excluded)
  and the UNECE notice. Licence column kept from the research.
- [ ] Re-read Annexe 7 for one open point and record it: whether a rule states that the SIRET in `SIREN_SIRET…` must
  begin with the SIREN. Quoted → `FR\AddressingIdentifier` refuses a mismatch (`INVALID_FORMAT`); not found → accepted,
  and the section says so.
- [ ] Fetch the VATEX v9.0 genericode from the EC registry (read as data), record its URL, publication date, the row
  count and the longest code; Task 7 transcribes the code values (only the `code` column) from this file.
- [ ] "Format only" and "Left out" lists with reasons (spec "Left out" plus the research's not-confirmed rows).
- [ ] Commit `docs: e-invoicing identifier sources and decisions`.

### Task 1: Scaffold both repositories

**Files:**
- `vo-einvoicing/`: tool configs (Global Constraints), `composer.json`, `composer-ci.json`, `composer-local.json`,
  `deptrac.yaml`, `.editorconfig`, `.gitattributes`, `LICENSE`, `phpstan-baseline.neon`, `SECURITY.md`,
  `.github/workflows/checks.yml`, `CLAUDE.md` (stub), `src/Exception/InvalidEInvoicingIdentifierException.php`,
  `src/Internal/{Reason,Input,Rules,Slice}.php`, `tests/Unit/EInvoicingContractTest.php`, `tests/Unit/ApiAbsenceTest.php`,
  `tests/Unit/Internal/{InputTest,RulesTest,SliceTest}.php`, `tests/Integration/.gitkeep` (committed:
  `phpunit.xml.dist` names the directory);
- `vo-einvoicing-doctrine/` (`git init -b main`): the same set from `vo-organisations-doctrine` (with
  `tools/check-autoload-isolation.php`, its `deptrac.yaml`, its workflow with the MongoDB service), empty registrars
  `src/{Orm,Odm}/TypeRegistrar.php`, `tests/Integration/.gitkeep` until Task 9 adds the round trips.

**Interfaces:** Produces:
- `Input::compact(string $value, string $separators): string` and `Input::trim(string $value): string` (Decisions);
- `Rules::fail(non-empty-string $type, non-empty-string $reason): InvalidEInvoicingIdentifierException`;
- `Slice::of(string $value, int $offset, ?int $length = null): non-empty-string` (`\LogicException` on empty);
- `EInvoicingContractTest::rows()` (private static): `array<class-string<AbstractStringValueObject>,
  array{non-empty-string, list<non-empty-string>}>` = class ⇒ [longest accepted sample, refused samples, one per
  reason]; every later task adds its rows. `ApiAbsenceTest::absent()`: rows `[class, method]`; later tasks add theirs.

- [ ] Copy the tool configs from the templates (not from a sibling); run the `templates` job's compare script locally:
  no output, exit 0. `composer*.json` as vo-organisations' with this name, description ("Value objects for e-invoicing
  identifiers: Peppol participant identifiers, EN 16931 electronic addresses and codes, German Leitweg-ID and GEBA,
  Italian codice destinatario, Polish KSeF number, French addressing identifier and routing code."), keywords
  (`value-object`, `e-invoicing`, `peppol`, `en16931`, `xrechnung`, `leitweg-id`, `ksef`, `fatturapa`, `sdi`,
  `chorus-pro`, `vatex`, `ddd`). `.gitattributes` from vo-organisations (`NOTICE`, added in Task 7, is not export-ignored: it ships).
  `SECURITY.md`: "No version is released yet; `main` is supported until 1.0." `checks.yml`: vo-organisations',
  bundle-standard `ref: v4.2.0`, cron `'45 4 * * 1'` (bridge `'52 4 * * 1'`, vo-organisations-doctrine's workflow).
- [ ] Tests: `InputTest::testCompactDropsSpacesAndTheGivenSeparators`: `Input::compact(' 992-abc 123-79 ', '')` is
  `'992-ABC123-79'`; `testCompactKeepsOtherCharactersForTheShapeCheck`: `Input::compact('A_1', '')` is `'A_1'`;
  `testCompactDoesNotUppercaseNonAscii`: `Input::compact('ñ', '')` is `'ñ'`; `testTrimKeepsCaseAndInnerSpaces`:
  `Input::trim('  0088:a B ')` is `'0088:a B'`. `RulesTest`: message `'X has an invalid format.'`. `SliceTest`:
  `Slice::of('ab', 1)` is `'b'`, `Slice::of('ab', 2)` throws `\LogicException`. `EInvoicingContractTest`
  (vo-organisations' `OrganisationContractTest` with the class and exception renamed): the exception is final and
  extends the vo-base base now; the row tests skip on an empty `rows()`. `ApiAbsenceTest` with an empty provider row
  that skips likewise.
- [ ] Gates in both repositories (the bridge's contract tests come in Task 9); commit `chore: scaffold` in each.

### Task 2: Peppol participant identifier, scheme code and EN 16931 electronic address

**Files:** `src/Peppol/{ParticipantIdentifier,SchemeCode}.php`, `src/En16931/ElectronicAddress.php`, tests, contract
and absence rows.

**Interfaces:**
- `SchemeCode` (type `Peppol scheme code`): `MAX_LENGTH = 4`; `compact($v, '')`; `[0-9]{4}`;
  `isPeppolExtension(): bool` (starts with `99`, POLICY 6).
- `ParticipantIdentifier` (type `Peppol participant identifier`): `MAX_LENGTH = 135`; `trim()`; an exact leading
  `iso6523-actorid-upis::` is dropped; then `\A[0-9]{4}:[A-Za-z0-9._~-]{1,130}\z`; stored `<scheme>:<value>` with the
  value's case kept. `of(SchemeCode|string $scheme, string $value): self`; `scheme(): SchemeCode`; `value():
  non-empty-string`; `toUri(): non-empty-string` (`iso6523-actorid-upis::` + the stored value); `equals()` overridden:
  same class and `strtolower` of both stored values identical.
- `ElectronicAddress` (type `electronic address`; BT-34 / BT-49): `MAX_LENGTH = 259`; `trim()`; stored
  `<scheme>:<identifier>`, split on the first `:`; scheme `[0-9]{4}` or `[A-Z]{2}` (EAS); identifier 1–254 characters
  of valid UTF-8 with no control character and no white space (`/\A[^\p{C}\s]{1,254}\z/u`; the 254 is a storage bound
  recorded in `EINVOICING.md`, EN 16931 sets none); `of(string $scheme, string $identifier): self`; `scheme():
  non-empty-string`; `identifier(): non-empty-string`; `isIcdScheme(): bool` (four digits).

- [ ] Tests: Review Focus 1; `ParticipantIdentifier::from('0088:1234567890128')` (POLICY 3 example) `scheme()` equals
  `SchemeCode::from('0088')`, `value()` `1234567890128`, `toUri()` `iso6523-actorid-upis::0088:1234567890128`;
  `ParticipantIdentifier::of('0204', '991-1234512345-39')` equals `from('0204:991-1234512345-39')`; a 130-character
  value accepted, 131 refused; `0088:` refused; `088:abc` refused; `0088:a/b` refused (not in the POLICY 1 set);
  `SchemeCode::from('9915')->isPeppolExtension()` true, `'0088'` false, `'99'` refused;
  `ElectronicAddress::from('EM:invoices@example.com')` `scheme()` `EM`, `isIcdScheme()` false;
  `ElectronicAddress::from('0204:04011000-1234512345-06')` `isIcdScheme()` true; `'em:x'`, `'0088:'`, `'0088:a b'`
  and `'08:x'` refused; `ElectronicAddress::from('9930:DE:123')` keeps the second colon in `identifier()` `DE:123`.
- [ ] Contract rows: `SchemeCode` [`'9915'`, [`'991'`]]; `ParticipantIdentifier` [`'0088:' . str_repeat('A', 130)`,
  [`'0088:a b'`]]; `ElectronicAddress` [`'0088:' . str_repeat('A', 254)`, [`'08:abc'`]]. Absence rows: each of the
  three has no `fromParts`, `hasValidCheckDigits`, `masked`.
- [ ] Implement; gates; commit `feat: Peppol participant identifier and EN 16931 electronic address`.

### Task 3: Germany: Leitweg-ID and GEBA

**Files:** `src/Internal/LeitwegCheckDigits.php`, `src/DE/{LeitwegId,Geba}.php`, tests, contract and absence rows.

**Interfaces:**
- `LeitwegCheckDigits::compute(string $body): string` (body = coarse + fine without hyphens, `[0-9A-Z]+`; letters
  A = 10 … Z = 35, append `00`, digit-by-digit remainder mod 97, result `98 − r` as two digits; `\LogicException` on a
  malformed body); `isValid(string $bodyWithCheck): bool` (remainder of the expanded number mod 97 is 1; false on a
  malformed value). No bcmath.
- `LeitwegId` (type `Leitweg-ID`; R): `MAX_LENGTH = 46`; `compact($v, '')`; shape
  `\A([0-9]{2,12})(?:-([A-Z0-9]{1,30}))?-([0-9]{2})\z`; `coarseAddress(): non-empty-string`; `fineAddress():
  ?non-empty-string`; `checkDigits(): non-empty-string`; `stateCode(): non-empty-string` (first two digits, decoded,
  never refused: `01`–`16`, `99` Bund per the spec, any other kept); `hasValidCheckDigits(): bool`;
  `fromParts(string $coarseAddress, ?string $fineAddress = null): self` (inputs uppercased; a malformed part throws
  `Leitweg-ID has an invalid format.`).
- `Geba` (type `GEBA`; F): `MAX_LENGTH = 26`; `compact($v, '')`; `\ADE[0-9]{9}(?:-[0-9]{5})?(?:\.[A-Z0-9]{1,8})?\z`;
  `wIdNr(): non-empty-string` (`DE` + 9 digits); `distinguishingMark(): ?non-empty-string` (5 digits);
  `subAddress(): ?non-empty-string`.

- [ ] Tests (KoSIT's example first): `LeitwegCheckDigits::compute('040110001234512345')` `'06'`;
  `compute('991')` `'35'`; `compute('04011000')` `'45'`; `compute('992ABC123')` `'79'`; `isValid('04011000123451234506')`
  true, `…07` false, `''` false; `compute('04a')` throws. `LeitwegId::from('04011000-1234512345-06')`: coarse
  `04011000`, fine `1234512345`, check `06`, `stateCode()` `04`, `hasValidCheckDigits()` true;
  `LeitwegId::fromParts('04011000', '1234512345')` equals it; `fromParts('991')` is `991-35`, `fineAddress()` null;
  `fromParts('992', 'abc123')` is `992-ABC123-79`; Review Focus 2; a 46-character value (12 + 30) accepted, `1-06`
  (coarse of one digit) and a 13-digit coarse part refused; `fromParts('1')` throws.
  `Geba::from('de123456789-12345.abcd1234')` stored `DE123456789-12345.ABCD1234`, `wIdNr()` `DE123456789`,
  `distinguishingMark()` `12345`, `subAddress()` `ABCD1234`; `Geba::from('DE123456789')` both optional parts null;
  `DE12345678`, `DE123456789-1234`, `DE123456789.ABCDEFGHI` and `AT123456789` refused.
- [ ] Contract rows: `LeitwegId` [`'123456789012-' . str_repeat('A', 30) . '-00'`, [`'1-06'`]] (accepted: R);
  `Geba` [`'DE123456789-12345.ABCDEFGH'`, [`'DE12345678'`]]. Absence: `Geba` has no `fromParts`, no
  `hasValidCheckDigits`; neither has `masked`.
- [ ] Implement; gates; commit `feat: German Leitweg-ID and GEBA`.

### Task 4: Italy: codice destinatario

**Files:** `src/IT/CodiceDestinatario.php`, tests, contract and absence rows.

**Interfaces:** `CodiceDestinatario` (type `codice destinatario`; F): `MAX_LENGTH = 7`; `compact($v, '')`;
`\A[A-Z0-9]{6,7}\z`; constants `NO_CHANNEL = '0000000'` (SdI delivers by PEC or to the reserved area, Allegato A) and
`CROSS_BORDER = 'XXXXXXX'` (recipient not established in Italy); `isPublicAdministrationOffice(): bool` (6 characters,
IPA office code, FPA12); `isNoChannel(): bool`; `isCrossBorder(): bool`.

- [ ] Tests: `CodiceDestinatario::from('ufy9mh')` stored `UFY9MH`, `isPublicAdministrationOffice()` true;
  `from('ABC1234')` false; `from(CodiceDestinatario::NO_CHANNEL)->isNoChannel()` true and `isCrossBorder()` false;
  `from('xxxxxxx')->isCrossBorder()` true; `'ABC12'`, `'ABC12345'` and `'ABC-123'` refused. The `IdPaese ≠ IT` rule
  for `XXXXXXX` is cross-field and not checked (test: accepted alone).
- [ ] Contract row [`'ABC1234'`, [`'ABC12'`]]; absence: no `fromParts`, `hasValidCheckDigits`, `masked`.
- [ ] Implement; gates; commit `feat: Italian codice destinatario`.

### Task 5: Poland: KSeF number

**Files:** `src/Internal/KsefChecksum.php`, `src/PL/KsefNumber.php`, tests, contract and absence rows.

**Interfaces:**
- `KsefChecksum::compute(string $data): string`: CRC-8, polynomial `0x07`, initial `0x00`, MSB first, no reflection,
  no final XOR, over the 32 bytes given, two upper-case hex digits (`\LogicException` unless 32 bytes);
  `isValid(string $value35): bool` (false on any other length).
- `KsefNumber` (type `KSeF number`; E for 35, F for 36): `MAX_LENGTH = 36`; `compact($v, '')`; shape from the MF
  OpenAPI `KsefNumber` pattern: `\A([1-9](?:[0-9][1-9]|[1-9][0-9])[0-9]{7})-((?:20[2-9][0-9]|2[1-9][0-9]{2}|[3-9][0-9]{3})
  (?:0[1-9]|1[0-2])(?:0[1-9]|[12][0-9]|3[01]))-([0-9A-F]{6})(-?)([0-9A-F]{6})-([0-9A-F]{2})\z` (written without the
  line break), plus `checkdate()` on the date; 35 characters (no inner hyphen) → the CRC is enforced (`WRONG_CHECKSUM`);
  36 → accepted as KSeF 1.0. `nip(): non-empty-string` (10 digits; validating it is vo-organisations' `PL\Nip`);
  `acceptanceDate(): \DateTimeImmutable` (the printed calendar date at 00:00:00 UTC; docblock: a Polish calendar date,
  time and zone carry no meaning); `technicalPart(): non-empty-string` (12 characters, inner hyphen dropped);
  `checksum(): non-empty-string`; `isLegacyFormat(): bool` (36); `hasValidChecksum(): ?bool` (true for 35, null for
  36); `fromParts(string $nip, string $date, string $technicalPart): self` (`$date` `YYYYMMDD`; builds the 35-character
  form, computes the checksum).

- [ ] Tests (MF example first): `KsefChecksum::compute('5265877635-20250826-0100001AF629')` `'AF'`;
  `compute('1111111111-20260201-000000000000')` `'E2'`; `compute('5265877635-20250826-0100001AF62A')` `'C0'`;
  `compute('short')` throws; `isValid('')` false. `KsefNumber::from('5265877635-20250826-0100001AF629-AF')`: `nip()`
  `5265877635`, `acceptanceDate()` `2025-08-26T00:00:00+00:00`, `technicalPart()` `0100001AF629`, `checksum()` `AF`,
  `isLegacyFormat()` false, `hasValidChecksum()` true; `KsefNumber::fromParts('5265877635', '20250826',
  '0100001af629')` equals it; Review Focus 3 (legacy sample `5265877635-20250826-010000-1AF629-AF`,
  `technicalPart()` `0100001AF629`); `0265877635-…` (NIP starting 0), `5005877635-…` (tax-office digits 00),
  `…-20190826-…` (year before 2020), `…-20251301-…` refused `invalid format`; `fromParts('5265877635', '20250230',
  '0100001AF629')` throws.
- [ ] Contract row [`'5265877635-20250826-010000-1AF629-AF'`, [`'5265877635-20250826-0100001AF629-AE'`,
  `'5265877635-20250826-0100001AF629'`]]; absence: no `masked`, no `hasValidCheckDigits`.
- [ ] Implement; gates; commit `feat: Polish KSeF number`.

### Task 6: France: addressing identifier and routing code

**Files:** `src/FR/{AddressingIdentifier,AddressingMesh,RoutingCode}.php`, tests, contract and absence rows.

**Interfaces:**
- `RoutingCode` (type `French routing code`; ICD 0224; F): `MAX_LENGTH = 100`; `trim()`; `\A[0-9A-Za-z_-]{1,100}\z`;
  case kept.
- `AddressingMesh`: `enum AddressingMesh: string { case Siren = 'SIREN'; case Siret = 'SIRET'; case RoutingCode =
  'ROUTING_CODE'; case Suffix = 'SUFFIX'; }` (the DGFiP "mailles").
- `AddressingIdentifier` (type `French addressing identifier`; ICD 0225; F): `MAX_LENGTH = 130`; `trim()`; parsed in
  this order, the first match wins: `\A[0-9]{9}\z` → Siren; `\A[0-9]{9}_[0-9]{14}\z` → Siret;
  `\A[0-9]{9}_[0-9]{14}_[0-9A-Za-z_-]{1,100}\z` → RoutingCode; `\A[0-9]{9}_[0-9A-Za-z._-]+\z` → Suffix (a 14-digit
  second part is always a SIRET, G1.93); total ≤ 130. SIRET-begins-with-SIREN per Task 0. `mesh(): AddressingMesh`;
  `siren(): non-empty-string`; `siret(): ?non-empty-string`; `routingCode(): ?RoutingCode`; `suffix():
  ?non-empty-string`. SIREN / SIRET digits are format only (vo-organisations `FR\Siren` / `FR\Siret` for more).

- [ ] Tests: Review Focus 4; `AddressingIdentifier::from('732829320')` mesh `Siren`, `siret()` null;
  `from('732829320_73282932000074')` mesh `Siret`, `siret()` `73282932000074`;
  `from('732829320_73282932000074_SERVICE_A')` mesh `RoutingCode`, `routingCode()` equals
  `RoutingCode::from('SERVICE_A')`; `from('732829320_Achats.Nord')` mesh `Suffix`, `suffix()` `Achats.Nord`;
  `from('732829320_73282932000074_a.b')` refused; `'73282932'`, `'732829320_'`, `'732829320 _x'` refused; a
  130-character suffix form accepted, 131 refused; SIRET of another SIREN (`732829320_55208131766522`) accepted or
  refused per Task 0. `RoutingCode::from('Service-01_A')` keeps its case; 100 characters accepted, 101 and
  `'A.B'` refused.
- [ ] Contract rows: `RoutingCode` [`str_repeat('A', 100)`, [`'A.B'`]]; `AddressingIdentifier`
  [`'732829320_' . str_repeat('a', 120)`, [`'73282932'`]]. Absence: both have no `fromParts`, `hasValidCheckDigits`,
  `masked`.
- [ ] Implement; gates; commit `feat: French addressing identifier and routing code`.

### Task 7: EN 16931 codes and the bundled VATEX values

**Files:** `src/En16931/{InvoiceTypeCode,PaymentMeansCode,VatCategoryCode,VatExemptionReasonCode}.php`,
`src/Internal/VatexCodes.php`, `NOTICE`, tests, contract and absence rows.

**Interfaces:**
- `InvoiceTypeCode` (type `invoice type code`; UNTDID 1001): `MAX_LENGTH = 3`; `compact`; `\A[0-9]{1,3}\z`; constants
  `COMMERCIAL_INVOICE = '380'`, `CREDIT_NOTE = '381'`, `CORRECTED_INVOICE = '384'`, `SELF_BILLED_INVOICE = '389'`,
  `PARTIAL_INVOICE = '326'`; `isCreditNote(): bool` (`381` only).
- `PaymentMeansCode` (type `payment means code`; UNTDID 4461): `MAX_LENGTH = 3`; `compact`; `\A[0-9A-Z]{1,3}\z`;
  `CREDIT_TRANSFER = '30'`, `DEBIT_TRANSFER = '31'`, `BANK_CARD = '48'`, `DIRECT_DEBIT = '49'`,
  `SEPA_CREDIT_TRANSFER = '58'`, `SEPA_DIRECT_DEBIT = '59'`.
- `VatCategoryCode` (type `VAT category code`; UNCL 5305): `MAX_LENGTH = 2`; `compact`; `\A[A-Z]{1,2}\z`;
  `STANDARD_RATE = 'S'`, `ZERO_RATED = 'Z'`, `EXEMPT = 'E'`, `REVERSE_CHARGE = 'AE'`, `INTRA_COMMUNITY_SUPPLY = 'K'`,
  `EXPORT_OUTSIDE_EU = 'G'`, `OUTSIDE_SCOPE = 'O'`, `CANARY_ISLANDS_IGIC = 'L'`, `CEUTA_MELILLA_IPSI = 'M'`.
- None of the three has an `isListed…()` (controller ruling; UN material).
- `VatExemptionReasonCode` (type `VAT exemption reason code`; VATEX): `MAX_LENGTH = 40` (a storage bound above the
  longest v9.0 code; Task 0 records the longest); `compact`; `\AVATEX-[A-Z]{2}-[A-Z0-9/-]{1,31}\z`; `area():
  non-empty-string` (`EU`, `FR`, …); `isListed(): bool` (report only, against `VatexCodes`).
- `VatexCodes` (`@internal`): `VERSION = '9.0'`; `VALUES`: `list<non-empty-string>`, the code column of the v9.0
  genericode exactly as Task 0 fetched it, no names or descriptions; `contains(string $code): bool`. Its docblock and
  `NOTICE` carry the attribution: source (EC, Registry of supporting artefacts to implement EN16931, VATEX v9.0, URL,
  publication date), "© European Union", licence CC BY 4.0 with its URL, and the change made ("code values only,
  names and descriptions omitted").

- [ ] Tests: `InvoiceTypeCode::from(InvoiceTypeCode::COMMERCIAL_INVOICE)`, `from('381')->isCreditNote()` true,
  `from('999')` accepted, `'1000'` and `'38A'` refused; `PaymentMeansCode::from('zzz')` stored `ZZZ`, `'58'` equals
  `from(PaymentMeansCode::SEPA_CREDIT_TRANSFER)`, `'1234'` refused; `VatCategoryCode::from('ae')` stored `AE`,
  `from('B')` accepted (delisted in v18), `'S1'` and `'ABC'` refused; the nine constants are pairwise distinct;
  `VatExemptionReasonCode::from('vatex-eu-ae')` stored `VATEX-EU-AE`, `area()` `EU`, `isListed()` true;
  `VATEX-EU-IC`, `VATEX-EU-G`, `VATEX-EU-O`, `VATEX-EU-79-C`, `VATEX-FR-FRANCHISE` and `VATEX-ES-IVA23/24` listed (adjust
  to the v9.0 file if one is absent, and record it); Review Focus 5; `'VAT-EU-AE'`, `'VATEX-E-AE'`, `'VATEX-EU-'`
  refused. `VatexCodesTest`: `count(VALUES)` equals the row count Task 0 recorded (the research counted 106), no
  duplicates, every value is accepted by `VatExemptionReasonCode`, and `mb_strlen` of the longest ≤ 40.
- [ ] Contract rows: `InvoiceTypeCode` [`'380'`, [`'38A'`]]; `PaymentMeansCode` [`'ZZZ'`, [`'1234'`]];
  `VatCategoryCode` [`'AE'`, [`'S1'`]]; `VatExemptionReasonCode` [`'VATEX-XX-' . str_repeat('A', 31)`, [`'X-EU-AE'`]] (no refused sample may share three characters with the message, so none starts with `VAT`).
  Absence: `isListed` and `isListedInEn16931` on the three UN-code classes; `fromParts`, `masked` on all four.
- [ ] Implement; gates; commit `feat: EN 16931 codes with the VATEX v9.0 code values`.

### Task 8: Package documentation

**Files:** `vo-einvoicing/{README.md,CHANGELOG.md,CLAUDE.md}`,
`.claude/docs/{README,architecture,domain-model,integrations,known-issues,conventions}.md` (tracked, as in
vo-organisations).

- [ ] `README.md` in vo-organisations' order: intro (source rule, link to `EINVOICING.md`); Status ("0.1.0, pre-1.0: a
  minor may break, each break listed in the CHANGELOG"); Install (Packagist); Usage (a Peppol id with vo-organisations
  validating its value, a Leitweg-ID, a KSeF number); Classes (class, source, E/R/F, value and accessors); Canonical
  forms and accepted input (compact vs trim, case kept where it is); Format only (with reasons); Left out (spec list);
  Third-party data (VATEX v9.0 values, CC BY 4.0, see `NOTICE`; why UN code lists are not bundled); Backward
  compatibility (0.x now; the 1.x promise drafted in vo-organisations' wording, plus: the VATEX snapshot is replaced in
  minors and `isListed()` may change its answer); With the bridges; License.
- [ ] `CHANGELOG.md` `## [Unreleased]` → `### Added` per area. `CLAUDE.md` in vo-organisations' shape (what this is,
  commands with the `composer-local.json` recipe and the Infection command of the Gates, Standard, the Decision table as
  the authority, gotchas: Peppol case-insensitive equality but case-sensitive storage, Leitweg R because of v1.x,
  KSeF 36-character null, the FR parse order, no UN lists). `.claude/docs` with the findings that cost time in
  `known-issues.md`.
- [ ] Commit `docs: vo-einvoicing`.

### Task 9: Doctrine types

**Files:** `vo-einvoicing-doctrine/src/{Orm,Odm}/<Prefix><Class>Type.php` (13 each), `src/{Orm,Odm}/TypeRegistrar.php`,
`tests/Support/{Samples.php,Orm/EInvoice.php,Odm/EInvoice.php}`, `tests/Unit/{Orm,Odm}/{TypeRegistrarTest,
StringTypesTest}.php`, `tests/Unit/Contract/{EveryEInvoicingClassHasATypeTest,ColumnLengthsFollowTheLibraryBoundsTest}.php`,
`tests/Integration/{OrmRoundTripTest,OdmRoundTripTest}.php` (the `.gitkeep` stays).

**Interfaces:** Consumes every value object of Tasks 2-7. Names and lengths (`NAME` constant; `columnLength()` returns
`MAX_LENGTH`): `einv_participant_identifier` 135, `einv_scheme_code` 4, `einv_electronic_address` 259,
`einv_de_leitweg_id` 46, `einv_de_geba` 26, `einv_it_codice_destinatario` 7, `einv_pl_ksef_number` 36,
`einv_fr_addressing_identifier` 130, `einv_fr_routing_code` 100, `einv_invoice_type_code` 3,
`einv_payment_means_code` 3, `einv_vat_category_code` 2, `einv_vat_exemption_reason_code` 40. Both registrars:
`registerAll(): void` (idempotent), `types(): array<non-empty-string, class-string<Type>>`, same keys, same order.

- [ ] Tests, as vo-organisations-doctrine's: `Samples::strings()` rows `[name, canonical sample, literal length,
  BAD_STORED, at-max]`; `TypeRegistrarTest::testNamesFollowThePrefixConvention` with
  `/^einv_(?:[a-z]{2}_)?[a-z0-9]+(?:_[a-z0-9]+)*$/`; `StringTypesTest` round trip, null, refused stored value without
  echoing it, foreign class and plain string refused on write; `EveryEInvoicingClassHasATypeTest` (exactly one type per
  value object per branch; `Internal\`, `Exception\` and the enum `FR\AddressingMesh` excluded; count 13);
  `ColumnLengthsFollowTheLibraryBoundsTest`: `VARCHAR(MAX_LENGTH)` on SQLite for every type; `OrmRoundTripTest`: the
  schema declares `participant VARCHAR(135)` and `ksef VARCHAR(36)`, `iso6523-actorid-upis::0088:ABc` is stored
  `0088:ABc`, `992-abc123-79` is stored `992-ABC123-79`, a 259-character electronic address survives a flush and
  reload; `OdmRoundTripTest` the same with MongoDB (skips without `MONGODB_URI`). `php
  tools/check-autoload-isolation.php src/Orm …` and `src/Odm` pass.
- [ ] Implement; gates with the local profile; `README.md` (Install, Usage, the type table, Backward compatibility),
  `CHANGELOG.md`, `CLAUDE.md` ("Adding a class of vo-einvoicing"), `.claude/docs`; commit `feat: Doctrine types for
  vo-einvoicing`.

### Task 10: Review

The controller runs this task itself, one agent at a time.

- [ ] PhpStorm `get_inspections` on every PHP file of both repositories if the MCP is reachable (otherwise say so);
  fix actionable findings.
- [ ] `/acc:code-review high` on each repository; fix every finding, Suggestions included; re-run the review when the
  fixes are non-trivial. Check by hand: every refused sample's message against the input, every `@see` against
  `EINVOICING.md`, every branch against the Decision table, `NOTICE` against the CC BY 4.0 attribution items, no
  UN description anywhere in `src/`.
- [ ] Refresh the local tools; gates in both repositories; commit `fix: review of 0.1.0`.

### Task 11: Push, CI and tag 0.1.0

Gated on the owner: `msstc4php/vo-einvoicing` and `msstc4php/vo-einvoicing-doctrine` do not exist on GitHub yet. Until
the owner says they exist, stop here and ask (`spd-say "Need review"`).

- [ ] `git remote add origin git@github.com:msstc4php/vo-einvoicing.git` (and `…-doctrine.git`); refresh the local
  tools; gates; `git push -u origin main` for `vo-einvoicing`; all CI jobs green (templates, check, PHPUnit 8.4/8.5
  highest and 8.4 lowest, BC check skips without a tag, Infection).
- [ ] `vo-einvoicing` `CHANGELOG.md` `## [0.1.0] - <date UTC>`, README status line, commit `docs: changelog for 0.1.0`,
  push, green CI; **ask the owner**, then tag `v0.1.0` and push the tag; the owner publishes it on Packagist.
- [ ] `vo-einvoicing-doctrine`: its `composer-ci.json` requires `msstc4php/vo-einvoicing ^0.1` from Packagist, so its
  CI can pass only after the domain tag is on Packagist: push, then re-run the failed jobs once it is; changelog
  `0.1.0`, push, green CI; **ask the owner**, then tag `v0.1.0`. GitHub release pages if `gh` is authenticated.

### Task 12: After release: bundle minors and the family table

Starts once both packages are on Packagist.

- [ ] `vo-base-bundle` branch `main` (1.x), as commit `a649445` did for organisations: `EInvoicingOrmRegistrar` /
  `EInvoicingOdmRegistrar` appended to `DOMAIN_ORM_REGISTRARS` / `DOMAIN_ODM_REGISTRARS`, the `domain_types` info
  text, `suggest` in `composer.json`, `composer-ci.json`, the lowest-dependencies CI cell that removes the domain
  packages, README, `CHANGELOG.md` `## 1.5.0 - <date UTC>` ("`msstc4php/vo-einvoicing-doctrine` joins … (type names
  `einv_*`)"), the ORM and ODM kernel tests asserting one `einv_*` type each; gates; commit `feat: register the
  e-invoicing Doctrine types`; push; green CI; **ask the owner**, tag `v1.5.0`.
- [ ] The same on branch `2.x` (cherry-pick, as `18a89c9` mirrors `a649445`), `## 2.4.0`; gates; push; green CI;
  **ask the owner**, tag `v2.4.0`.
- [ ] `vo-base/README.md` family table: rows `msstc4php/vo-einvoicing` | 0.1.0 | vo-base ^1.4 | Peppol participant
  identifiers, EN 16931 addresses and codes, Leitweg-ID, GEBA, codice destinatario, KSeF number, French addressing
  identifiers; `msstc4php/vo-einvoicing-doctrine` | 0.1.0 | vo-einvoicing ^0.1, vo-base-doctrine ^1.3 | Doctrine types
  for vo-einvoicing; vo-base-bundle versions 1.5.0 / 2.4.0. Stage `README.md` only; commit `docs: family table with
  vo-einvoicing 0.1.0`; push.
