# Crypto address plan: `vo-crypto` and `vo-crypto-doctrine` 0.1.0

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Two new local repositories next to the siblings, `msstc4php/vo-crypto` 0.1.0 (wallet addresses of Bitcoin,
Litecoin, Bitcoin Cash CashAddr, EVM chains, Tron, Solana, XRP with the X-address and destination tag, and TON, each
with its network's own checksum, plus a `Network` enum and an `AddressParser` that never guesses) and
`msstc4php/vo-crypto-doctrine` 0.1.0 (ORM and ODM types), pushed and tagged once the owner has created the GitHub
repositories, then registered by a vo-base-bundle minor.

**Architecture:** Every value object is a string value object (`AbstractStringValueObject`) whose canonical string is
the full address, so `ValueObjectMapper` and every bridge handle it with no codec. Every address class also implements
the package's `Address` interface (`network()`, `usableOn()`). The encodings and checksums (base58 over bcmath,
Base58Check, bech32/bech32m, pure-PHP Keccak-256, CRC16-XMODEM, the CashAddr polymod) live in small `Internal\`
classes, tested against their primary sources' vectors before any address class uses them. Whether a class enforces
(E), reports (R) or only formats (F) is fixed by the spec and recorded once, in Task 0; later tasks implement the
branch Task 0 recorded.

**Tech Stack:** PHP 8.4 with `ext-bcmath`, `msstc4php/vo-base ^1.4`, `msstc4php/vo-base-doctrine ^1.3`, PHPUnit,
PHPStan max, Infection.

**Spec:** `vo-base/docs/brainstorms/2026-12-04-crypto-requirements.md` (binding, including its six controller rulings of
2026-12-04 UTC); research with sources, quotes and test vectors: `crypto-research.md` (session scratchpad,
`/tmp/claude-1000/-home-user-PhpstormProjects-projects-value-objects/62b0f48f-a8c3-478f-be87-c11310606067/scratchpad/`;
Task 0 moves what it needs into `docs/sources/CRYPTO.md`). Where this plan says nothing, the as-built conventions of
`../vo-einvoicing` and `../vo-einvoicing-doctrine` apply (scaffold, composer files, `Internal\{Input,Rules,Reason,
Slice}`, the contract test's `rows()`, `ApiAbsenceTest`, `docs/sources/<NAME>.md` with its Decision table, tracked
`.claude/docs`, CI pinned to bundle-standard `v4.2.0`, `tests/Integration/.gitkeep`).

## Global Constraints

The family's rules, verbatim from the spec:

- Structure and checksums only from the network's primary specification (BIPs, ERCs, TEPs, XLS, the network's
  official docs, or the network's reference implementation source). Otherwise format only.
- Never refuse a still-valid value: future witness versions, unknown CashAddr types, reserved X-address tag flags are
  accepted. A check found later becomes report-only in a minor.
- `__toString()` / `jsonSerialize()` give the full canonical form (Bitcoin bech32 lower-case, EVM in EIP-55 case).
- Exception messages carry no part of the input, not even its length. Factories never pick silently.
- Addresses are public; no `masked()` *(designer's call)*.
- Format and checksum only: no network access, no keys, no signing, no balance or ownership checks, no money movement.
- Controller rulings: (1) Bitcoin Core / Litecoin Core source (MIT) is the primary text for version bytes and HRPs no
  BIP states; (2) EIP-1191 is left out, a mixed-case address failing EIP-55 is refused, the docs tell RSK users to pass
  it lower-cased; (3) Tron prefix 0xa0 is refused; (4) the XRP checksum covers the 0x00 prefix plus the account id;
  (5) report-only methods are named `hasValidCheckDigit()`; (6) USDT, TON comments and memos are left out, the XRP
  destination tag is its own value object.

Lessons from vo-einvoicing's review rounds, binding here:

- A report-only method is named `hasValidCheckDigit()` and returns `null` when no rule applies.
- `MAX_LENGTH` counts characters of the longest stored (canonical) value; the contract test checks it with `mb_strlen`.
- Input trimming removes only space, tab, CR and LF at both ends (`Input::trim()`); nothing else is cleaned; an inner
  space is refused by the shape check.
- Every secondary factory (`fromPayload()`, `fromInt()`) normalises exactly like `from()` and has a test proving it.
- Never refuse a still-valid value: every storage bound is recorded as a ruling in `CRYPTO.md` with the reason it
  refuses nothing valid.
- Messages carry no input. No `ctype_*` functions: character classes are checked with `preg_match`.
- Every report-only and never-refuse case has its own explicit test.
- Each task's tests use the primary sources' own vectors (BIP-173/350 valid and invalid sets, the eight ERC-55
  vectors, the CashAddr tables, the XLS-5 rows, the TEP-2 and docs.ton.org examples, the Tron docs examples). Vectors
  marked *(derived)* below were computed by the plan author with an independent Python implementation from a primary
  vector (same hash, other version byte or HRP) because the source publishes none for that case; the test docblock
  says so.

Packages and tooling:

- `msstc4php/vo-crypto`: namespace `MSSTC4PHP\ValueObject\Crypto\`; `require`: `php >=8.4`, `ext-bcmath *`,
  `msstc4php/vo-base ^1.4`. No GMP, no sodium, no `hash('sha3-256')` (FIPS-202 padding 0x06 is not Keccak-256).
- `msstc4php/vo-crypto-doctrine`: namespace `MSSTC4PHP\ValueObject\Crypto\Doctrine\`; `require`: `php >=8.4`,
  `msstc4php/vo-crypto ^0.1`, `msstc4php/vo-base-doctrine ^1.3`.
- Repositories: `/home/user/PhpstormProjects/projects/value-objects/msstc4php/vo-crypto` and `…/vo-crypto-doctrine`,
  `git init -b main`, no remote until Task 13.
- Tool configs byte-identical to the `php84` templates of `/home/user/PhpstormProjects/msstc4symfony/bundle-standard`
  tag `v4.2.0` (`.php-cs-fixer.dist.php`, `rector.php`, `phpstan-ci.neon`, `phpunit.xml.dist`, `infection.json5`,
  `Makefile`, `.gitignore`; `phpstan.dist.neon` differs only by `level: max`), never edited.
- `composer.json` and `composer-ci.json` install from Packagist (no `repositories`), as vo-einvoicing does.
  `composer-local.json` (gitignored) adds path repositories with `"symlink": true`: `../vo-base` (`dev-main as 1.4.0`);
  for the bridge also `../vo-base-doctrine` (`dev-main as 1.3.0`) and `../vo-crypto` (`dev-main as 0.1.0`).
- CI `EXTENSIONS` adds `bcmath` (vo-base's list): `mbstring, xml, ctype, iconv, intl, bcmath`; the bridge's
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
- Every class cites its source with `@see` (cs-fixer rewrites `@link`) and the `CRYPTO.md` section. Code comments in
  English, minimal. Strict PHPStan types. Dates in UTC.

## Decisions this plan makes

- **Exception:** one family, `Exception\InvalidCryptoAddressException` (`final`, extends vo-base
  `InvalidValueObjectException`), also used by `Xrp\DestinationTag`. Messages are `<type> <reason>.`; reasons in
  `Internal\Reason`: `INVALID_FORMAT` `has an invalid format`, `WRONG_CHECKSUM` `has a wrong checksum`, `WRONG_NETWORK`
  `belongs to another network`. Type names: `Bitcoin address`, `Litecoin address`, `Bitcoin Cash address`,
  `EVM address`, `Tron address`, `Solana address`, `XRP classic address`, `XRP X-address`, `XRP destination tag`,
  `TON address`, and `Crypto address` (the parser's own refusal).
- **Check order:** shape and decoding first (`INVALID_FORMAT`), then the checksum (`WRONG_CHECKSUM`), then structural
  rules on the decoded bytes (`INVALID_FORMAT`). Exception for bech32: a checksum that matches the other constant than
  the witness version requires is `WRONG_CHECKSUM` (BIP-350 lists it under "Invalid checksum").
- **Case:** base58 and base64 are case-sensitive (input kept); bech32 and CashAddr accept all-lower or all-upper,
  refuse mixed, store lower; EVM, Tron hex and TON raw hex are case-insensitive on input.
- **Network and `Address` interface:** `Network` is a string-backed enum; `Address::network()` returns the network the
  encoding names (mainnet when it names none); `Address::usableOn(Network)` answers whether the encoding is accepted on
  a network. Base58 test versions cannot tell testnet from regtest, so they report `*Testnet` and are usable on
  `*Testnet` and `*Regtest`; an XRP classic address and a TON address without the testnet-only flag (or raw) are usable
  on main and test networks. Full table in Task 1.
- **`AddressParser`:** `parse(string, Network)` delegates to the one class (XRP: two classes, dispatched on the first
  non-blank character `r`) and refuses with `WRONG_NETWORK` when `usableOn()` is false; `candidates(string):
  list<Network>` is every network `parse()` accepts, in enum order. Neither returns a guess.
- **EVM report:** the stored value is always the EIP-55 form, so an instance cannot know how its input was cased (and
  `unserialize()` re-parses the canonical form). `Evm\Address::hasValidCheckDigit(string $input): ?bool` is therefore a
  **static** report on an input: null when no letter or all letters one case (no rule applies), true / false per EIP-55
  for mixed case; a malformed input throws the `from()` refusal.
- **Canonical forms:** Bitcoin / Litecoin base58 as given, bech32 lower; CashAddr `<prefix>:<payload>` lower; EVM
  EIP-55; Tron base58 `T…` (hex input converted); Solana as given; XRP as given; destination tag decimal without
  leading zeros; TON user-friendly in base64url (`+` → `-`, `/` → `_`), raw `<decimal workchain>:<64 lower hex>`.
- **Storage bounds (rulings recorded in `CRYPTO.md`):** Bitcoin and Litecoin 76 (`bcrt1`/`rltc1` + witness v16 +
  40-byte program; BIP-350 caps programs at 40 bytes, so no valid address is longer); CashAddr 124 (`bitcoincash:` +
  512-bit hash, the spec's largest size); XRP classic 34 (the docs say "25 to 35 characters", but 0x00 + 24 bytes
  never encodes to more than 34); X-address 47 (35 bytes always encode to 47); TON 76 (raw `-2147483648:` + 64 hex,
  TEP-2's signed 32-bit workchain); Solana 44; Tron 34; EVM 42; destination tag 10.
- **Every non-empty substring** is taken with `Internal\Slice::of()`; no casts or `?: throw` tricks.
- **Doctrine:** type names `crypto_<network>_<snake_class>`; type classes flat, prefixed with their namespace segment
  (`Orm\BitcoinAddressType`, `Orm\XrpClassicAddressType`); `columnLength()` returns the class's `MAX_LENGTH`, the test
  samples carry the length as a literal.
- **Out of this plan:** building addresses from keys or hashes (no `fromWitnessProgram()`, no `toXAddress()`), EIP-1191,
  Litecoin MWEB, Bitcoin Cash legacy base58, the other spec "Left out" networks, a `PayoutDestination` composite, the
  showcase use (after the bundle minors).

## Review Focus

1. Shared encodings are never picked: `3CNHUhP3uyB9EUtRLsmvFUmvGdjGdkTxJw` (P2SH version 5) is accepted by
   `Bitcoin\Address` and `Litecoin\Address`, `candidates()` returns `[Bitcoin, Litecoin]`; `mrCDrCybB6J1vRfbwM5hemdJz73FwDBC8r`
   (version 111) returns `[BitcoinTestnet, BitcoinRegtest, LitecoinTestnet, LitecoinRegtest]`; `parse(…, Network::Tron)`
   of either is refused `Tron address has an invalid format.`; `parse(tb1q…, BitcoinRegtest)` is refused `Crypto
   address belongs to another network.`
2. EVM case: `0xde709f2102306220921060314715629080e2fb77` (all lower) is accepted and stored in EIP-55 form,
   `hasValidCheckDigit()` on that input is null; `0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAeD` (one letter flipped) is
   refused `EVM address has a wrong checksum.`; an address of digits only is null too; an RSK-checksummed address is
   refused unless lower-cased (ruling 2).
3. Future witness versions are accepted: `BC1SW50QGDZ25J` (v16, 2 bytes) and `bc1zw508d6qejxtdg4y5r3zarvaryvaxxpcs`
   (v2) are `ScriptType::WitnessUnknown`; `bc1p…h2y7hd` (bech32 on v1) is `WRONG_CHECKSUM`; witness v17 is
   `INVALID_FORMAT`.
4. CashAddr never refuses an unknown type: type 2 (`bitcoincash:zpm2qsznhks23z7629mms6s4cwef74vcwvrqekrq9w`) and
   type 15 (`bchtest:0pm2qsznhks23z7629mms6s4cwef74vcwvzz3gtqf7`) are accepted; the reserved bit
   (`bitcoincash:spm2…4glwxl5g`) and a size mismatch (`bitcoincash:q9m2…tn0d2s8a`) are refused; the spec's
   checksum-only vector `bitcoincash:qpzry9x8gf2tvdw0s3jn54khce6mua7lcw20ayyn` is refused (`INVALID_FORMAT`, 130 bits);
   a prefix-less payload is refused by `from()` and accepted by `fromPayload()` with a named network.
5. Pasted input: `" \tBC1QW508D6QEJXTDG4Y5R3ZARVARY0C5XW7KV8F3T4\n"` is stored lower-case; an inner space and a NUL
   are refused; TON standard base64 `Ef/lZ1T4…+/uY3zXDvq` is stored `Ef_lZ1T4…-_uY3zXDvq`; Tron hex in lower case is
   accepted and stored as the docs' `T…` form.

---

### Task 0: Primary sources and the decision table

**Files:** `vo-crypto/` (`git init -b main`, nothing else yet), `vo-crypto/docs/sources/CRYPTO.md`.

**Interfaces:** Produces the **Decision table** at the top of `CRYPTO.md`: one row per class (class, E/R/F, section
link, read time UTC), as `EINVOICING.md` has it, and the **Test vectors** appendix later tasks copy from. Later tasks
read their branch from the table; none re-opens a decision.

- [ ] Header as `EINVOICING.md` (rule, branch words E/R/F, status words reached / archive / not confirmed /
  unreachable, the research's read window 2026-12-04 11:25Z–11:29Z UTC plus this task's own re-read window, text only,
  nothing executed) and the six controller rulings of the spec, verbatim.
- [ ] Decision table, fixed by the spec: E `Bitcoin\Address`, `Litecoin\Address`, `BitcoinCash\CashAddress` (type bits
  F), `Tron\Address`, `Xrp\ClassicAddress`, `Xrp\XAddress` (TAG_64 accepted); E for mixed case `Evm\Address`
  (all-lower / all-upper accepted, static `hasValidCheckDigit()` null); E user-friendly / F raw `Ton\Address`; F
  `Solana\Address`, `Xrp\DestinationTag`; and the rows `Network`, `AddressParser` ("—").
- [ ] One section per research row, moving its quotes, URL, version / commit / date, licence and status: BIP-13,
  Bitcoin Core `chainparams.cpp` + `base58.cpp`, BIP-173, BIP-350, Litecoin Core `chainparams.cpp` (re-read
  `CRegTestParams` and record its base58 versions; this plan assumes they equal the test network's 111/196/58 — if not,
  Task 3 follows the file), CashAddr spec v1.0, ERC-55, ERC-1191 (left out, why), TRON docs (encoding, account), Solana
  docs (wallets, accounts, PDA), xrpl.org addresses + base58 encodings (with ruling 4's prose slip), XLS-5 (re-read the
  flag rules: whether TAG_32 requires the upper four tag bytes to be zero; this plan refuses non-zero upper bytes for
  TAG_32 — record the quote that allows it, or flip Task 7 to accept and say so), TEP-2, docs.ton.org formats (and the
  CRC16 variant pinned by vectors: poly 0x1021, init 0x0000).
- [ ] **Storage bounds** subsection: the rulings of *Decisions* with the arithmetic (base58 length of 0x00 + 24 bytes;
  35 bytes → 47; bech32 v16 + 40 bytes with a four-letter HRP → 76; CashAddr 520 bits → 104 + 8 + 12).
- [ ] **Test vectors** appendix, copied verbatim from the sources (not from the research summary): BIP-350 "Valid
  Bech32", "Valid Bech32m", "Invalid Bech32", "Invalid Bech32m" strings with their stated reasons; BIP-350 "Valid
  segwit addresses" with scriptPubKeys and "Invalid segwit addresses" with reasons; ERC-55's eight addresses; CashAddr
  checksum-only examples, the legacy ↔ CashAddr table and the 160–512-bit payload table; the TRON docs pairs; the Solana
  example; the xrpl.org addresses; all XLS-5 rows (mainnet and testnet: classic, tag, X-address); TEP-2 and
  docs.ton.org address pairs. Licence line per block (BIP-173/350 BSD-2-Clause, ERC-55 CC0, XLS-5 MIT; the CashAddr
  spec, TRON docs and TEP-2 state none: the vectors are quoted facts, used only in export-ignored tests).
- [ ] "Format only" and "Left out" lists with reasons (spec "Left out", MWEB `ltcmweb1…` refused as an unread format,
  Solana on-curve check not done because PDAs are off-curve).
- [ ] Commit `docs: crypto address sources and decisions`.

### Task 1: Scaffold both repositories, `Network` and `Address`

**Files:**
- `vo-crypto/`: tool configs (Global Constraints), `composer.json`, `composer-ci.json`, `composer-local.json`,
  `deptrac.yaml`, `.editorconfig`, `.gitattributes`, `LICENSE`, `phpstan-baseline.neon`, `SECURITY.md`,
  `.github/workflows/checks.yml`, `CLAUDE.md` (stub), `src/Exception/InvalidCryptoAddressException.php`,
  `src/Internal/{Reason,Input,Rules,Slice}.php`, `src/Network.php`, `src/Address.php`,
  `tests/Unit/CryptoContractTest.php`, `tests/Unit/ApiAbsenceTest.php`, `tests/Unit/NetworkTest.php`,
  `tests/Unit/Internal/{InputTest,RulesTest,SliceTest}.php`, `tests/Integration/.gitkeep` (committed:
  `phpunit.xml.dist` names the directory);
- `vo-crypto-doctrine/` (`git init -b main`): the same set from `vo-einvoicing-doctrine` (with
  `tools/check-autoload-isolation.php`, its `deptrac.yaml`, its workflow with the MongoDB service), empty registrars
  `src/{Orm,Odm}/TypeRegistrar.php`, `tests/Integration/.gitkeep` until Task 11 adds the round trips.

**Interfaces:** Produces:
- `Input::trim(string $value): string` (space, tab, CR, LF at both ends only). No `compact()`.
- `Rules::fail(non-empty-string $type, non-empty-string $reason): InvalidCryptoAddressException`;
- `Slice::of(string $value, int $offset, ?int $length = null): non-empty-string` (`\LogicException` on empty);
- `enum Network: string` with, in this order: `Bitcoin = 'bitcoin'`, `BitcoinTestnet = 'bitcoin-testnet'`,
  `BitcoinRegtest = 'bitcoin-regtest'`, `Litecoin = 'litecoin'`, `LitecoinTestnet = 'litecoin-testnet'`,
  `LitecoinRegtest = 'litecoin-regtest'`, `BitcoinCash = 'bitcoin-cash'`, `BitcoinCashTestnet =
  'bitcoin-cash-testnet'`, `BitcoinCashRegtest = 'bitcoin-cash-regtest'`, `Evm = 'evm'`, `Tron = 'tron'`,
  `Solana = 'solana'`, `Xrp = 'xrp'`, `XrpTestnet = 'xrp-testnet'`, `Ton = 'ton'`, `TonTestnet = 'ton-testnet'`.
  Docblock: `Evm` is every EVM chain (an address carries no chain id); `Tron` covers Mainnet, Shasta and Nile (one
  prefix); `*Testnet` of Bitcoin and Litecoin covers testnet, testnet4 and signet.
- `interface Address extends StringConvertible, ValueObject` (vo-base contracts) with `network(): Network` and
  `usableOn(Network $network): bool`. `usableOn()` table (each class implements its row):
  base58 main version → own mainnet only; base58 test version → `*Testnet`, `*Regtest`; HRP / CashAddr prefix → exactly
  its network; EVM → `Evm`; Tron → `Tron`; Solana → `Solana`; XRP classic → `Xrp`, `XrpTestnet`; X-address → its own;
  TON testnet-only flag → `TonTestnet`; other TON user-friendly and raw → `Ton`, `TonTestnet`.
- `CryptoContractTest::rows()` (private static): `array<class-string<AbstractStringValueObject>, array{non-empty-string,
  list<non-empty-string>}>` = class ⇒ [longest accepted sample, refused samples, one per reason the class can give];
  later tasks add their rows. Plus `testAddressClassesImplementTheInterface` (every row's class except
  `Xrp\DestinationTag` implements `Address`). `ApiAbsenceTest::absent()`: rows `[class, method]`; later tasks add theirs.

- [ ] Copy the tool configs from the templates (not from a sibling); run the `templates` job's compare script locally:
  no output, exit 0. `composer*.json` as vo-einvoicing's with this name, `ext-bcmath`, description ("Value objects for
  cryptocurrency wallet addresses: Bitcoin, Litecoin, Bitcoin Cash CashAddr, EVM (EIP-55), Tron, Solana, XRP and TON,
  each checked with its network's own checksum."), keywords (`value-object`, `crypto`, `cryptocurrency`,
  `wallet-address`, `bitcoin`, `litecoin`, `bitcoin-cash`, `ethereum`, `evm`, `eip-55`, `tron`, `solana`, `xrp`, `ton`,
  `bech32`, `ddd`). `.gitattributes` from vo-einvoicing. `SECURITY.md`: "No version is released yet; `main` is
  supported until 1.0." `checks.yml`: vo-einvoicing's with `EXTENSIONS` per Global Constraints, bundle-standard
  `ref: v4.2.0`, cron `'59 4 * * 1'` (bridge `'2 5 * * 1'`, vo-einvoicing-doctrine's workflow).
- [ ] Tests: `InputTest::testTrimDropsOnlySpaceTabCrLf`: `Input::trim(" \t bc1q \r\n")` is `'bc1q'`;
  `testTrimKeepsNulAndVerticalTab`: `Input::trim("\0x\x0B")` is `"\0x\x0B"`; `testTrimKeepsInnerSpaces`:
  `Input::trim(' a b ')` is `'a b'`. `RulesTest`: message `'X has an invalid format.'`, and `Reason::WRONG_NETWORK`
  gives `'X belongs to another network.'`. `SliceTest`: `Slice::of('ab', 1)` is `'b'`, `Slice::of('ab', 2)` throws
  `\LogicException`. `NetworkTest`: 16 cases, values unique, `Network::from('bitcoin-cash')` is `BitcoinCash`, the case
  order above (the parser's `candidates()` relies on it). `CryptoContractTest` (vo-einvoicing's `EInvoicingContractTest`
  with the class and exception renamed, plus the interface test): the exception is final and extends the vo-base base;
  row tests skip on an empty `rows()`. `ApiAbsenceTest` with an empty provider row that skips likewise.
- [ ] Gates in both repositories (the bridge's contract tests come in Task 11); commit `chore: scaffold` in each.

### Task 2: Internal encodings and checksums

**Files:** `src/Internal/{Base58,Base58Check,Bech32,Bech32Variant,Bech32Data,BitGroups,Keccak256,Crc16Xmodem,
CashAddrPolymod}.php`, `tests/Unit/Internal/<Class>Test.php` for each class with behaviour.

**Interfaces:** Produces (all `@internal`, `final`, private constructor unless a value class):
- `Base58`: `const string BITCOIN = '123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz'`, `const string XRP =
  'rpshnaf39wBUDNEGHJKLM4PQRST7VWXYZ2bcdeCg65jkm8oFqi1tuvAxyz'`; `encode(string $bytes, string $alphabet): string`
  (`''` for `''`); `decode(string $text, string $alphabet): ?string` (null for `''` or a character outside the
  alphabet). Leading zero bytes ↔ leading first-alphabet characters; the big number through bcmath (`bcmul`, `bcadd`,
  `bcdivmod` by `'58'` / `'256'`), no GMP.
- `Base58Check`: `encode(string $payload, string $alphabet): string` (payload + first 4 bytes of double SHA-256);
  `decode(string $text, string $alphabet): ?string` (all decoded bytes, null when `Base58::decode()` is null or fewer
  than 5 bytes); `isValid(string $raw): bool` (last 4 bytes equal the first 4 of `sha256(sha256(payload))`, via
  `hash('sha256', …, true)`).
- `enum Bech32Variant: int { case Bech32 = 1; case Bech32m = 0x2bc830a3; }` (BIP-350's constants).
- `final readonly class Bech32Data { public function __construct(public string $hrp, public array $data, public
  ?Bech32Variant $variant) }` — `@param list<int<0, 31>> $data` without the six checksum values; `$hrp` lower-case;
  `$variant` null when the checksum matches neither constant.
- `Bech32::decode(string $value, int $limit = 90): ?Bech32Data`: null when longer than `$limit`, a character outside
  33–126, mixed case, no `1`, empty HRP, fewer than 6 characters after the last `1`, or a data character outside
  `qpzry9x8gf2tvdw0s3jn54khce6mua7l`. `Bech32::encode(string $hrp, list<int<0, 31>> $data, Bech32Variant $variant):
  string`. Polymod with BIP-173's generator `[0x3b6a57b2, 0x26508e6d, 0x1ea119fa, 0x3d4233dd, 0x2a1462b3]` (fits a PHP
  int).
- `BitGroups::regroup(list<int> $values, int $from, int $to, bool $pad): ?list<int>` (BIP-173 `convertbits`: null for
  a value out of range, or without `$pad` a leftover of `$from` or more bits or non-zero leftover bits).
- `Keccak256::hash(string $bytes): string` (32 raw bytes). Keccak-f[1600], rate 136 bytes, padding `0x01 … 0x80`
  (not SHA-3's `0x06`). Lanes are PHP ints holding the 64-bit pattern; read with `unpack('P', …)`, written with
  `pack('P', …)`; the round constants as hex strings converted once with `\unpack('J', \hex2bin(…))[1]` (a literal above
  `PHP_INT_MAX` becomes a float); rotation by `0 < n < 64`: `($x << $n) | (($x >> (64 - $n)) & ((1 << $n) - 1))`,
  rotation by 0 is identity.
- `Crc16Xmodem::compute(string $bytes): int` (poly `0x1021`, init `0x0000`, MSB first, no reflection, no final XOR).
- `CashAddrPolymod::isValid(string $prefix, list<int<0, 31>> $dataWithChecksum): bool` (the spec's `PolyMod` over the
  lower 5 bits of each prefix character, a 0, then the data; generators `0x98f2bc8e61`, `0x79b76d99e2`,
  `0xf33e5fb3c4`, `0xae2eabe2a8`, `0x1e4f43e470`; valid when the result XOR 1 is 0; 40-bit state fits a PHP int).

- [ ] Tests, sources' vectors first:
  - `Base58Test`: `Base58Check::decode('1BpEi6DfDAUFd7GtittLSdBeYJvcoaVggu', Base58::BITCOIN)` starts with hex
    `0076a04053bda0a88bda5177b86a15c3b29f559873` and `isValid()` is true (CashAddr legacy table); `Base58::encode(
    str_repeat("\0", 32), BITCOIN)` is `str_repeat('1', 32)`; `encode(str_repeat("\xFF", 32), BITCOIN)` is
    `JEKNVnkbo3jma5nREBBJCDoXFVeKkD56V3xKrvRmWxFG` *(derived)*; `Base58Check::decode('rrrrrrrrrrrrrrrrrrrrrhoLvTp',
    Base58::XRP)` is 21 zero bytes plus a valid checksum (xrpl.org); `decode('0OIl', BITCOIN)` null; `decode('', …)`
    null; round trip `encode(decode(x)) === x` for every vector; `Base58Check::encode(hex2bin('418840e6c55b9ada326d211d818c34a994aeced808'),
    BITCOIN)` is `TNPeeaaFB7K9cmo4uQpcU32zGK8G1NYqeL` (TRON docs); `isValid()` of a 4-byte string false.
  - `Bech32Test`: every BIP-350 "Valid Bech32" string decodes with `variant` `Bech32` and every "Valid Bech32m" string
    with `Bech32m` (data provider from the Task 0 appendix; the 90-character `an83characterlong…` ones included); each
    "Invalid" string with reason "invalid checksum" (and `M1VUXWEZ`, checksum over the upper-case HRP) decodes with
    `variant` null; every other invalid string (HRP character out of range, overall max length exceeded, no separator,
    empty HRP, invalid data character, too short checksum, mixed case) decodes to null; `encode()` reproduces every
    valid string in lower case; `decode('A1LQFN3A', 7)` is null and `decode('A1LQFN3A', 8)` is not.
  - `BitGroupsTest`: `regroup([0xFF], 8, 5, true)` is `[31, 28]`; `regroup([31, 28], 5, 8, false)` is `[255]`;
    `regroup([31, 29], 5, 8, false)` null (non-zero padding); `regroup([32], 5, 8, true)` null.
  - `Keccak256Test`: `bin2hex(hash(''))` `c5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470`;
    `hash('abc')` `4e03657aea45a94fc7d47ba826c8d667c0d1e6e33a64a036ec44f58fa12d6c45`; block edges *(derived)*:
    135 × `a` `34367dc248bbd832f4e3e69dfaac2f92638bd0bbd18f2912ba4ef454919cf446`, 136 × `a`
    `a6c4d403279fe3e0af03729caada8374b5ca54d8065329a3ebcaeb4b60aa386e`, 137 × `a`
    `d869f639c7046b4929fc92a4d988a8b22c55fbadb802c0c66ebcd484f1915f39`; `hash('')` differs from `hash('sha3-256', '',
    true)` (the 0x06 / 0x01 trap).
  - `Crc16XmodemTest`: `compute('123456789')` `0x31C3`; `compute('')` `0`; the first 34 bytes of TEP-2's
    `Ef_lZ1T4NCb2mwkme9h2rJfESCE0W34ma9lWp7-_uY3zXDvq` (base64url-decoded) give its last two bytes big-endian.
  - `CashAddrPolymodTest`: the spec's checksum-only examples (`prefix:x64nx6hz`, `p:gpf8m4h7`,
    `bitcoincash:qpzry9x8gf2tvdw0s3jn54khce6mua7lcw20ayyn`, `bchtest:testnetaddress4d6njnut`,
    `bchreg:555555555555555555555555555555555555555555555udxmlmrz`) are valid; each with its last character replaced by
    another charset character is not.
- [ ] Implement; gates; commit `feat: base58, bech32, Keccak-256, CRC16 and CashAddr checksum internals`.

### Task 3: Bitcoin and Litecoin

**Files:** `src/ScriptType.php`, `src/Internal/{UtxoChain,UtxoDecoded,UtxoDecoder}.php`, `src/Bitcoin/Address.php`,
`src/Litecoin/Address.php`, tests, contract and absence rows.

**Interfaces:**
- Consumes Task 2's `Base58`, `Base58Check`, `Bech32`, `BitGroups`; Task 1's `Network`, `Address`, `Input`, `Rules`.
- `enum ScriptType: string { P2pkh = 'p2pkh'; P2sh = 'p2sh'; P2wpkh = 'p2wpkh'; P2wsh = 'p2wsh'; P2tr = 'p2tr';
  WitnessUnknown = 'witness_unknown'; }` (v0 + 20 bytes P2WPKH, v0 + 32 P2WSH, v1 + 32 P2TR, any other witness program
  WitnessUnknown).
- `enum UtxoChain { case Bitcoin; case Litecoin; }` (`@internal`) carrying the tables of ruling 1:
  Bitcoin: main P2PKH 0, P2SH 5, HRP `bc`; test P2PKH 111, P2SH 196, HRP `tb`; regtest HRP `bcrt` (base58 as test).
  Litecoin: main P2PKH 48, P2SH 50 and 5, HRP `ltc`; test P2PKH 111, P2SH 196 and 58, HRP `tltc`; regtest HRP `rltc`
  (base58 per Task 0's `CRegTestParams` record).
- `final readonly class UtxoDecoded` (`@internal`): `string $canonical`, `Network $network`, `list<Network> $usableOn`,
  `ScriptType $scriptType`, `?int $witnessVersion`, `string $program` (raw: the 20-byte hash for base58).
- `UtxoDecoder::decode(string $value, UtxoChain $chain, non-empty-string $type): UtxoDecoded`, throwing
  `Rules::fail($type, …)`. After `Input::trim()`: a value containing `1` whose lower-cased part before the last `1` is
  one of the chain's HRPs is read as bech32 (`Bech32::decode($v, 90)` null → `INVALID_FORMAT`; variant null →
  `WRONG_CHECKSUM`; data empty, witness version > 16, `regroup(…, 5, 8, false)` null, program outside 2–40 bytes, v0
  program not 20 or 32 → `INVALID_FORMAT`; v0 with Bech32m or v1+ with Bech32 → `WRONG_CHECKSUM`; canonical lower);
  otherwise base58 (`Base58Check::decode()` null or not 25 bytes or unknown version → `INVALID_FORMAT`; checksum →
  `WRONG_CHECKSUM`; canonical as given). An unlisted HRP such as `ltcmweb` or `tc` is `INVALID_FORMAT`.
- `Bitcoin\Address` (type `Bitcoin address`; E) and `Litecoin\Address` (type `Litecoin address`; E), both `final`,
  extend `AbstractStringValueObject`, implement `Crypto\Address`; `MAX_LENGTH = 76`; `parse()` returns
  `UtxoDecoder::decode(…)->canonical`; `network(): Network`; `usableOn(Network $network): bool`; `type(): ScriptType`;
  `witnessVersion(): ?int` (null for base58); `scriptPubKey(): non-empty-string` (lower hex: P2PKH
  `76a914<hash>88ac`, P2SH `a914<hash>87`, witness `<00 or 50+v><program length><program>`, BIP-350's notation).
  Accessors decode `$this->value` again (no cached state; serialization keeps only the value).

- [ ] Tests (`Bitcoin\AddressTest`, BIP-350 first): every "Valid segwit address" of the appendix is accepted, stored
  lower-case and has the BIP's `scriptPubKey()`; `type()` of `BC1QW508D6QEJXTDG4Y5R3ZARVARY0C5XW7KV8F3T4` P2wpkh,
  `tb1qrp33g0q5c5txsp9arysrx4k6zdkfs4nce4xj0gdcccefvpysxf3q0sl5k7` P2wsh with `network()` BitcoinTestnet,
  `bc1p0xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vqzk5jj0` P2tr with `witnessVersion()` 1; Review Focus 3;
  every "Invalid segwit address" refused with the reason its BIP reason maps to (`tc1p…5zuyut` invalid HRP → format;
  `bc1p…h2y7hd`, `tb1z…glt7rf`, `BC1S…54WELL`, `bc1qw508…kemeawh`, `tb1q0xlx…24jc47` → checksum;
  `bc1p38j9…l3jow4`, `BC130XLX…7ZWS8R`, `bc1pw5dgrnzv`, the 41-byte program, `BC1QR508D6QEJXTDG4Y5R3ZARVARYV98GJ9P`,
  mixed case `tb1p…47Zagq`, padding `bc1p…v07qwwzcrf` and `tb1p…vpggkg4j`, empty data `bc1gmk9yu` → format).
  Base58: `1BpEi6DfDAUFd7GtittLSdBeYJvcoaVggu` P2pkh Bitcoin (CashAddr table), `3CWFddi6m4ndiGyKqzYvsFYagqDLPVMTzC`
  P2sh with `scriptPubKey()` `a91476a04053bda0a88bda5177b86a15c3b29f55987387`, `1BgGZ9tcN4rm9KBzDn7KprQz87SZ26SAMH`
  (BIP-173 hash `751e76e8…3bd6`, version 0, *derived*); `mrCDrCybB6J1vRfbwM5hemdJz73FwDBC8r` network BitcoinTestnet,
  `usableOn(BitcoinRegtest)` true, `usableOn(Bitcoin)` false; `bcrt1qw508d6qejxtdg4y5r3zarvary0c5xw7kygt080`
  *(derived)* network BitcoinRegtest, `usableOn(BitcoinTestnet)` false; the last character of
  `1BpEi6DfDAUFd7GtittLSdBeYJvcoaVggu` changed → `WRONG_CHECKSUM`; a Tron address (version 0x41) → `INVALID_FORMAT`;
  Review Focus 5; `ltc1qw508d6qejxtdg4y5r3zarvary0c5xw7kgmn4n9` refused (Litecoin HRP).
- [ ] `Litecoin\AddressTest` (Litecoin Core tables; no official vectors, all *(derived)* from the BIP-173 hash
  `751e76e8199196d454941c45d1b3a323f1433bd6` and BIP-350's `79be667e…1798` program):
  `LVuDpNCSSj6pQ7t9Pv6d6sUkLKoqDEVUnJ` (48) P2pkh Litecoin; `MJaRnao1s62a2zAKSkmG582KbLKianqb7v` (50) and
  `3CNHUhP3uyB9EUtRLsmvFUmvGdjGdkTxJw` (5) P2sh Litecoin; `QXHFfTBKYXjaaTH1e7Rox8CcdNPGHVhM59` (58) and
  `2N3vVYSK5XRgVSGWy21PnsRmBUywSQNdCsf` (196) P2sh LitecoinTestnet; `ltc1qw508d6qejxtdg4y5r3zarvary0c5xw7kgmn4n9`
  P2wpkh; `ltc1p0xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vqpj6zg2` P2tr;
  `tltc1qw508d6qejxtdg4y5r3zarvary0c5xw7klfsuq0` LitecoinTestnet; `rltc1qw508d6qejxtdg4y5r3zarvary0c5xw7k693xs3`
  LitecoinRegtest; `ltc1qw508d6qejxtdg4y5r3zarvary0c5xw7ka8rek8` (Bech32m on v0) → `WRONG_CHECKSUM`; a `ltcmweb1…`
  string and `bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4` → `INVALID_FORMAT`.
- [ ] Contract rows: `Bitcoin\Address` [`'bcrt1sw508d6qejxtdg4y5r3zarvary0c5xw7kw508d6qejxtdg4y5r3zarvary0c5xw7kx3uwjn'`,
  [`'bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kemeawh'`, `'bc1pw5dgrnzv'`]]; `Litecoin\Address`
  [`'rltc1sw508d6qejxtdg4y5r3zarvary0c5xw7kw508d6qejxtdg4y5r3zarvary0c5xw7ket477x'`,
  [`'ltc1qw508d6qejxtdg4y5r3zarvary0c5xw7ka8rek8'`, `'bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4'`]] (both 76-character
  samples *derived*: v16, 40-byte program). Absence: both have no `hasValidCheckDigit`, `masked`, `fromWitnessProgram`.
- [ ] Implement; gates; commit `feat: Bitcoin and Litecoin addresses`.

### Task 4: Bitcoin Cash CashAddr

**Files:** `src/BitcoinCash/CashAddress.php`, tests, contract and absence rows.

**Interfaces:** Consumes `CashAddrPolymod`, `BitGroups`. `CashAddress` (type `Bitcoin Cash address`; E; type bits F),
implements `Address`; `MAX_LENGTH = 124`; prefixes `bitcoincash` → BitcoinCash, `bchtest` → BitcoinCashTestnet,
`bchreg` → BitcoinCashRegtest. `parse()`: `Input::trim()`; mixed case → `INVALID_FORMAT`; lower-case; split on the
last `:`; prefix not listed, payload empty or outside the charset → `INVALID_FORMAT`; polymod → `WRONG_CHECKSUM`;
`regroup(payload without its 8 checksum characters, 5, 8, false)` null, version byte bit 7 set, or hash length not
the size bits' (0 → 20, 1 → 24, 2 → 28, 3 → 32, 4 → 40, 5 → 48, 6 → 56, 7 → 64 bytes) → `INVALID_FORMAT`; stored
`<prefix>:<payload>` lower-case. A value without `:` → `INVALID_FORMAT` (the checksum covers the prefix).
- `fromPayload(string $payload, Network $network): self`: `Input::trim()`, an all-upper payload lowered, then
  `from(<prefix of $network>:<payload>)`; a non-Bitcoin-Cash network → `Rules::fail('Bitcoin Cash address',
  Reason::WRONG_NETWORK)`.
- `network(): Network`; `usableOn(Network $n): bool` (`$n === network()`); `prefix(): non-empty-string`;
  `type(): int<0, 15>` (raw type bits, never refused; docblock: 0 P2PKH, 1 P2SH in the spec, 2 / 3 used by later
  upgrades and accepted); `hash(): non-empty-string` (lower hex).

- [ ] Tests (spec tables first): every legacy ↔ CashAddr row's CashAddr form is accepted (`bitcoincash:qpm2qsznhks23z7629mms6s4cwef74vcwvy22gdx6a`
  type 0, hash `76a04053bda0a88bda5177b86a15c3b29f559873`; `bitcoincash:ppm2qsznhks23z7629mms6s4cwef74vcwvn0h829pq` type 1);
  every row of the 160–512-bit payload table accepted with the table's type and hash, its upper-case form stored lower;
  Review Focus 4 (`bitcoincash:spm2qsznhks23z7629mms6s4cwef74vcwv4glwxl5g` reserved bit, `bitcoincash:q9m2qsznhks23z7629mms6s4cwef74vcwvtn0d2s8a`
  size bits 1 for 20 bytes, `bchtest:0pm2qsznhks23z7629mms6s4cwef74vcwvzz3gtqf7` type 15, all *derived*);
  `bchtest:qpm2qsznhks23z7629mms6s4cwef74vcwvqcw003ap` network BitcoinCashTestnet, `bchreg:ppm2qsznhks23z7629mms6s4cwef74vcwvdp9ptp96`
  BitcoinCashRegtest *(derived)*; mixed case `bitcoincash:Qpm2…` refused; `prefix:x64nx6hz` (valid checksum, unknown
  prefix) refused `INVALID_FORMAT`; `fromPayload(' QPM2QSZNHKS23Z7629MMS6S4CWEF74VCWVY22GDX6A ', Network::BitcoinCash)`
  equals `from('bitcoincash:qpm2…gdx6a')`; the same payload with `BitcoinCashTestnet` → `WRONG_CHECKSUM`; with
  `Network::Bitcoin` → `WRONG_NETWORK`.
- [ ] Contract row [`'bitcoincash:qa63uahgrxged4z5jswyt5dn5v3lzsem6e63uahgrxged4z5jswyt5dn5v3lzsem6e63uahgrxged4z5jswyt5dn5v3lzsem6e63uahgym6egm8z'`
  (124, type 0, 64-byte hash, *derived*), [`'bchtest:qpm2qsznhks23z7629mms6s4cwef74vcwvqcw003aq'`, `'bchtest:qpm2'`]]
  (refused samples use `bchtest`: `bitcoincash` shares `itcoin` with the message). Absence: no `hasValidCheckDigit`,
  `masked`, `fromLegacy`.
- [ ] Implement; gates; commit `feat: Bitcoin Cash CashAddr address`.

### Task 5: EVM address

**Files:** `src/Evm/Address.php`, tests, contract and absence rows.

**Interfaces:** Consumes `Keccak256`. `Evm\Address` (type `EVM address`; E for mixed case), implements `Address`;
`MAX_LENGTH = 42`; `parse()`: `Input::trim()`, `\A0x[0-9a-fA-F]{40}\z` else `INVALID_FORMAT` (`0X`, no prefix, 41 or 43
hex refused); mixed-case letters must equal the EIP-55 form else `WRONG_CHECKSUM`; stored EIP-55 form (`0x` + each
letter upper-case when the matching nibble of `Keccak256::hash(lower-case hex without 0x)` is ≥ 8).
`static hasValidCheckDigit(string $input): ?bool` (Decisions); `network()` `Evm`; `usableOn()` `Evm` only;
`toLowerCase(): non-empty-string` (the all-lower form other tools expect).

- [ ] Tests (ERC-55's test cases): the four "Normal" vectors `0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed`,
  `0xfB6916095ca1df60bB79Ce92cE3Ea74c37c5d359`, `0xdbF03B407c01E7cD3CBea99509d93f8DDDC8C6FB`,
  `0xD1220A0cf47c7B9Be7A2E6BA89F429762e7b9aDb` accepted unchanged, `hasValidCheckDigit()` true; each lower-cased
  is stored as the vector; the "All caps" `0x52908400098527886E0F7030069857D2E4169EE7`,
  `0x8617E340B3D01FA5F11F306F4090FD50E238070D` and "All Lower" `0xde709f2102306220921060314715629080e2fb77`,
  `0x27b1fdb04752bbc536007a920d24acb045561c26` accepted, `hasValidCheckDigit()` null, stored in their EIP-55 form
  (equal to `from()` of that form); Review Focus 2; `0x` + 40 digits accepted with report null;
  `hasValidCheckDigit('0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAeD')` false; `hasValidCheckDigit('0x12')` throws;
  `from('5aaeb6053f3e94c9b9a09f33669435e7ef1beaed')` and `from('0X5aaeb…')` refused; `toLowerCase()` of a normal vector.
- [ ] Contract row [`'0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed'`, [`'0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAeD'`,
  `'0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAe'`]]. Absence: no `masked`, `fromStringIgnoringChecksum`,
  `hasValidChainChecksum` (ruling 2).
- [ ] Implement; gates; commit `feat: EVM address with EIP-55 checksum`.

### Task 6: Tron and Solana

**Files:** `src/Tron/Address.php`, `src/Solana/Address.php`, tests, contract and absence rows.

**Interfaces:**
- `Tron\Address` (type `Tron address`; E), implements `Address`; `MAX_LENGTH = 34`; `parse()`: `Input::trim()`; a value
  matching `\A41[0-9a-fA-F]{40}\z` is the hex form (no checksum; converted with `Base58Check::encode()`); otherwise
  `Base58Check::decode(…, Base58::BITCOIN)`: null, not 25 bytes or first byte not `0x41` (0xa0 included, ruling 3) →
  `INVALID_FORMAT`; checksum → `WRONG_CHECKSUM`; stored base58. `toHex(): non-empty-string` (`41` + 40 upper-case hex,
  as the docs print it); `network()` `Tron`; `usableOn()` `Tron` only.
- `Solana\Address` (type `Solana address`; F), implements `Address`; `MAX_LENGTH = 44`; `parse()`: `Input::trim()`,
  `Base58::decode(…, BITCOIN)` must give exactly 32 bytes and `Base58::encode()` of them must equal the input, else
  `INVALID_FORMAT`; no checksum, no curve check (docblock: PDAs are off-curve and valid). `toHex(): non-empty-string`
  (64 lower hex); `network()` `Solana`; `usableOn()` `Solana` only.

- [ ] Tests (TRON docs first): `TNPeeaaFB7K9cmo4uQpcU32zGK8G1NYqeL` `toHex()` `418840E6C55B9ADA326D211D818C34A994AECED808`;
  `from('418840e6c55b9ada326d211d818c34a994aeced808')` equals it; `TJRabPrwbZy45sbavfcjinPJC18kjpRTv8` `toHex()`
  `415CBDD86A2FA8DC4BDDD8A8F69DBA48572EEC07FB`; the docs' `TDp4x8kC…og3L` example (full string from the appendix)
  accepted; `TNPeeaaFB7K9cmo4uQpcU32zGK8G1NYqeM` → `WRONG_CHECKSUM`; `27bVxBttcdFLPJx3JEGTtXwtj4Ebsa9kDKB` (prefix 0xa0,
  valid checksum, *derived*) and `a08840e6c55b9ada326d211d818c34a994aeced808` → `INVALID_FORMAT`; `0x41…` and
  `1BpEi6DfDAUFd7GtittLSdBeYJvcoaVggu` refused. Solana: the docs' `DxQ6RYwhfmX66AQCf3B8aL4P9EivuXnf8HQBkFZwZZFJ`
  accepted; `11111111111111111111111111111111` (32 zero bytes, the System Program) accepted, `toHex()` 64 zeros;
  `JEKNVnkbo3jma5nREBBJCDoXFVeKkD56V3xKrvRmWxFG` (32 × 0xFF) accepted; a 31-byte and a 33-byte encoding, a string with
  `0`, and a Tron address (25 bytes) refused.
- [ ] Contract rows: `Tron\Address` [`'TNPeeaaFB7K9cmo4uQpcU32zGK8G1NYqeL'`, [`'TNPeeaaFB7K9cmo4uQpcU32zGK8G1NYqeM'`,
  `'27bVxBttcdFLPJx3JEGTtXwtj4Ebsa9kDKB'`]]; `Solana\Address` [`'JEKNVnkbo3jma5nREBBJCDoXFVeKkD56V3xKrvRmWxFG'`,
  [`'TNPeeaaFB7K9cmo4uQpcU32zGK8G1NYqeL'`]]. Absence: neither has `hasValidCheckDigit`, `masked`; Solana has no
  `isOnCurve`.
- [ ] Implement; gates; commit `feat: Tron and Solana addresses`.

### Task 7: XRP classic address, X-address and destination tag

**Files:** `src/Xrp/{ClassicAddress,XAddress,DestinationTag}.php`, tests, contract and absence rows.

**Interfaces:**
- `DestinationTag` (type `XRP destination tag`; F; not an `Address`): `MAX_LENGTH = 10`; `Input::trim()`;
  `\A[0-9]{1,}\z`, leading zeros dropped (`'0'` stays), value ≤ `4294967295` compared as a string of at most 10 digits
  (no int overflow); `fromInt(int $tag): self` (`0`–`4294967295`, else `INVALID_FORMAT`; same canonical form);
  `toInt(): int`.
- `ClassicAddress` (type `XRP classic address`; E), implements `Address`; `MAX_LENGTH = 34`; `Base58Check::decode(…,
  Base58::XRP)`: null, not 25 bytes or first byte not `0x00` → `INVALID_FORMAT`; checksum over prefix + account id
  (ruling 4) → `WRONG_CHECKSUM`; stored as given. `accountId(): non-empty-string` (40 upper-case hex); `network()` `Xrp`;
  `usableOn()` `Xrp`, `XrpTestnet`.
- `XAddress` (type `XRP X-address`; E), implements `Address`; `MAX_LENGTH = 47`; decoded 35 bytes; bytes 0–1 `0x05 0x44`
  (main) or `0x04 0x93` (test), else `INVALID_FORMAT`; checksum → `WRONG_CHECKSUM`; byte 22 flags: `0x00` NO_TAG (bytes
  23–30 all zero), `0x01` TAG_32 (bytes 27–30 zero, per Task 0), `0x02` TAG_64 (reserved, any 8 bytes, accepted); other
  flag values or a broken zero rule → `INVALID_FORMAT`. `classicAddress(): ClassicAddress` (built with
  `Base58Check::encode("\0" . account id, XRP)`); `tag(): ?DestinationTag` (TAG_32: little-endian bytes 23–26; null for
  NO_TAG and TAG_64); `hasReservedTagFlag(): bool` (TAG_64); `isTestnet(): bool`; `network()` `Xrp` / `XrpTestnet`;
  `usableOn()` exactly `network()`.

- [ ] Tests (xrpl.org and XLS-5 first): `rDTXLQ7ZKZVKz33zJbHjgVShjsBnqMBhmN` `accountId()`
  `88A5A57C829F40F25EA83385BBDE6C3D8B4CA082`; `rrrrrrrrrrrrrrrrrrrrrhoLvTp` (ACCOUNT_ZERO) and
  `rHb9CJAWyB4rj91VRWn96DkukG4bwdtyTh` accepted; `rDTXLQ7ZKZVKz33zJbHjgVShjsBnqMBhmM` → `WRONG_CHECKSUM`; the same
  with a final `0` → `INVALID_FORMAT`; `1BpEi6DfDAUFd7GtittLSdBeYJvcoaVggu` refused (Bitcoin alphabet). Every XLS-5 row:
  the X-address is accepted, `classicAddress()` equals the row's classic address, `tag()` the row's tag (or null),
  `isTestnet()` per table (`X7AcgcsBL6XDcUb289X4mJ8djcdyKaB5hJDWMArnXr61cqZ` → `r9cZA1mLK5R5Am25ArfXFmqgNwjZgnfk59`,
  no tag, mainnet); the rows with tag `4294967295` give `toInt()` 4294967295; a TAG_64 X-address built in the test
  with `Base58Check::encode()` (flag `0x02`, tag bytes `0xFF` × 8) is accepted, `hasReservedTagFlag()` true, `tag()`
  null (never-refuse test); flag `0x03` and a NO_TAG with a non-zero tag byte refused `INVALID_FORMAT`;
  `X7AcgcsBL6XDcUb289X4mJ8djcdyKaB5hJDWMArnXr61cqY` → `WRONG_CHECKSUM`. `DestinationTag`: `from('0')`, `from('42')`,
  `from(' 0042 ')` stored `42`, `from('4294967295')` accepted, `'4294967296'`, `'-1'`, `'1.5'`, `''`, `'4 2'` refused;
  `fromInt(42)` equals `from('42')`; `fromInt(-1)` and `fromInt(4294967296)` refused.
- [ ] Contract rows: `ClassicAddress` [`'rQLbzfJH5BT1FS9apRLKV3G8dWEA5njaQi'` (34, account id 0xFF × 20, *derived*),
  [`'rDTXLQ7ZKZVKz33zJbHjgVShjsBnqMBhmM'`, `'rDTXLQ7ZKZVKz33zJbHjgVShjsBnqMBhm0'`]]; `XAddress`
  [`'X7AcgcsBL6XDcUb289X4mJ8djcdyKaB5hJDWMArnXr61cqZ'`, [`'X7AcgcsBL6XDcUb289X4mJ8djcdyKaB5hJDWMArnXr61cqY'`,
  `'r9cZA1mLK5R5Am25ArfXFmqgNwjZgnfk59'`]]; `DestinationTag` [`'4294967295'`, [`'4294967296'`]]. Absence: all three have
  no `hasValidCheckDigit`, `masked`; `DestinationTag` has no `network`.
- [ ] Implement; gates; commit `feat: XRP classic address, X-address and destination tag`.

### Task 8: TON address

**Files:** `src/Ton/Address.php`, tests, contract and absence rows.

**Interfaces:** Consumes `Crc16Xmodem`. `Ton\Address` (type `TON address`; E user-friendly, F raw), implements
`Address`; `MAX_LENGTH = 76`. `parse()` after `Input::trim()`:
- raw `\A(-?[0-9]{1,10}):([0-9a-fA-F]{64})\z`, workchain within −2147483648…2147483647 (else `INVALID_FORMAT`);
  stored `<workchain as a decimal integer>:<lower hex>` (`-0` → `0`, leading zeros dropped);
- user-friendly: exactly 48 characters of `[A-Za-z0-9+/_-]`, `+` → `-` and `/` → `_`, base64url-decoded to 36 bytes;
  flag byte not in {`0x11`, `0x51`, `0x91`, `0xD1`} → `INVALID_FORMAT`; `Crc16Xmodem::compute(first 34 bytes)` not the
  last two bytes big-endian → `WRONG_CHECKSUM`; stored base64url.
- `isRaw(): bool`; `isBounceable(): ?bool` and `isTestnetOnly(): ?bool` (null for raw: no flag exists);
  `workchain(): int` (signed byte for user-friendly); `accountId(): non-empty-string` (64 lower hex); `toRaw():
  non-empty-string`; `network()` `TonTestnet` when testnet-only, else `Ton`; `usableOn()` per Task 1's table. Docblock:
  `equals()` compares stored forms, so a raw and a user-friendly form of one account are not equal; compare `toRaw()`.

- [ ] Tests (TEP-2 and docs.ton.org first): `Ef_lZ1T4NCb2mwkme9h2rJfESCE0W34ma9lWp7-_uY3zXDvq` `toRaw()`
  `-1:e56754f83426f69b09267bd876ac97c44821345b7e266bd956a7bfbfb98df35c`, `workchain()` −1, `isBounceable()` true,
  `isTestnetOnly()` false; the four docs variants of `0:ca6e321c7cce9ecedf0a8ca2492ec8592494aa5fb5ce0387dff96ef6af982a3e`
  (`EQDKbjIcfM6ezt8KjKJJLshZJJSqX7XOA4ff-W72r5gqPrHF` bounceable, `UQDKbjIcfM6ezt8KjKJJLshZJJSqX7XOA4ff-W72r5gqPuwA`
  non-bounceable, `kQDKbjIcfM6ezt8KjKJJLshZJJSqX7XOA4ff-W72r5gqPgpP` bounceable testnet-only with `network()`
  TonTestnet and `usableOn(Ton)` false, `0QDKbjIcfM6ezt8KjKJJLshZJJSqX7XOA4ff-W72r5gqPleK` non-bounceable
  testnet-only), each `toRaw()` the raw form; Review Focus 5 (`Ef/lZ1T4NCb2mwkme9h2rJfESCE0W34ma9lWp7+/uY3zXDvq`);
  `…XDvr` (last character changed) → `WRONG_CHECKSUM`; a 36-byte value with flag `0x12` (built in the test with a valid
  CRC) → `INVALID_FORMAT`; raw `0:CA6E…2A3E` stored lower, `isBounceable()` null, `usableOn(TonTestnet)` true; raw
  `-2147483648:` + 64 hex accepted, `2147483648:` + 64 hex and `0:` + 63 hex refused; 47 and 49 characters refused.
- [ ] Contract row [`'-2147483648:' . str_repeat('a', 64)`, [`'Ef_lZ1T4NCb2mwkme9h2rJfESCE0W34ma9lWp7-_uY3zXDvr'`,
  `'1:xyz'`]]. Absence: no `hasValidCheckDigit`, `masked`, `comment`.
- [ ] Implement; gates; commit `feat: TON address`.

### Task 9: `AddressParser`

**Files:** `src/AddressParser.php`, `tests/Unit/AddressParserTest.php`, absence rows.

**Interfaces:** Consumes every address class of Tasks 3–8. `final class AddressParser` (private constructor):
- `static parse(string $value, Network $network): Address`: Bitcoin* → `Bitcoin\Address::from()`; Litecoin* →
  `Litecoin\Address`; BitcoinCash* → `CashAddress::from()` when the trimmed value contains `:`, else
  `CashAddress::fromPayload($value, $network)`; Evm, Tron, Solana, Ton* → their class; Xrp* → `ClassicAddress` when the
  trimmed value starts with `r`, else `XAddress`. The class's refusal propagates unchanged; an accepted address with
  `usableOn($network)` false → `Rules::fail('Crypto address', Reason::WRONG_NETWORK)`.
- `static candidates(string $value): list<Network>`: every case of `Network::cases()` for which `parse()` does not throw,
  in enum order; catches `InvalidCryptoAddressException` only.

- [ ] Tests: Review Focus 1; `parse('0x5aaeb6053f3e94c9b9a09f33669435e7ef1beaed', Network::Evm)` is an `Evm\Address`
  equal to the EIP-55 vector; `parse('qpm2qsznhks23z7629mms6s4cwef74vcwvy22gdx6a', Network::BitcoinCash)` equals
  `CashAddress::from('bitcoincash:qpm2…gdx6a')`; `parse('bitcoincash:qpm2…gdx6a', Network::BitcoinCashTestnet)` →
  `WRONG_NETWORK`; `parse('X7AcgcsB…cqZ', Network::XrpTestnet)` → `WRONG_NETWORK`, `parse('rDTXLQ7…BhmN',
  Network::XrpTestnet)` accepted; `parse('kQDKbj…gpP', Network::Ton)` → `WRONG_NETWORK`; `candidates()` of
  `0xde709f2102306220921060314715629080e2fb77` `[Evm]`, of `TNPeeaaFB7K9cmo4uQpcU32zGK8G1NYqeL` `[Tron]`, of
  `11111111111111111111111111111111` `[Solana]`, of `EQDKbj…PrHF` `[Ton, TonTestnet]`, of
  `rDTXLQ7ZKZVKz33zJbHjgVShjsBnqMBhmN` `[Xrp, XrpTestnet]`, of `'hello'` `[]`; the parser's `WRONG_NETWORK` message is
  exactly `Crypto address belongs to another network.`
- [ ] Absence rows: `AddressParser` has no `guess`, `detect`, `fromString`, `tryParse`.
- [ ] Implement; gates; commit `feat: AddressParser with explicit network and candidates report`.

### Task 10: Package documentation

**Files:** `vo-crypto/{README.md,CHANGELOG.md,CLAUDE.md}`,
`.claude/docs/{README,architecture,domain-model,integrations,known-issues,conventions}.md` (tracked, as in
vo-einvoicing).

- [ ] `README.md` in vo-einvoicing's order: intro (source rule, scope sentence "format and checksum only", link to
  `CRYPTO.md`); Status ("0.1.0, pre-1.0: a minor may break, each break listed in the CHANGELOG"); Install (Packagist,
  `ext-bcmath`); Usage (typing a payout property as `Evm\Address`, `AddressParser::parse()` with a `Network` from a
  form select, `candidates()` to explain an error, an XRP X-address with its tag); Classes (class, source, E/R/F,
  canonical form, accessors); Networks and `usableOn()` (the Task 1 table); Canonical forms and accepted input (trim
  only, case per encoding, TON url-safe, Tron hex); RSK users lower-case their addresses (ruling 2); Format only;
  Left out (spec list with reasons); Backward compatibility (0.x now; the 1.x promise in vo-einvoicing's wording);
  With the bridges; License.
- [ ] `CHANGELOG.md` `## [Unreleased]` → `### Added` per class. `CLAUDE.md` in vo-einvoicing's shape (what this is,
  commands with the `composer-local.json` recipe and the Infection command of the Gates, Standard, the Decision table
  as the authority, gotchas: `hash('sha3-256')` is not Keccak, round constants above `PHP_INT_MAX`, base58 test versions
  cannot tell testnet from regtest, EVM's static report, TON raw vs user-friendly equality, the XRP 34-character bound).
  `.claude/docs` with the findings that cost time in `known-issues.md`.
