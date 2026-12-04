# Postal plan: `vo-postal` and `vo-postal-doctrine` 0.1.0

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Two new local repositories next to the siblings, `msstc4php/vo-postal` 0.1.0 (a `PostalCode` that always
carries its country and applies that country's official shape, per-country classes with decoded parts where the shape
has parts, and a composite `PostalAddress` with masking and a payload codec) and `msstc4php/vo-postal-doctrine` 0.1.0
(ORM and ODM types), pushed and tagged once the owner has created the GitHub repositories, then registered by a
vo-base-bundle minor.

**Architecture:** `PostalCode` is an abstract string value object implementing vo-base `ResolvesConcreteClass`: its
stored form is `CC:code` (`GB:EC1A 1BB`), so the country travels inside the one string, `ValueObjectMapper` and every
bridge handle it with no codec, and `from()` builds the concrete class the country names. `PostalCode::of(string,
CountryCode)` is the everyday entry. Per-country classes (`Gb\Postcode`, `Us\ZipCode`, …) hold shapes with parts; every
other country is a row of one internal registry served by `SimplePostalCode`. `PostalAddress` is a `final readonly`
composite stored through `PostalAddressCodec` (shipped by `Codecs::all()`), a JSON column in the bridge. Whether a
country enforces (E), reports (R) or only formats (F) is fixed by the spec and recorded once, in Task 0.

**Tech Stack:** PHP 8.4 with `ext-mbstring`, `msstc4php/vo-base ^1.4`, `msstc4php/vo-base-doctrine ^1.3`, PHPUnit,
PHPStan max, Infection.

**Spec:** `vo-base/docs/brainstorms/2026-12-04-postal-requirements.md` (binding, including its four controller rulings of
2026-12-04 UTC); research with sources, quotes and terms: `postal-research.md` (session scratchpad,
`/tmp/claude-1000/-home-user-PhpstormProjects-projects-value-objects/62b0f48f-a8c3-478f-be87-c11310606067/scratchpad/`;
Task 0 moves what it needs into `docs/sources/POSTAL.md`). Where this plan says nothing, the as-built conventions of
`../vo-crypto` and `../vo-crypto-doctrine` apply (scaffold, composer files, `Internal\{Input,Rules,Reason,Slice}`, the
contract test's `rows()`, `ApiAbsenceTest`, `tests/Static/` PHPStan pins, `docs/sources/<NAME>.md` with its Decision
table, tracked `.claude/docs`, CI pinned to bundle-standard `v4.2.0`, `tests/Integration/.gitkeep`); composites follow
`../vo-documents` (`Codecs implements ProvidesCodecs`, codec-backed `__serialize()` / `__unserialize()`) and
`../vo-documents-doctrine` (`AbstractJsonVoType` / `AbstractArrayVoType`, `CompositeTypesTest`).

## Global Constraints

The family's rules, verbatim from the spec:

- Shape rules only from official sources (national postal operators, national authorities, the UPU — an
  intergovernmental organisation — and ISO). Otherwise format only.
- Never refuse a still-valid value: postcode systems change; when a source is old or unclear, the rule is report-only.
- `__toString()` / `jsonSerialize()` give the full canonical value; an address is personal data: `masked()` hides it.
- Exception messages carry no part of the input, not even its length. The country is always required, never guessed.
- No licensed data: no postcode lists, no PAF, no Eircode database, no GeoNames, no UPU tables or examples copied.
- Controller rulings: (1) UPU country sheets are an official source for a format fact; rules are stated in this
  package's own words with the URL and date, quoting at most a few words; no sheet text, table or example is copied;
  (2) no "countries without postcodes" list is shipped; a postcode is optional in `PostalAddress` for every country;
  (3) AU is report-only; BQ is format only; IN and KZ rest on UPU sheets alone; (4) vo-finance's `QrBillAddress` stays.

