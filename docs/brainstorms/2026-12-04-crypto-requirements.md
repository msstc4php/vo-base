# Crypto wallet addresses: value objects for Bitcoin, Litecoin, Bitcoin Cash, EVM, Tron, Solana, XRP and TON

Date: 2026-12-04 (UTC). Status: approved direction (the owner: "поисследуй, запланируй и сделай"; second of three
packages after vo-einvoicing, before vo-postal). Research with every quote, URL, licence, commit and test vector:
`crypto-research.md` (session scratchpad; the plan's Task 0 moves what it needs into `docs/sources/CRYPTO.md`).

## Why

Partner payouts increasingly go to USDT, BTC or ETH wallets. A payout form usually checks the address with a regex; a
one-character slip or an address of the wrong network loses money. A developer should type a property as
`Bitcoin\Address` or `Evm\Address` and get the network's own checksum, the decoded type and every existing bridge.

## Decision: a new package `msstc4php/vo-crypto`

Namespace `MSSTC4PHP\ValueObject\Crypto\`, PHP 8.4, `msstc4php/vo-base ^1.4` (bcmath for base58 big numbers; no GMP,
no sodium), plus `msstc4php/vo-crypto-doctrine` (ORM + ODM types `crypto_<network>_<name>`). *(Designer's call.)*

Format and checksum only: no network access, no keys, no signing, no balance or ownership checks, no money movement.

## Rules (the family's, unchanged)

- Structure and checksums only from the network's primary specification (BIPs, ERCs, TEPs, XLS, the network's
  official docs, or the network's reference implementation source). Otherwise format only.
- Never refuse a still-valid value: future witness versions, unknown CashAddr types, reserved X-address tag flags are
  accepted. A check found later becomes report-only in a minor.
- `__toString()` / `jsonSerialize()` give the full canonical form (Bitcoin bech32 lower-case, EVM in EIP-55 case).
- Exception messages carry no part of the input, not even its length. Factories never pick silently.
- Addresses are public; no `masked()` *(designer's call)*.

## Catalogue

E = check enforced, R = report-only, F = format only.

| Class | Address | Branch | Primary source |
|---|---|---|---|
| `Network` (enum) | the networks below incl. testnets/regtests | — | — |
| `AddressParser` | `parse(string, Network)` needs the network; `candidates(string): list<Network>` only reports | — | — |
| `Address` (interface) | `network()`, `equals()` | — | — |
| `Bitcoin\Address` | Base58Check versions 0/111 (P2PKH), 5/196 (P2SH); bech32 v0 / bech32m v1–16 with `bc`/`tb`/`bcrt` | E; any witness version 0–16; v0 program 20 or 32 bytes; `type()`, `witnessVersion()` | BIP-13, BIP-173, BIP-350, Bitcoin Core chainparams (MIT) |
| `Litecoin\Address` | versions 48/50/5 main, 111/58/196 test; `ltc`/`tltc`/`rltc` | E (MWEB left out) | Litecoin Core chainparams (MIT), BIP-173/350 algorithms |
| `BitcoinCash\CashAddress` | `bitcoincash`/`bchtest`/`bchreg` prefix, 40-bit BCH checksum | E; reserved bit 0; size bits match; any type bits accepted; prefix-less input only with a named network | bitcoincash.org cashaddr spec v1.0 |
| `Evm\Address` | `0x` + 40 hex | E for mixed case (EIP-55, pure-PHP Keccak-256); all-lower / all-upper accepted, `hasValidCheckDigit()` null; output EIP-55 | ERC-55 (CC0) |
| `Tron\Address` | Base58Check, 0x41 prefix, `T…`; hex form `41…` accepted, `toHex()` | E (0xa0 refused) | TRON developer docs |
| `Solana\Address` | base58 decoding to exactly 32 bytes and re-encoding identically | F (no checksum exists; no curve check: PDAs are valid) | Solana docs |
| `Xrp\ClassicAddress` | XRP base58 alphabet, 0x00 + 20 bytes, `r…` | E (checksum over prefix + id, as the docs' code) | xrpl.org (MIT) |
| `Xrp\XAddress` | XLS-5 tagged address | E; TAG_64 reserved flag accepted; `classicAddress()`, `tag()`, `isTestnet()` | XLS-5 (MIT) |
| `Xrp\DestinationTag` | unsigned 32-bit | F | XLS-5 |
| `Ton\Address` | user-friendly 48 chars base64/base64url (flags 0x11/0x51/+0x80), CRC16-XMODEM; raw `wc:64hex` | E user-friendly, F raw; `isBounceable()`, `isTestnetOnly()`, `workchain()`, `toRaw()` | TEP-2, docs.ton.org |

Internal: `Base58` (alphabet parameter, bcmath), `Bech32` (bech32 + bech32m), `Keccak256`, `Crc16Xmodem`,
`CashAddrPolymod`.

**Controller rulings (2026-12-04 UTC):**

1. A network's reference implementation source (Bitcoin Core, Litecoin Core; MIT) counts as its primary text for
   version bytes and HRPs that no BIP states (P2PKH version 0, `bcrt`, Litecoin's bytes and HRPs).
2. EIP-1191 (RSK chain-specific checksum) is left out: ERC-1191 has been "Last Call" since 2019, never Final. A
   mixed-case address failing EIP-55 is refused (ERC-55 says so); the docs tell RSK users to pass it lower-cased.
3. Tron prefix 0xa0 is refused: the official docs say no active network uses it.
4. XRP checksum covers the 0x00 prefix plus the account id, as the docs' reference code does and every vector confirms
   (the prose says "the Account ID" only).
5. Report-only methods are named `hasValidCheckDigit()` as in the whole family.
6. USDT is a token, not an address type; TON comments and other memos are free text and left out; the XRP
   destination tag is its own value object.

**Left out**, with reasons (no primary spec read): Dogecoin, Monero, Cardano, Stellar, Polkadot (needs sodium), Cosmos
bech32 HRP registry, Litecoin MWEB, Bitcoin Cash legacy base58, EIP-1191.

## Doctrine bridge

`vo-crypto-doctrine`: one string type per address class for ORM and ODM, column length = `MAX_LENGTH`, canonical value
stored. The Symfony bundle's `domain_types` learns the registrar in a bundle minor.

## Order

Plan → implement (one agent at a time) → review → 0.1.0 (owner creates `msstc4php/vo-crypto` and
`msstc4php/vo-crypto-doctrine`, publishes on Packagist) → bridge 0.1.0 → bundle minor.