- [ ] Commit `docs: vo-crypto`.

### Task 11: Doctrine types

**Files:** `vo-crypto-doctrine/src/{Orm,Odm}/<Prefix><Class>Type.php` (10 each), `src/{Orm,Odm}/TypeRegistrar.php`,
`tests/Support/{Samples.php,Orm/Wallet.php,Odm/Wallet.php}`, `tests/Unit/{Orm,Odm}/{TypeRegistrarTest,
StringTypesTest}.php`, `tests/Unit/Contract/{EveryCryptoClassHasATypeTest,ColumnLengthsFollowTheLibraryBoundsTest}.php`,
`tests/Integration/{OrmRoundTripTest,OdmRoundTripTest}.php` (the `.gitkeep` stays).

**Interfaces:** Consumes every value object of Tasks 3–8. Names, classes and lengths (`NAME` constant;
`columnLength()` returns `MAX_LENGTH`): `crypto_bitcoin_address` `BitcoinAddressType` 76, `crypto_litecoin_address`
`LitecoinAddressType` 76, `crypto_bitcoin_cash_cash_address` `BitcoinCashCashAddressType` 124, `crypto_evm_address`
`EvmAddressType` 42, `crypto_tron_address` `TronAddressType` 34, `crypto_solana_address` `SolanaAddressType` 44,
`crypto_xrp_classic_address` `XrpClassicAddressType` 34, `crypto_xrp_x_address` `XrpXAddressType` 47,
`crypto_xrp_destination_tag` `XrpDestinationTagType` 10, `crypto_ton_address` `TonAddressType` 76. Both registrars:
`registerAll(): void` (idempotent), `types(): array<non-empty-string, class-string<Type>>`, same keys, same order.