UPU terms, binding on every file of both repositories (code, tests, docs, commit messages): the UPU sheets and the
General Addressing Issues FAQ say "All rights reserved". No postcode printed in a UPU sheet or FAQ appears anywhere.
Test values come from a source whose terms allow quoting a short example (the gov.uk ILR specification under the Open
Government Licence v3.0, the Royal Mail PAF Programmers' Guide, the USPS FAQ), or are **derived**: built by the plan
author from the shape alone, real or not. A derived value is marked `(derived)` in the test docblock or data-provider
key, and in this plan.

Lessons from the vo-einvoicing and vo-crypto review rounds, binding here:

- A report-only method returns `?bool`, with `null` when no rule applies to the value; every report has a test for each
  of true, false and (where reachable) null.
- `MAX_LENGTH` counts characters of the longest stored (canonical) value; the contract test checks it with `mb_strlen`.
  Address field caps count characters (`mb_strlen`), not bytes.
- Input trimming removes only space, tab, CR and LF at both ends (`Input::trim()`); nothing else is cleaned (no inner
  space collapsing, no Unicode normalisation); an inner character the shape does not allow is refused.
- Every named constructor (`of()`, `tryOf()`, `PostalAddress::of()`) normalises exactly like `from()` / the
  constructor, and a test proves the two paths give equal objects.
- Never refuse a still-valid value: every storage bound (the generic shape's 10 + 12 characters, the address field and
  line caps) is recorded as a ruling in `POSTAL.md` with the reason it refuses nothing valid, and each cap has a test
  asserting the exact refusal message at cap + 1 and acceptance at the cap.
- Messages carry no input. No `ctype_*` functions: character classes are checked with `preg_match`.
- Each character set (digits, the letters A–Z, the PAF letter exclusions, the separators) is one constant in one
  class; every pattern that needs it is built from that constant.
- A factory that returns per-country classes has a PHPStan conditional `@return`, pinned by a `tests/Static/` file that
  PHPStan analyses (as vo-crypto's `ReadmeExampleTypes`); no `@phpstan-ignore`.
- `masked()` follows vo-base `Contract\Maskable`: a non-empty string safe for logs; `__toString()`, `jsonSerialize()`
  and serialization keep the full value.

Packages and tooling:

- `msstc4php/vo-postal`: namespace `MSSTC4PHP\ValueObject\Postal\`; `require`: `php >=8.4`, `ext-mbstring *`,
  `msstc4php/vo-base ^1.4`.
- `msstc4php/vo-postal-doctrine`: namespace `MSSTC4PHP\ValueObject\Postal\Doctrine\`; `require`: `php >=8.4`,
  `msstc4php/vo-postal ^0.1`, `msstc4php/vo-base-doctrine ^1.3`.
- Repositories: `/home/user/PhpstormProjects/projects/value-objects/msstc4php/vo-postal` and `…/vo-postal-doctrine`,
  `git init -b main`, no remote until Task 11.
- Tool configs byte-identical to the `php84` templates of `/home/user/PhpstormProjects/msstc4symfony/bundle-standard`
  tag `v4.2.0` (`.php-cs-fixer.dist.php`, `rector.php`, `phpstan-ci.neon`, `phpunit.xml.dist`, `infection.json5`,
  `Makefile`, `.gitignore`; `phpstan.dist.neon` differs only by `level: max`; its `tests/` path covers `tests/Static`),
  never edited.
- `composer.json` and `composer-ci.json` install from Packagist (no `repositories`), as vo-crypto does.
  `composer-local.json` (gitignored) adds path repositories with `"symlink": true`: `../vo-base` (`dev-main as 1.4.0`);
  for the bridge also `../vo-base-doctrine` (`dev-main as 1.3.0`) and `../vo-postal` (`dev-main as 0.1.0`).
- CI `EXTENSIONS`: `mbstring, xml, ctype, iconv, intl, bcmath` (bcmath for vo-base); the bridge's
  `mbstring, xml, ctype, iconv, intl, bcmath, mongodb, pdo_sqlite`.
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
- Every class cites its source with `@see` (cs-fixer rewrites `@link`) and the `POSTAL.md` section. Code comments in
  English, minimal. Strict PHPStan types. Dates in UTC.

## Decisions this plan makes

- **How a postcode carries its country: one string `CC:code`.** `PostalCode` stays a string value object (vo-base
  `AbstractStringValueObject` + `ResolvesConcreteClass`, as vo-documents' `MachineReadableZone`), stored as the
  ISO 3166-1 alpha-2 code, a colon and the national canonical code: `GB:EC1A 1BB`, `US:12345-6789`. Reasons: the
  constructor of the string base takes one string, and the country must be inside it for `unserialize()`, the mapper
  and every bridge (Symfony, Laravel, Yii, CodeIgniter, Cycle) to rebuild the value with no codec; a column stays one
  indexed `VARCHAR(15)`; the country is in the value, so it is never guessed. Rejected: an embeddable or a JSON payload
  per postcode (ORM-only or unindexable, and every non-Doctrine bridge would need a codec). Consequences:
  `__toString()` / `jsonSerialize()` give `GB:EC1A 1BB`; the national form is `code()`. No colon ever occurs in a
  national code, so the split is unambiguous.
- **Classes vs registry rows.** A shape with parts or a mandated separator gets a class (`Gb\Postcode`, `Us\ZipCode`,
  `Ca\PostalCode`, `Nl\Postcode`, `Ie\Eircode`, `Kz\PostalCode`, `Jp\PostalCode`, `Br\Cep`, `Pl\KodPocztowy`,
  `Se\Postnummer`). A plain digit count (E), AU (R) and every other country (F) is a row of `Internal\PostalCodeFormats`
  served by the one class `SimplePostalCode`. The registry is the single source of the country → class mapping.
- **Factory.** `PostalCode::of(string $code, CountryCode $country)` returns the country's class, with a PHPStan
  conditional `@return` per country group; called on a concrete class (`Gb\Postcode::of(…, CountryCode::DE)`) it
  refuses with `WRONG_COUNTRY` (the `ResolvesConcreteClass` contract: a subclass never builds another country).
  `PostalCode::from('GB:EC1A 1BB')` resolves the same way. A value without a valid `CC:` prefix is refused.
- **Exceptions:** `Exception\InvalidPostalCodeException` and `Exception\InvalidPostalAddressException`, both `final`,
  extending vo-base `InvalidValueObjectException`. Messages `<type> <reason>.`; reasons in `Internal\Reason`:
  `INVALID_FORMAT` `has an invalid format`, `WRONG_COUNTRY` `belongs to another country`, `NO_ADDRESS_LINE` `has no
  address line`, `TOO_MANY_LINES` `has more than four address lines`, `FIELD_TOO_LONG` `has a field longer than 100
  characters`, `INVALID_CHARACTER` `has a control character or invalid UTF-8`, `NO_LOCALITY` `has no locality`,
  `POSTAL_CODE_COUNTRY` `has a postal code of another country`. Type names: `Postal code` (`PostalCode`,
  `SimplePostalCode`), `UK postcode`, `ZIP Code`, `Canadian postal code`, `Dutch postcode`, `Eircode`, `Kazakh postal
  code`, `Japanese postal code`, `CEP`, `Polish postal code`, `Swedish postal code`, `Postal address`.
- **Canonical forms:** upper-case ASCII, the country's separator inserted where the source mandates one (GB, CA, NL,
  IE: one space before the inward / LDU / letters / unique identifier; US ZIP+4, JP, BR, PL: hyphen; SE: space). An
  optional separator on input is the one mandated (a hyphen where a space is mandated is refused). E rows: digits only,
  no separator, no country prefix (`D-10115` for DE is refused; the caller strips it).
- **Generic shape (F, and the accepted form of R):** after upper-casing, 1–10 characters of `[0-9A-Z]` with single
  inner spaces or hyphens, no leading or trailing separator, at most 12 characters in total. Ruling in `POSTAL.md`: the
  research found no code longer than 10 characters (stated in the research's own words, no UPU table copied); a longer
  code becomes possible only through a minor that raises the bound. `SimplePostalCode::MAX_LENGTH` = 15 (`CC:` + 12).
- **Report-only methods** (`?bool`): `matchesNationalFormat()` on every postcode (true for E classes and E rows, the
  four-digit check for AU, null for F); `Gb\Postcode::hasPafLetterPattern()` (null for `GIR 0AA`);
  `Ie\Eircode::hasValidCharacterSet()` (false when the letter O occurs; never null in 0.1.0).
- **Masking:** `PostalCode::masked()` = `CC:` + `maskedCode()`; `maskedCode()` keeps the first `visibleCharacters()`
  alphanumerics and replaces each later alphanumeric with `*`, separators kept: GB the outward code (`EC1A ***`), CA the
  FSA (`A1A ***`), NL the four digits (`1234 **`), IE the routing key (`A12 ****`), every other class
  `min(2, alphanumerics − 1)` (`US:12***-****`, a one-character code `*`). `PostalAddress::masked()` =
  `***, <locality>[, <administrativeArea>][, <postalCode->maskedCode()>], <country alpha-2>`: one `***` for all
  address lines and the dependent locality together (their count is not revealed).
- **`PostalAddress`** (`final readonly`, `ValueObject`, `Maskable`): constructor `(CountryCode $country, string
  $locality, list<string> $addressLines, ?PostalCode $postalCode = null, ?string $dependentLocality = null, ?string
  $administrativeArea = null)`. Every text field: `Input::trim()`, then refused for a `\p{Cc}` character or invalid
  UTF-8 (`INVALID_CHARACTER`), more than 100 characters (`FIELD_TOO_LONG`); blank address lines are dropped, then 0
  lines → `NO_ADDRESS_LINE`, more than 4 → `TOO_MANY_LINES`; a blank locality → `NO_LOCALITY`; a blank optional field
  becomes null; a postal code whose `country()` differs → `POSTAL_CODE_COUNTRY`. Ruling in `POSTAL.md`: ISO 19160-4
  fixes no length; 100 characters is a storage guard above the ISO 20022 70-character address line, so no line a
  payment or invoice format can carry is refused. No addressee, no organisation, no rendering, no transliteration.
- **Codec payload** (`PostalAddressCodec`, flat, `array<string, scalar|null>`): `{country: string, postalCode:
  string|null (the national code()), locality: string, line1: string, line2..line4: string|null, dependentLocality:
  string|null, administrativeArea: string|null}`; a missing nullable key reads as null, non-null lines are compacted in
  order, other keys are refused with one shape message (no input in it). `jsonSerialize()` returns exactly this payload,
  so a view reads back through the codec. `__serialize()` / `__unserialize()` go through the codec, so a forged payload
  re-runs every check.
- **Doctrine:** type names `postal_<snake>`: `postal_code` for the abstract `PostalCode` (`VARCHAR(15)`), one per
  concrete per-country class (`postal_gb_postcode` …), none for `SimplePostalCode` (type the property `PostalCode`), and
  `postal_address` (ORM JSON through `AbstractJsonVoType`, ODM array through `AbstractArrayVoType`, both with
  `PostalAddressCodec`). An embeddable is not offered: the family stores composites through their codec, and the
  postcode column (`postal_code`) is what gets indexed.
- **Out of this plan:** postcode lookup or existence checks, a "countries without postcodes" list (ruling 2),
  `isPostcodeExpected()`, address rendering per country (S42 templates are not public), ISO 3166-2 subdivisions,
  addressee / organisation fields, `QrBillAddress::fromPostalAddress()` (a later vo-finance minor), GB letter rules for
  the third and fourth outward positions (no quote read), Canadian excluded letters (not confirmed), the showcase use.

## Review Focus

1. The country is never guessed and a class never builds another country: `PostalCode::from('EC1A 1BB')` and
   `PostalCode::from('XX:123')` are refused `Postal code has an invalid format.`; `Gb\Postcode::of('10115',
   CountryCode::DE)` is refused `UK postcode belongs to another country.`; `SimplePostalCode::from('GB:EC1A 1BB')` and
   `unserialize()` of a `Gb\Postcode` payload `['value' => 'DE:10115']` are refused with `WRONG_COUNTRY`.
2. Pasted input: `PostalCode::of(" ec1a1bb\r\n", CountryCode::GB)` equals `PostalCode::from('GB:EC1A 1BB')`; a NUL, a
   vertical tab, an inner tab or a double inner space is refused; `of('D-10115', CountryCode::DE)` is refused; Canadian
   lower-case letters are stored upper-case.
3. Never refuse a still-valid value: AU `ab12` is accepted as `AU:AB12` with `matchesNationalFormat()` false; a GB
   code breaking a PAF letter rule (`QA1 1AA` *(derived)*) is accepted with `hasPafLetterPattern()` false; an Eircode
   with the letter O is accepted with `hasValidCharacterSet()` false; NL `0001 AA` *(derived)* is accepted; the generic
   shape accepts 10 alphanumerics with 2 separators and refuses 11 alphanumerics with its exact message.
4. The address: a blank `line2` is dropped; five lines, a 101-character field (101 × `ж`), an ESC character and a
   postal code of another country are refused with their exact messages; 100 × `ж` is accepted; `masked()` contains no
   character of the lines or the dependent locality; the codec refuses an unknown key without echoing it.
5. Storage: `ValueObjectMapper::fromPayload(PostalCode::class, 'US:123456789')` returns a `Us\ZipCode` stored
   `US:12345-6789`; a `postal_code` column reloads a `Gb\Postcode` instance; `postal_address` round-trips through ORM
   JSON and ODM with a null postal code and with four lines.

---

### Task 0: Official sources and the decision table

**Files:** `vo-postal/` (`git init -b main`, nothing else yet), `vo-postal/docs/sources/POSTAL.md`.

**Interfaces:** Produces the **Decision table** at the top of `POSTAL.md`: one row per class and per registry row
group (class or countries, E/R/F, section link, read time UTC), as `CRYPTO.md` has it. Later tasks read their branch
from the table; none re-opens a decision.

- [ ] Header as `CRYPTO.md` (rule, branch words E/R/F, status words reached / snippet / not confirmed / unreachable, the
  research's read window 2026-12-04 13:18Z–13:33Z UTC plus this task's own re-read window, text only, nothing
  executed) and the four controller rulings of the spec, verbatim. A **UPU terms** paragraph: the quoted copyright line
  of the Guide to the headings and the site terms (both short quotes, URLs), and the rule this repository follows (own
  words, at most a few words quoted, URL and sheet date, no table, no example).
- [ ] Decision table, fixed by the spec: E `Gb\Postcode` (shapes; PAF letter positions R), `Us\ZipCode` (US, PR, GU, VI,
  AS, MP, MH, FM, PW), `Ca\PostalCode` (excluded letters not applied), `Nl\Postcode`, `Ie\Eircode` (shape; character
  set R), `Kz\PostalCode`, `Jp\PostalCode`, `Br\Cep`, `Pl\KodPocztowy`, `Se\Postnummer`; E `SimplePostalCode` rows RU,
  IN, CN, BY (6 digits), DE, FR, IT, ES, UA, TR, MX (5 digits), CH, LI, AT, BE (4 digits); R AU (4 digits); F every
  other country (BQ, HK and the British overseas territories named); `PostalAddress` ("—", design input only).
- [ ] One section per source, moving from the research its URL, date, terms and status, with the rule restated in
  this package's own words: Russian Government Decree 725 (cl. 2, quote allowed: not a copyright object); Royal Mail
  PAF Programmers' Guide Ed. 7 v6 (the six shapes, the three letter rules quoted, BFPO, GIR 0AA; PAF data never
  bundled); gov.uk ILR 2016/17 Appendix C (OGL v3, with the attribution line "Contains public sector information
  licensed under the Open Government Licence v3.0."); USPS FAQ and Pub. 28 §225; Canada Post addressing guideline;
  Staatscourant 2025-13802 (four digits + two letters, the 0001–0999 range, no copyright: Auteurswet art. 11); eircode.ie
  (seven characters, the letter-O rule and its Dublin exception, quoted); Correios "Tudo sobre CEP"; Japan Post manual
  p.4 and the data readme (copyright waived on data; not bundled); Australia Post policy (why AU is R, the UPU FAQ's
  second Australian type described in own words); Swiss Post (snippet only); ISO 19160-4 scope (design input); UPU S42
  brochure (design input); per UPU sheet used (DEU, FRA, ITA, ESP, UKR, TUR, MEX, CHE, AUT, BEL, IND, CHN, BLR, KAZ,
  POL, SWE, RUS, IRL, NLD, USA, BRA, JPN): URL, sheet date, the rule in own words or a quote of at most a few words.
  No postcode from any UPU document is written into this file.
- [ ] **Storage bounds and caps** subsection with the rulings of *Decisions*: generic shape 10 alphanumerics / 12
  characters (`SimplePostalCode::MAX_LENGTH` 15); per-class `MAX_LENGTH` arithmetic (`CC:` + the longest canonical
  code); address fields 100 characters, 1–4 lines, with the reason each refuses nothing valid.
- [ ] **Test values** subsection: the GB values quoted from the ILR (OGL) — `M1 1AA`, `M60 1NW`, `CR2 6XH`, `DN55 1PT`,
  `W1P 1BB`, `EC1A 1BB`, `ZZ99 9ZZ` — and from the PAF guide `BF1 0AA`, `GIR 0AA`; the USPS FAQ's `12345-6789`; and the
  statement that every other test value is derived from a shape and marked `(derived)`.
- [ ] "Format only" and "Left out" lists with reasons (spec Out of this plan; the Canadian letters and the GB third /
  fourth position rules not read; the KZ letter positions; the NL letter combinations rumour without official text).
- [ ] Commit `docs: postal code sources and decisions`.

### Task 1: Scaffold both repositories

**Files:**
- `vo-postal/`: tool configs (Global Constraints), `composer.json`, `composer-ci.json`, `composer-local.json`,
  `deptrac.yaml` (vo-crypto's), `.editorconfig`, `.gitattributes`, `LICENSE`, `phpstan-baseline.neon`, `SECURITY.md`,
  `.github/workflows/checks.yml`, `CLAUDE.md` (stub), `src/Exception/{InvalidPostalCodeException,
  InvalidPostalAddressException}.php`, `src/Internal/{Reason,Input,Rules,Slice}.php`,
  `tests/Unit/PostalContractTest.php`, `tests/Unit/ApiAbsenceTest.php`, `tests/Unit/Internal/{InputTest,RulesTest,
  SliceTest}.php`, `tests/Static/.gitkeep`, `tests/Integration/.gitkeep` (committed: `phpunit.xml.dist` names it);
- `vo-postal-doctrine/` (`git init -b main`): the same set from `vo-crypto-doctrine` (with
  `tools/check-autoload-isolation.php`, its `deptrac.yaml`, its workflow with the MongoDB service), empty registrars
  `src/{Orm,Odm}/TypeRegistrar.php`, `tests/Integration/.gitkeep` until Task 9 adds the round trips.

**Interfaces:** Produces:
- `Input::trim(string $value): string` (space, tab, CR, LF at both ends only).
- `Rules::code(non-empty-string $type, non-empty-string $reason): InvalidPostalCodeException` and
  `Rules::address(non-empty-string $reason): InvalidPostalAddressException` (type `Postal address`).
- `Reason` constants of *Decisions*.
- `Slice::of(string $value, int $offset, ?int $length = null): non-empty-string` (`\LogicException` on empty).
- `PostalContractTest::rows()` (private static): `array<class-string<PostalCode>, array{non-empty-string,
  list<non-empty-string>}>` = concrete class ⇒ [longest accepted stored form, refused samples, one per reason the class
  can give]; tests as `CryptoContractTest` (final, extends `PostalCode`, `MAX_LENGTH` is `mb_strlen` of the longest,
  serialization round trip, no 3-character window of a refused sample in its message), plus
  `testTheExceptionsAreFinalAndExtendTheVoBaseBase`. Refused samples are chosen so no 3-character window occurs in the
  message (Task 2 onwards). `ApiAbsenceTest::absent()`: rows `[class, method]`; later tasks add theirs; both skip on an
  empty provider.

- [ ] Copy the tool configs from the templates (not from a sibling); run the `templates` job's compare script locally:
  no output, exit 0. `composer*.json` as vo-crypto's with this name, `ext-mbstring` instead of `ext-bcmath`,
  description ("Value objects for postal codes with their country's official shape, per-country classes with decoded
  parts, and a composite postal address with masking."), keywords (`value-object`, `postal-code`, `postcode`,
  `zip-code`, `eircode`, `postal-address`, `address`, `kyc`, `pii`, `masking`, `ddd`). `.gitattributes` from vo-crypto.
  `SECURITY.md`: "No version is released yet; `main` is supported until 1.0." `checks.yml`: vo-crypto's with
  `EXTENSIONS` per Global Constraints, bundle-standard `ref: v4.2.0`, cron `'7 5 * * 1'` (bridge `'11 5 * * 1'`).
- [ ] Tests: `InputTest::testTrimDropsOnlySpaceTabCrLf`: `Input::trim(" \t ec1a \r\n")` is `'ec1a'`;
  `testTrimKeepsNulAndVerticalTab`: `Input::trim("\0x\x0B")` unchanged; `testTrimKeepsInnerSpaces`: `' a  b '` → `'a  b'`.
  `RulesTest`: `Rules::code('X', Reason::INVALID_FORMAT)` message `'X has an invalid format.'` and class
  `InvalidPostalCodeException`; `Rules::address(Reason::NO_LOCALITY)` message `'Postal address has no locality.'`.
  `SliceTest`: `Slice::of('ab', 1)` is `'b'`, `Slice::of('ab', 2)` throws `\LogicException`.
- [ ] Gates in both repositories (the bridge's contract tests come in Task 9); commit `chore: scaffold` in each.

### Task 2: `PostalCode`, the registry and `SimplePostalCode`

**Files:** `src/PostalCode.php`, `src/SimplePostalCode.php`, `src/Internal/{Branch,PostalCodeFormat,PostalCodeFormats,
Charset,GenericShape,CodeMask}.php`, `tests/Unit/{PostalCodeTest,SimplePostalCodeTest}.php`,
`tests/Unit/Internal/{PostalCodeFormatsTest,GenericShapeTest,CodeMaskTest}.php`, `tests/Static/PostalCodeTypes.php`,
contract and absence rows.

**Interfaces:** Produces:
- `Internal\Charset`: `DIGIT = '0-9'`, `LETTER = 'A-Z'`, `ALNUM = '0-9A-Z'` (the only place these classes are spelled).
- `enum Internal\Branch { case Enforced; case ReportOnly; case FormatOnly; }`.
- `final readonly class Internal\PostalCodeFormat`: `class-string<PostalCode> $class`, `Branch $branch`,
  `?non-empty-string $digits` (the national pattern of a `SimplePostalCode` row, e.g. `'[0-9]{5}'`, built from
  `Charset::DIGIT`; null for F rows and for countries with their own class).
- `Internal\PostalCodeFormats::for(CountryCode $country): PostalCodeFormat` — a `match`: in this task RU, IN, CN, BY →
  E 6 digits; DE, FR, IT, ES, UA, TR, MX → E 5; CH, LI, AT, BE → E 4; AU → R 4; default → F; all `SimplePostalCode`.
  Tasks 3–6 add their countries' arms (their class, `Branch::Enforced`, `digits` null).
- `Internal\GenericShape::canonical(string $code): ?non-empty-string` — upper-cased, null outside the generic shape.
- `Internal\CodeMask::keepLeading(non-empty-string $code, int<0, max> $visible): non-empty-string` (each alphanumeric
  after the first `$visible` alphanumerics becomes `*`; separators kept).
- `abstract class PostalCode extends AbstractStringValueObject implements Maskable, ResolvesConcreteClass`:
  - `const int MAX_LENGTH = 15`;
  - `#[Override] static from(string $value): static` — `Input::trim()`, then `\A([A-Z]{2}):(.*)\z` with a
    `CountryCode::tryFrom()` case, else `Rules::code(static::typeName(), INVALID_FORMAT)`; the registry's class for the
    country: if it is `static::class`, `new static($value)`; if `static` is `PostalCode`, `$class::from($value)`;
    otherwise `WRONG_COUNTRY`;
  - `#[Override] static tryFrom(string $value): ?static` (catches `InvalidValueObjectException` only);
  - `final static of(string $code, CountryCode $country): self` = `static::from($country->value . ':' . $code)`, with
    the conditional `@return` (`SimplePostalCode` only in this task; Tasks 3–6 add their arm before the
    `SimplePostalCode` fallback, e.g. `($country is CountryCode::GB|CountryCode::JE|CountryCode::GG|CountryCode::IM ?
    Gb\Postcode : (… : SimplePostalCode))`); if PHPStan cannot prove the body, the body dispatches with a `match` on
    `PostalCodeFormats::for($country)->class` (one arm per class) and keeps the `instanceof static` check;
  - `final static tryOf(string $code, CountryCode $country): ?self` (the same conditional with `|null`);
  - `final protected function parse(string $value): string` — the prefix split as in `from()` (the inner code trimmed with
    `Input::trim()`), the registry's class must be `static::class` (`WRONG_COUNTRY`; this is what refuses
    `new Gb\Postcode('DE:10115')` and a forged `unserialize()`), then `$country->value . ':' .
    static::canonicalCode($code, $country)`;
  - `abstract protected static function canonicalCode(string $code, CountryCode $country): non-empty-string` and
    `abstract protected static function typeName(): non-empty-string` (`@internal` hooks; `PostalCode::typeName()` is
    used by `from()` when called on the abstract class and returns `'Postal code'`);
  - `country(): CountryCode`; `code(): non-empty-string` (national canonical, no prefix);
    `abstract matchesNationalFormat(): ?bool`; `masked(): non-empty-string` (`CC:` + `maskedCode()`);
    `maskedCode(): non-empty-string` (`CodeMask::keepLeading(code(), visibleCharacters())`);
    `protected visibleCharacters(): int<0, max>` (`min(2, alphanumerics − 1)`; overridden in Tasks 3–5).
- `final class SimplePostalCode extends PostalCode` (type `Postal code`): `MAX_LENGTH = 15`; `canonicalCode()`: E row →
  the code must match `\A<digits>\z` exactly (no separator, no prefix), else `INVALID_FORMAT`; R and F rows →
  `GenericShape::canonical()` or `INVALID_FORMAT`; `matchesNationalFormat()`: E true, R whether the code matches
  `\A<digits>\z`, F null.

- [ ] Tests, all values *(derived)* from the shapes (no UPU value): `PostalCodeFormatsTest` — one row per E country of
  this task with its digit count, AU R, `CountryCode::ZW` and `CountryCode::BQ` F, and
  `testEveryCountryHasARow` (every `CountryCode::cases()` gives a format whose class extends `PostalCode`).
  `SimplePostalCodeTest`: `of('101000', RU)`, `of('400001', IN)`, `of('200000', CN)`, `of('230000', BY)`,
  `of('10115', DE)`, `of('75001', FR)`, `of('20121', IT)`, `of('08001', ES)`, `of('01001', UA)`, `of('34000', TR)`,
  `of('01000', MX)`, `of('8001', CH)`, `of('9490', LI)`, `of('4020', AT)`, `of('4000', BE)` accepted, `code()` as given,
  `matchesNationalFormat()` true; `of('1011', DE)`, `of('101150', DE)`, `of('D-10115', DE)`, `of('10 115', DE)`,
  `of('1O115', DE)` refused `Postal code has an invalid format.`; AU: `of('2000', AU)` report true, `of('ab12', AU)`
  stored `AU:AB12` report false (Review Focus 3), `of('', AU)` refused; F: `of('ab-12 c', ZW)` stored `ZW:AB-12 C`,
  report null; `of('1234 AB', BQ)` accepted as F (ruling 3). `GenericShapeTest`: `'ABCDE-FGHIJ'` (10 + 1) and
  `'ABC-DEF-GHIJ'` (10 + 2 = 12) accepted; `'ABCDEFGHIJK'` (11) null; `'A--B'`, `'-AB'`, `'AB-'`, `'A  B'`, `"A\tB"`,
  `'Ä1'`, `''` null; `'ab1'` → `'AB1'`; reason test in `SimplePostalCodeTest`: `of('ABCDEFGHIJK', ZW)` refused with the
  exact message `Postal code has an invalid format.` and `of('ABCDEFGHIJ', ZW)` accepted (the cap's two sides).
  `PostalCodeTest`: Review Focus 1 and 2 (with `SimplePostalCode` rows in this task; the GB lines arrive in Task 3);
  `of(" 10115\n", DE)` equals `from('DE:10115')` equals `from(" DE: 10115 ")`; `from('de:10115')` and `from('DE10115')`
  refused; `tryOf('x', DE)` null; `PostalCode::from('DE:10115')` is a `SimplePostalCode` and `equals()` the `of()` one;
  `country()` DE, `code()` `'10115'`, `(string)` and `jsonSerialize()` `'DE:10115'`; `masked()` `'DE:10***'`,
  `of('1', ZW)->masked()` `'ZW:*'`, `of('ab', ZW)->masked()` `'ZW:A*'`; `ValueObjectMapper` (vo-base) `supports(
  PostalCode::class)` true and `fromPayload(PostalCode::class, 'DE:10115')` a `SimplePostalCode`. `CodeMaskTest`:
  `keepLeading('12345-6789', 2)` `'12***-****'`, `keepLeading('EC1A 1BB', 4)` `'EC1A ***'`, `keepLeading('AB', 0)`
  `'**'`.
- [ ] `tests/Static/PostalCodeTypes.php`: `public function simple(): SimplePostalCode { return PostalCode::of('10115',
  CountryCode::DE); }` and `public function unknown(CountryCode $c): PostalCode { return PostalCode::of('1', $c); }`
  (Tasks 3–6 add one method per class); `make check` analyses it.
- [ ] Contract row `SimplePostalCode` [`'ZW:ABC-DEF-GHIJ'`, [`'ZW:ABCDEFGHIJK'`, `'GB:EC1A 1BB'`]] — the second refused
  sample stays `INVALID_FORMAT` until Task 3 maps GB to `Gb\Postcode`, then becomes the `WRONG_COUNTRY` sample (Task 3
  re-runs the row). Absence: `PostalCode` and `SimplePostalCode` have no `guess`, `detect`, `fromString`,
  `isPostcodeExpected`, `exists`, `hasValidCheckDigit`.
- [ ] Implement; gates; commit `feat: PostalCode with its country, the format registry and SimplePostalCode`.

### Task 3: `Gb\Postcode`

**Files:** `src/Gb/Postcode.php`, `tests/Unit/Gb/PostcodeTest.php`, registry arm, conditional `@return` arm, static
pin, contract and absence rows.

**Interfaces:** Consumes Task 2. `final class Gb\Postcode extends PostalCode` (type `UK postcode`; E shapes, R letters),
countries GB, JE, GG, IM; `MAX_LENGTH = 11`.
- Constants (single source): `FIRST_EXCLUDED = 'QVX'`, `SECOND_EXCLUDED = 'IZ'`, `INWARD_EXCLUDED = 'CIKMOV'` (the three
  quoted PAF rules), `SPECIAL = 'GIR 0AA'`.
- `canonicalCode()`: upper-case; `GIR 0AA` / `GIR0AA` → `SPECIAL`; else the code without its one optional space before
  the last three characters must be an outward of the six PAF shapes (`A9`, `A99`, `AA9`, `AA99`, `A9A`, `AA9A`) plus
  an inward `9AA`; stored with one space. Anything else `INVALID_FORMAT`.
- `outwardCode(): non-empty-string`, `inwardCode(): non-empty-string`, `area(): non-empty-string` (the leading letters
  of the outward code), `matchesNationalFormat(): true`, `hasPafLetterPattern(): ?bool` (null for `GIR 0AA`; false when
  the first letter is in `FIRST_EXCLUDED`, the second letter of a two-letter area in `SECOND_EXCLUDED`, or an inward
  letter in `INWARD_EXCLUDED`), `visibleCharacters()` = length of the outward code.

- [ ] Tests (ILR / OGL values first; docblock carries the OGL attribution line): `M1 1AA`, `M60 1NW`, `CR2 6XH`,
  `DN55 1PT`, `W1P 1BB`, `EC1A 1BB` accepted unchanged with GB, `hasPafLetterPattern()` true, `outwardCode()`
  `M60` / `inwardCode()` `1NW` / `area()` `M`, `DN55` → `area()` `DN`; `ZZ99 9ZZ` accepted (ILR generic code;
  `hasPafLetterPattern()` false: second letter Z); `BF1 0AA` (PAF, BFPO) accepted; `GIR 0AA` and `gir0aa` accepted,
  report null, `outwardCode()` `GIR`; `'BFPO 13'` refused (a BFPO number is not a postcode); Review Focus 2's
  `" ec1a1bb\r\n"`; `'EC1A  1BB'`, `'EC1A-1BB'`, `'EC1A1B'`, `'EC1A 1BBX'`, `'1EC 1BB'` refused `UK postcode has an
  invalid format.`; report false *(derived)*: `QA1 1AA` (first Q), `AI1 1AA` (second I), `A1 1AC` (inward C) accepted;
  JE, GG, IM: `of('EC1A 1BB', CountryCode::JE)` is a `Gb\Postcode` with `country()` JE (the shape is shared; the value is
  the caller's);  `masked()` `'GB:EC1A ***'`, `of('M1 1AA', GB)->maskedCode()` `'M1 ***'`; Review Focus 1's
  `Gb\Postcode::of('10115', CountryCode::DE)`, and `PostalCode::of('EC1A 1BB', CountryCode::GI)` is a
  `SimplePostalCode` (overseas territories are F).
- [ ] Contract row [`'GB:EC1A 1BB'`, [`'GB:QQQQ 1BB'`, `'US:12345'`]]; re-run the `SimplePostalCode` row (its
  `GB:EC1A 1BB` sample now refused with `WRONG_COUNTRY`). Static pin `gb(): Gb\Postcode`. Absence: no `fromPaf`,
  `isValidPaf`, `exists`.
- [ ] Implement; gates; commit `feat: UK postcode`.

### Task 4: `Us\ZipCode` and `Ca\PostalCode`

**Files:** `src/Us/ZipCode.php`, `src/Ca/PostalCode.php`, tests, registry arms, `@return` arms, static pins, contract
and absence rows.

**Interfaces:**
- `final class Us\ZipCode extends PostalCode` (type `ZIP Code`; E), countries US, PR, GU, VI, AS, MP, MH, FM, PW;
  `MAX_LENGTH = 13`; `canonicalCode()`: `\A[0-9]{5}(?:-?[0-9]{4})?\z` else `INVALID_FORMAT`; nine digits stored with the
  hyphen. `zip5(): non-empty-string`, `plus4(): ?non-empty-string`, `isZipPlus4(): bool`, `matchesNationalFormat():
  true`.
- `final class Ca\PostalCode extends PostalCode` (type `Canadian postal code`; E), country CA; `MAX_LENGTH = 10`;
  `canonicalCode()`: upper-case, `\A[A-Z][0-9][A-Z] ?[0-9][A-Z][0-9]\z` (built from `Charset`), stored with one space.
  `forwardSortationArea()`, `localDeliveryUnit()` (both `non-empty-string`), `matchesNationalFormat(): true`,
  `visibleCharacters()` 3. No letter exclusions (not confirmed).

- [ ] Tests: USPS FAQ `12345-6789` accepted, `zip5()` `12345`, `plus4()` `6789`, `isZipPlus4()` true; `123456789`
  *(derived)* stored `12345-6789` and equals the FAQ value (Review Focus 5's mapper line too); `12345` *(derived)*
  `plus4()` null; `of('00901', CountryCode::PR)` *(derived)* is a `Us\ZipCode` with `country()` PR (the eight other
  territories in a data provider); `'1234'`, `'12345-678'`, `'12345 6789'`, `'12345--6789'`, `'ABCDE'` refused `ZIP Code
  has an invalid format.`; `masked()` `'US:12***-****'`. Canada *(derived)*: `of('a1a1a1', CA)` stored `CA:A1A 1A1`,
  `forwardSortationArea()` `A1A`, `localDeliveryUnit()` `1A1`; `'A1A-1A1'`, `'A1A  1A1'`, `'1A1 A1A'`, `'A1A 1A'`
  refused `Canadian postal code has an invalid format.`; `of('D1A 1A1', CA)` accepted (letters not restricted);
  `masked()` `'CA:A1A ***'`.
- [ ] Contract rows `Us\ZipCode` [`'US:12345-6789'`, [`'US:1234'`, `'CA:A1A 1A1'`]], `Ca\PostalCode`
  [`'CA:A1A 1A1'`, [`'CA:A1A-1A1'`, `'US:12345'`]]. Static pins `us(): Us\ZipCode` (also for `CountryCode::PR`),
  `ca(): Ca\PostalCode`. Absence: `ZipCode` no `state`, `fromZip5`; `Ca\PostalCode` no `province`.
- [ ] Implement; gates; commit `feat: US ZIP Code and Canadian postal code`.

### Task 5: `Nl\Postcode`, `Ie\Eircode` and `Kz\PostalCode`

**Files:** `src/Nl/Postcode.php`, `src/Ie/Eircode.php`, `src/Kz/PostalCode.php`, tests, registry arms, `@return` arms,
static pins, contract and absence rows.

**Interfaces:**
- `final class Nl\Postcode` (type `Dutch postcode`; E), country NL; `MAX_LENGTH = 10`; `\A[0-9]{4} ?[A-Z]{2}\z` after
  upper-casing, stored `1234 AB`; leading zero allowed (the 0001–0999 range of Staatscourant 2025-13802). `digits()`,
  `letters()`, `matchesNationalFormat(): true`, `visibleCharacters()` 4.
- `final class Ie\Eircode` (type `Eircode`; E shape, R character set), country IE; `MAX_LENGTH = 11`; `\A[0-9A-Z]{3}
  ?[0-9A-Z]{4}\z` after upper-casing, stored with one space. `routingKey()`, `uniqueIdentifier()`,
  `matchesNationalFormat(): true`, `hasValidCharacterSet(): ?bool` (false when `O` occurs; the excluded letter is one
  constant), `visibleCharacters()` 3.
- `final class Kz\PostalCode` (type `Kazakh postal code`; E), country KZ; `MAX_LENGTH = 10`; `\A[0-9]{6}\z` or
  `\A[A-Z][0-9]{2}[A-Z][0-9][A-Z][0-9]\z` after upper-casing, no separator. `isLegacyNumeric(): bool`,
  `matchesNationalFormat(): true`.

- [ ] Tests, every value *(derived)*: NL `of('1234ab', NL)` stored `NL:1234 AB`, `digits()` `1234`, `letters()` `AB`;
  `0001 AA` accepted (Review Focus 3); `'1234 A1'`, `'123 AB'`, `'1234-AB'`, `'1234  AB'` refused `Dutch postcode has an
  invalid format.`; `masked()` `'NL:1234 **'`. IE `of('a12b3c4', IE)` stored `IE:A12 B3C4`, `routingKey()` `A12`,
  `uniqueIdentifier()` `B3C4`, `hasValidCharacterSet()` true; `A12 B3O4` accepted with `hasValidCharacterSet()` false
  and `A12 B304` (digit zero) true; `'A12-B3C4'`, `'A12 B3C'`, `'A12 B3C45'` refused `Eircode has an invalid format.`;
  `masked()` `'IE:A12 ****'`. KZ `A10B2C3` accepted, `isLegacyNumeric()` false; `050000` accepted, true; `'A10B2C'`,
  `'0500000'`, `'A10 B2C3'`, `'1A0B2C3'` refused `Kazakh postal code has an invalid format.`; `masked()` `'KZ:A1*****'`.
- [ ] Contract rows `Nl\Postcode` [`'NL:1234 AB'`, [`'NL:12345'`, `'IE:A12 B3C4'`]], `Ie\Eircode` [`'IE:A12 B3C4'`,
  [`'IE:A12-B3C4'`, `'NL:1234 AB'`]], `Kz\PostalCode` [`'KZ:A10B2C3'`, [`'KZ:A10B2C'`, `'NL:1234 AB'`]]. Static pins.
  Absence: `Eircode` no `exists`, `address`; `Kz\PostalCode` no `toLegacy`, `toAlphanumeric`.
- [ ] Implement; gates; commit `feat: Dutch postcode, Eircode and Kazakh postal code`.

### Task 6: `Jp\PostalCode`, `Br\Cep`, `Pl\KodPocztowy`, `Se\Postnummer`

**Files:** `src/Jp/PostalCode.php`, `src/Br/Cep.php`, `src/Pl/KodPocztowy.php`, `src/Se/Postnummer.php`,
`src/Internal/DigitGroups.php`, tests, registry arms, `@return` arms, static pins, contract and absence rows.

**Interfaces:**
- `Internal\DigitGroups::canonical(string $code, positive-int $head, positive-int $tail, '-'|' ' $separator):
  ?non-empty-string` — `\A[0-9]{head}<separator>?[0-9]{tail}\z`, returns `head . separator . tail`; null otherwise.
- Four `final` classes, each E, `matchesNationalFormat(): true`, `canonicalCode()` through `DigitGroups` or
  `INVALID_FORMAT`: `Jp\PostalCode` (type `Japanese postal code`) JP, 3 + 4, `-`, `MAX_LENGTH = 11`; `Br\Cep` (type
  `CEP`) BR, 5 + 3, `-`, `MAX_LENGTH = 12`; `Pl\KodPocztowy` (type `Polish postal code`) PL, 2 + 3, `-`,
  `MAX_LENGTH = 9`; `Se\Postnummer` (type `Swedish postal code`) SE, 3 + 2, `' '`, `MAX_LENGTH = 9`.

- [ ] Tests, every value *(derived)*: `of('1234567', JP)` and `of('123-4567', JP)` both `JP:123-4567`; `of('12345678',
  BR)` `BR:12345-678`; `of('12345', PL)` `PL:12-345`; `of('98765', SE)` and `of('987 65', SE)` `SE:987 65`; each class
  refuses the other separator (`'765 4321'` JP, `'987-65'` SE), a short and a long digit run, and a letter, with its
  exact message; `DigitGroupsTest` covers null for each; `masked()` `'JP:12*-****'`, `'SE:98* **'`.
- [ ] Contract rows `Jp\PostalCode` [`'JP:123-4567'`, [`'JP:765 4321'`, `'SE:987 65'`]], `Br\Cep` [`'BR:12345-678'`,
  [`'BR:1234-678'`, `'SE:987 65'`]], `Pl\KodPocztowy` [`'PL:12-345'`, [`'PL:12 345'`, `'SE:987 65'`]],
  `Se\Postnummer` [`'SE:987 65'`, [`'SE:987-65'`, `'PL:12-345'`]]. Static pins. `PostalCodeFormatsTest` gains the ten
  per-class countries' rows (class, E).
- [ ] Implement; gates; commit `feat: Japanese, Brazilian, Polish and Swedish postal codes`.

### Task 7: `PostalAddress`, its codec and `Codecs`

**Files:** `src/PostalAddress.php`, `src/PostalAddressCodec.php`, `src/Codecs.php`, `src/Internal/Text.php`,
`tests/Unit/{PostalAddressTest,PostalAddressCodecTest,CodecsTest}.php`, absence rows.

**Interfaces:** Consumes `PostalCode` (Tasks 2–6), `Rules::address()`.
- `Internal\Text::field(string $value): ?non-empty-string` (`Input::trim()`; `''` → null; `INVALID_CHARACTER` for
  invalid UTF-8 or `\p{Cc}`; `FIELD_TOO_LONG` above `PostalAddress::MAX_FIELD_LENGTH` characters via `mb_strlen`).
- `final readonly class PostalAddress implements ValueObject, Maskable`: `const int MAX_FIELD_LENGTH = 100`,
  `const int MAX_LINES = 4`; public properties `CountryCode $country`, `non-empty-string $locality`,
  `non-empty-list<non-empty-string> $addressLines`, `?PostalCode $postalCode`, `?non-empty-string $dependentLocality`,
  `?non-empty-string $administrativeArea`; the constructor of *Decisions*; `static of(CountryCode $country, string
  $locality, list<string> $addressLines, ?string $postalCode = null, ?string $dependentLocality = null, ?string
  $administrativeArea = null): self` (a non-blank `$postalCode` through `PostalCode::of($postalCode, $country)`; its
  refusal propagates as `InvalidPostalCodeException`); `equals()` (same country, null-safe `equals()` of the postal
  code, identical strings and lines); `masked()` per *Decisions*; `jsonSerialize()` = the codec payload;
  `__serialize()` = `PostalAddressCodec::encode($this)`; `__unserialize(array $data)` (fresh-instance check as vo-base
  `FreshInstance`, decode through the codec, copy the properties).
- `final readonly class PostalAddressCodec implements PayloadCodec` (`@implements PayloadCodec<PostalAddress>`):
  payload of *Decisions*; a `country` that is not a `CountryCode` value, a non-string required field or a non-string,
  non-null optional field, or another key → `InvalidPayloadException` with one shape message; value refusals propagate.
- `final class Codecs implements ProvidesCodecs`: `all()` = `[new PostalAddressCodec()]`.

- [ ] Tests, every value *(derived)* except GB codes from the ILR: `new PostalAddress(CountryCode::GB, 'London',
  ['1 Example Street', '  ', 'Flat 2'], PostalCode::of('EC1A 1BB', CountryCode::GB))` has lines `['1 Example Street',
  'Flat 2']`; `PostalAddress::of(CountryCode::GB, ' London ', ['1 Example Street', '', 'Flat 2'], 'ec1a1bb')` equals it;
  `of(…, postalCode: '  ')` has a null postal code; Review Focus 4 with exact messages (`Postal address has more than four
  address lines.`, `Postal address has a field longer than 100 characters.` for `str_repeat('ж', 101)` as locality and
  as a line, acceptance of `str_repeat('ж', 100)`, `Postal address has a control character or invalid UTF-8.` for
  `"Main\x1BStreet"` and `"\xC3\x28"`, `Postal address has a postal code of another country.` for a DE code in a GB
  address, `Postal address has no address line.` for `['', ' ']`, `Postal address has no locality.` for `' '`);
  `of(CountryCode::GB, 'London', ['x'], 'XXX')` throws `InvalidPostalCodeException`; no postcode for AE accepted
  (ruling 2); `masked()` of the GB address with `dependentLocality: 'Clerkenwell'` and `administrativeArea: 'Greater
  London'` is exactly `'***, London, Greater London, EC1A ***, GB'` and contains none of `Example`, `Flat`,
  `Clerkenwell`; without a postal code `'***, Dubai, AE'`; `jsonSerialize()` equals the payload with `line3`/`line4`
  null; `unserialize(serialize($address))` equals it; `unserialize()` of a payload with a DE code under GB is refused;
  `equals()` false when only `administrativeArea` differs.
  `PostalAddressCodecTest`: encode / decode round trip; missing `line2..4`, `postalCode`, `dependentLocality`,
  `administrativeArea` keys read as null; `{…, line1: 'a', line3: 'c'}` decodes to `['a', 'c']`; `country: 'XX'`,
  `country: 1`, `locality: null`, an extra key `street` → `InvalidPayloadException` whose message contains none of the
  payload's values; encoding another value object → `\LogicException`. `CodecsTest`: `Codecs::all()` holds one
  `PostalAddressCodec`; `new ValueObjectMapper(Codecs::all())` gives `isComposite(PostalAddress::class)` true and
  round-trips the address through `toPayload()` / `fromPayload()` and `fromUntrustedPayload()`.
- [ ] Absence: `PostalAddress` has no `format`, `render`, `toLines`, `addressee`, `recipient`, `organisation`,
  `withPostalCode`, `fromString`.
- [ ] Implement; gates; commit `feat: PostalAddress with masking and its payload codec`.

### Task 8: Package documentation

**Files:** `vo-postal/{README.md,CHANGELOG.md,CLAUDE.md}`,
`.claude/docs/{README,architecture,domain-model,integrations,known-issues,conventions}.md` (tracked, as in vo-crypto).

- [ ] `README.md` in vo-crypto's order: intro (source rule, "shape only: no lookup, no existence check", link to
  `POSTAL.md`); Status ("0.1.0, pre-1.0: a minor may break, each break listed in the CHANGELOG"); Install; Usage
  (`PostalCode::of()` with a country from a form select, the stored `CC:code` form vs `code()`, a KYC address with
  `PostalAddress::of()` and `masked()` in a log line, the mapper with `Codecs::all()` and the bundle's
  `codec_providers`); Classes (class, countries, E/R/F, canonical form, accessors, masked form); Countries without a rule
  (F, and why no "no postcode" list ships: ruling 2); Accepted input (trim only, upper-casing, the one optional
  separator, no country prefix); Address fields and caps; Left out; Backward compatibility (0.x now; the 1.x promise in
  vo-crypto's wording); With the bridges; License. Every example value derived or from the ILR / USPS, run through
  the code before it is committed; no UPU value.
- [ ] `CHANGELOG.md` `## [Unreleased]` → `### Added` per class. `CLAUDE.md` in vo-crypto's shape (what this is, commands
  with the `composer-local.json` recipe and the Infection command of the Gates, Standard, the Decision table as the
  authority, the UPU terms rule, gotchas: `CC:code` is the stored form and `code()` the national one; a concrete class
  never builds another country; the registry is the only country → class map and the `@return` of `of()` must follow
  it; JE/GG/IM share the GB shape, the overseas territories do not; masking keeps separators).
  `.claude/docs` with the findings that cost time in `known-issues.md`.
- [ ] Commit `docs: vo-postal`.

### Task 9: Doctrine types

**Files:** `vo-postal-doctrine/src/{Orm,Odm}/{PostalCodeType,GbPostcodeType,UsZipCodeType,CaPostalCodeType,
NlPostcodeType,IeEircodeType,KzPostalCodeType,JpPostalCodeType,BrCepType,PlKodPocztowyType,SePostnummerType,
PostalAddressType}.php`, `src/{Orm,Odm}/TypeRegistrar.php`, `tests/Support/{Samples.php,Orm/Customer.php,
Odm/Customer.php}`, `tests/Unit/{Orm,Odm}/{TypeRegistrarTest,StringTypesTest,CompositeTypesTest}.php`,
`tests/Unit/Contract/{EveryPostalClassHasATypeTest,ColumnLengthsFollowTheLibraryBoundsTest}.php`,
`tests/Integration/{OrmRoundTripTest,OdmRoundTripTest}.php` (the `.gitkeep` stays).

**Interfaces:** Consumes Tasks 2–7. Names, classes and lengths (`NAME` constant; string types' `columnLength()` returns
`MAX_LENGTH`): `postal_code` `PostalCodeType` 15 (`valueObjectClass()` the abstract `PostalCode`), `postal_gb_postcode`
11, `postal_us_zip_code` 13, `postal_ca_postal_code` 10, `postal_nl_postcode` 10, `postal_ie_eircode` 11,
`postal_kz_postal_code` 10, `postal_jp_postal_code` 11, `postal_br_cep` 12, `postal_pl_kod_pocztowy` 9,
`postal_se_postnummer` 9; `postal_address` `PostalAddressType` (ORM `AbstractJsonVoType<PostalAddress>`, ODM
`AbstractArrayVoType<PostalAddress>`, `codec()` `new PostalAddressCodec()`). Both registrars: `registerAll(): void`
(idempotent), `types(): array<non-empty-string, class-string<Type>>`, same keys, same order.

- [ ] Tests, as vo-crypto-doctrine's and vo-documents-doctrine's: `Samples::strings()` rows `[name, canonical sample,
  literal length, BAD_STORED, at-max]` (at-max = each contract row's longest sample; `postal_code` at-max
  `ZW:ABC-DEF-GHIJ`), `Samples::composites()` the Task 7 address and one with a null postal code and four lines;
  `TypeRegistrarTest::testNamesFollowThePrefixConvention` with `/^postal_[a-z0-9]+(?:_[a-z0-9]+)*$/`; `StringTypesTest`
  round trip, null, refused stored value without echoing it, foreign class and plain string refused on write, and
  `postal_code` reading `'GB:EC1A 1BB'` as a `Gb\Postcode`; `CompositeTypesTest` JSON round trip, null, a stored
  payload with an unknown key refused without echoing it; `EveryPostalClassHasATypeTest` (exactly one type per value
  object per branch; `Internal\`, `Exception\`, `Codecs`, `PostalAddressCodec` and `SimplePostalCode` excluded, the
  last with the reason "type the property `PostalCode`"; count 12); `ColumnLengthsFollowTheLibraryBoundsTest`:
  `VARCHAR(MAX_LENGTH)` on SQLite for every string type; `OrmRoundTripTest`: the schema declares `postcode
  VARCHAR(15)`, `PostalCode::of('123456789', CountryCode::US)` reloads as a `Us\ZipCode` equal to it, the address
  survives a flush and reload; `OdmRoundTripTest` the same with MongoDB (skips without `MONGODB_URI`).
  `php tools/check-autoload-isolation.php src/Orm …` and `src/Odm` pass.
- [ ] Implement; gates with the local profile; `README.md` (Install, Usage, the type table, Backward compatibility),
  `CHANGELOG.md`, `CLAUDE.md` ("Adding a class of vo-postal"), `.claude/docs`; commit `feat: Doctrine types for
  vo-postal`.

### Task 10: Review

The controller runs this task itself, one agent at a time.

- [ ] PhpStorm `get_inspections` on every PHP file of both repositories if the MCP is reachable (otherwise say so);
  fix actionable findings.
- [ ] `/acc:code-review high` on each repository; fix every finding, Suggestions included; re-run the review when the
  fixes are non-trivial. Check by hand: every refused sample's message against the input, every `@see` against
  `POSTAL.md`, every branch against the Decision table, the registry against the `of()` conditional `@return` and the
  static pins, every test value either from the ILR / PAF guide / USPS FAQ or marked *(derived)*, and **no UPU value
  anywhere** (grep both repositories for every postcode the research lists from UPU documents; the list stays in the
  scratchpad, never in the repository), no `ctype_*` in `src/`, each Global Constraints lesson by grep (every report
  method returns `?bool`, every `MAX_LENGTH` equal to its longest sample in characters, every cap with a reason test).
- [ ] Refresh the local tools; gates in both repositories; commit `fix: review of 0.1.0`.

### Task 11: Push, CI and tag 0.1.0

Gated on the owner: `msstc4php/vo-postal` and `msstc4php/vo-postal-doctrine` do not exist on GitHub yet. Until the
owner says they exist, stop here and ask (`spd-say "Need review"`).

- [ ] `git remote add origin git@github.com:msstc4php/vo-postal.git` (and `…-doctrine.git`); refresh the local tools;
  gates; `git push -u origin main` for `vo-postal`; all CI jobs green (templates, check, PHPUnit 8.4/8.5 highest and
  8.4 lowest, BC check skips without a tag, Infection).
- [ ] `vo-postal` `CHANGELOG.md` `## [0.1.0] - <date UTC>`, README status line, commit `docs: changelog for 0.1.0`,
  push, green CI; **ask the owner**, then tag `v0.1.0` and push the tag; the owner publishes it on Packagist.
- [ ] `vo-postal-doctrine`: its `composer-ci.json` requires `msstc4php/vo-postal ^0.1` from Packagist, so its CI can
  pass only after the domain tag is on Packagist: push, then re-run the failed jobs once it is; changelog `0.1.0`, push,
  green CI; **ask the owner**, then tag `v0.1.0`. GitHub release pages if `gh` is authenticated.

### Task 12: After release: bundle minors and the family table

Starts once both packages are on Packagist. Version numbers below assume the e-invoicing (1.5.0 / 2.4.0) and crypto
(1.6.0 / 2.5.0) minors shipped first; otherwise use the next free minor on each branch.

- [ ] `vo-base-bundle` branch `main` (1.x), as commit `a649445` did for organisations: `PostalOrmRegistrar` /
  `PostalOdmRegistrar` appended to `DOMAIN_ORM_REGISTRARS` / `DOMAIN_ODM_REGISTRARS`, the `domain_types` info text,
  `suggest` in `composer.json`, `composer-ci.json`, the lowest-dependencies CI cell that removes the domain packages,
  README, `CHANGELOG.md` `## 1.7.0 - <date UTC>` ("`msstc4php/vo-postal-doctrine` joins … (type names `postal_*`)"),
  the ORM and ODM kernel tests asserting `postal_code` and `postal_address`; gates; commit `feat: register the postal
  Doctrine types`; push; green CI; **ask the owner**, tag `v1.7.0`.
- [ ] The same on branch `2.x` (cherry-pick, as `18a89c9` mirrors `a649445`), plus the README's `codec_providers` line
  naming `MSSTC4PHP\ValueObject\Postal\Codecs` beside the vo-documents one, `## 2.6.0`; gates; push; green CI; **ask
  the owner**, tag `v2.6.0`.
- [ ] `vo-base/README.md` family table: rows `msstc4php/vo-postal` | 0.1.0 | vo-base ^1.4 | postal codes with their
  country's official shape and a masked composite postal address; `msstc4php/vo-postal-doctrine` | 0.1.0 | vo-postal
  ^0.1, vo-base-doctrine ^1.3 | Doctrine types for vo-postal; vo-base-bundle versions 1.7.0 / 2.6.0 as tagged. Stage
  `README.md` only; commit `docs: family table with vo-postal 0.1.0`; push.