- [ ] Tests, as vo-einvoicing-doctrine's: `Samples::strings()` rows `[name, canonical sample, literal length,
  BAD_STORED, at-max]` (at-max = each contract row's longest sample); `TypeRegistrarTest::testNamesFollowThePrefixConvention`
  with `/^crypto_[a-z0-9]+(?:_[a-z0-9]+)*$/`; `StringTypesTest` round trip, null, refused stored value without echoing
  it, foreign class and plain string refused on write; `EveryCryptoClassHasATypeTest` (exactly one type per value
  object per branch; `Internal\`, `Exception\`, the enums `Network` and `ScriptType`, the interface `Address` and
  `AddressParser` excluded; count 10); `ColumnLengthsFollowTheLibraryBoundsTest`: `VARCHAR(MAX_LENGTH)` on SQLite for
  every type; `OrmRoundTripTest`: the schema declares `cash VARCHAR(124)` and `evm VARCHAR(42)`,
  `0xde709f2102306220921060314715629080e2fb77` is stored in its EIP-55 form, `BC1QW508D6QEJXTDG4Y5R3ZARVARY0C5XW7KV8F3T4`
  is stored lower-case, `Ef/lZ1T4…+/uY3zXDvq` is stored url-safe, the 124-character CashAddr survives a flush and
  reload; `OdmRoundTripTest` the same with MongoDB (skips without `MONGODB_URI`). `php tools/check-autoload-isolation.php
  src/Orm …` and `src/Odm` pass.
- [ ] Implement; gates with the local profile; `README.md` (Install, Usage, the type table, Backward compatibility),
  `CHANGELOG.md`, `CLAUDE.md` ("Adding a class of vo-crypto"), `.claude/docs`; commit `feat: Doctrine types for
  vo-crypto`.

### Task 12: Review

The controller runs this task itself, one agent at a time.

- [ ] PhpStorm `get_inspections` on every PHP file of both repositories if the MCP is reachable (otherwise say so);
  fix actionable findings.
- [ ] `/acc:code-review high` on each repository; fix every finding, Suggestions included; re-run the review when the
  fixes are non-trivial. Check by hand: every refused sample's message against the input, every `@see` against
  `CRYPTO.md`, every branch against the Decision table, every test vector against the Task 0 appendix (and every
  *derived* vector marked so), no `ctype_*`, no `gmp_*`, no `sodium_*`, no `sha3-256` in `src/`, each Global
  Constraints lesson by grep (`hasValidCheckDigit` only on `Evm\Address`, every `MAX_LENGTH` equal to its longest
  sample in characters).
- [ ] Refresh the local tools; gates in both repositories; commit `fix: review of 0.1.0`.

### Task 13: Push, CI and tag 0.1.0

Gated on the owner: `msstc4php/vo-crypto` and `msstc4php/vo-crypto-doctrine` do not exist on GitHub yet. Until the
owner says they exist, stop here and ask (`spd-say "Need review"`).

- [ ] `git remote add origin git@github.com:msstc4php/vo-crypto.git` (and `…-doctrine.git`); refresh the local tools;
  gates; `git push -u origin main` for `vo-crypto`; all CI jobs green (templates, check, PHPUnit 8.4/8.5 highest and
  8.4 lowest, BC check skips without a tag, Infection).
- [ ] `vo-crypto` `CHANGELOG.md` `## [0.1.0] - <date UTC>`, README status line, commit `docs: changelog for 0.1.0`,
  push, green CI; **ask the owner**, then tag `v0.1.0` and push the tag; the owner publishes it on Packagist.
- [ ] `vo-crypto-doctrine`: its `composer-ci.json` requires `msstc4php/vo-crypto ^0.1` from Packagist, so its CI can
  pass only after the domain tag is on Packagist: push, then re-run the failed jobs once it is; changelog `0.1.0`, push,
  green CI; **ask the owner**, then tag `v0.1.0`. GitHub release pages if `gh` is authenticated.

### Task 14: After release: bundle minors and the family table

Starts once both packages are on Packagist. Version numbers below assume the e-invoicing minors (1.5.0 / 2.4.0) shipped
first; otherwise use the next free minor on each branch.

- [ ] `vo-base-bundle` branch `main` (1.x), as commit `a649445` did for organisations: `CryptoOrmRegistrar` /
  `CryptoOdmRegistrar` appended to `DOMAIN_ORM_REGISTRARS` / `DOMAIN_ODM_REGISTRARS`, the `domain_types` info text,
  `suggest` in `composer.json`, `composer-ci.json`, the lowest-dependencies CI cell that removes the domain packages,
  README, `CHANGELOG.md` `## 1.6.0 - <date UTC>` ("`msstc4php/vo-crypto-doctrine` joins … (type names `crypto_*`)"),
  the ORM and ODM kernel tests asserting one `crypto_*` type each; gates; commit `feat: register the crypto Doctrine
  types`; push; green CI; **ask the owner**, tag `v1.6.0`.
- [ ] The same on branch `2.x` (cherry-pick, as `18a89c9` mirrors `a649445`), `## 2.5.0`; gates; push; green CI;
  **ask the owner**, tag `v2.5.0`.
- [ ] `vo-base/README.md` family table: rows `msstc4php/vo-crypto` | 0.1.0 | vo-base ^1.4 | wallet addresses of
  Bitcoin, Litecoin, Bitcoin Cash, EVM, Tron, Solana, XRP and TON with their own checksums;
  `msstc4php/vo-crypto-doctrine` | 0.1.0 | vo-crypto ^0.1, vo-base-doctrine ^1.3 | Doctrine types for vo-crypto;
  vo-base-bundle versions 1.6.0 / 2.5.0 as tagged. Stage `README.md` only; commit `docs: family table with vo-crypto
  0.1.0`; push.
