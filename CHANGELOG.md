# Changelog

Every change to the indicators, with its date (UTC). Published entries are not edited.

## 2027-01-02

- Binance theft: added 6 addresses, 5 on Bitcoin and 1 on Ethereum, all emptied (strong inference), from 2 new entries on the case page (18 December to 2 January): 4 of them link 5.00 BTC that entered a coinjoin on 18 December to the same amount that came out of it, and 2 passed on the attacker's Bitcoin on 2 January. Addresses and accounts that still hold funds are left out.
- Binance theft: added 2 addresses on Bitcoin, both emptied (strong inference), from 1 new entry on the case page (1 to 2 January): they sent the attacker's Bitcoin to Hyperliquid. The Hyperliquid account and the address that received the last change still hold funds and are left out.
- Binance theft: added 12 addresses, 11 on Bitcoin and 1 on Ethereum, all emptied (strong inference), from 1 new entry on the case page (2 January): they held the attacker's funds until these were gathered on 3 new addresses. 1 of the 12 had gathered coinjoin outputs. The 3 new addresses still hold the funds and are left out.

## 2027-01-01

- Bittensor drain of 30 December 2026: added 2 addresses, both emptied on 30 December (strong inference). They belong to the trail before the drain: METIS minted without backing on 15 December, and the proceeds of an account on Fuel on 24 December.

- Bittensor drain of 30 December 2026: added the collection account on Bittensor, empty (strong inference). It was left out while it still held funds; the team has since recovered them.

## 2026-12-30

- New case, ongoing: Bittensor drain of 30 December 2026. Added 2 addresses, both empty (strong inference). Addresses that still hold funds the operator can move are left out.

## 2026-12-27

- Binance theft: added 201 addresses on Bitcoin, all emptied (strong inference), from 1 new entry on the case page (17 to 26 November): they received payments of exactly 10 BTC from an operator who controls funds of the attacker's.

- Binance theft: added 2 more addresses on Bitcoin from the same entry (310 payments of exactly 10 BTC), both emptied (strong inference).

## 2026-12-25

- Binance theft: added 15 attacker addresses, all emptied or holding less than $1,000 (strong inference), from 2 new entries on the case page:
  - 6 on Bitcoin, Ethereum and Tron that moved funds to and from a swap service (1 and 2 December);
  - 9 on Ethereum and Bitcoin that paid a bridge in WBTC or received its payouts in Bitcoin (15 December).

- Binance theft: added 32 attacker addresses, all emptied or holding less than $1,000 (strong inference), from 1 new entry on the case page (1 to 18 November):
  - 28 on Tron that ran 2 further mixers or carried USDT and USDD toward Chainflip and deBridge;
  - 1 on Ethereum and 3 on Bitcoin that received those funds, up to a payment of 10 BTC.

- Binance theft: added 161 attacker addresses on Bitcoin, all emptied (strong inference), from 1 new entry on the case page (14 to 16 December):
  - 147 that paid for 24 payments of exactly 10 BTC;
  - 14 that held the change of those payments, or were spent together with it.

## 2026-12-24

- Binance theft: added 386 attacker addresses, all emptied or holding less than $1,000 (strong inference), from 3 new entries on the case page:
  - 207 on Solana: 43 that paid stolen SOL into the Privacy Cash mixer and 164 that withdrew SOL from it and sent the proceeds to 1 swap service (3 and 4 November);
  - 137 on Tron from the machine of 27 mixers that moved the USDT bought with the attacker's TRX (31 October to 4 November);
  - 42 on Tron that paid Relay with USDT bought with the attacker's TRX; the funds passed through Lighter accounts to Ethereum (31 October).

## 2026-12-22

- Binance theft: corrected the date in the role of 2 Avalanche addresses (4 Nov, not 3 Nov); `first_seen_utc` was already right. README: the `case` column is a stable identifier, not the page name; note on quoted fields.

## 2026-12-21

- Binance theft: added 162 attacker addresses, all emptied or holding less than $1,000 (strong inference), from 6 new entries on the case page:
  - 13 on Ethereum, Tron and Bitcoin from the rehearsal and the first hours (29 and 30 October);
  - 17 on Ethereum that received or spread Bitget Wallet bridge payouts toward addresses on the FBI and Elliptic lists (30 October to 4 November);
  - 44 on Tron that received the TRX the attacker withdrew from JustLend, most of it sent on to HitBTC (31 October and 1 November);
  - 50 on Solana, Avalanche and Bitcoin that moved USDC to Avalanche and AVAX to THORChain toward Bitcoin (3 and 4 November);
  - 23 on Solana, Ethereum and Arbitrum that moved USDC out of Solana to Ethereum, Hyperliquid and Chainflip (3 and 4 November);
  - 15 on Bitcoin from the 5 BTC cuts of 19 December and the address that gathered coinjoin outputs on 20 December.
- Binance theft: added 4 named attacker accounts on NEAR, all holding less than $5 (strong inference), that swapped the attacker's NEAR and deposited 69,902 wNEAR to Aurora on 11 December.

## 2026-12-18

- Binance theft: added 4 more emptied attacker Bitcoin addresses (strong inference): 2 cuts of 5 BTC that entered a coinjoin on 18 December, a 26 BTC reserve held since 17 December and an address that received 0.01 BTC from it.
- Binance theft: added 8 attacker Bitcoin addresses, all emptied (strong inference), that gathered coinjoin outputs and rebuilt them after a coinjoin on 17 and 18 December, including a network of 24 transactions with no other participants.
- Binance theft: added 11 attacker accounts on NEAR and Aurora, all emptied (strong inference), that carried the attacker's NEAR through Aurora toward Kraken on 18 December.
- Binance theft: added 4 attacker NEAR accounts, all emptied (strong inference), that received NEAR from the attacker's Aurora address on 18 December and spread it to new accounts and toward Kraken deposit accounts.
- Binance theft: added 10 attacker Bitcoin addresses, all emptied (strong inference), that received or gathered withdrawals from Kraken on 17 and 18 December, when the attacker deposited NEAR there.

## 2026-12-15

- Added 38 indicators from four case pages, counterparty side only:
  - `cases/2022-02-wormhole.csv`: Wormhole bridge exploit (3 indicators).
  - `cases/2024-05-wbtc-poisoning.csv`: WBTC address poisoning (16 indicators).
  - `cases/2024-07-bittensor.csv`: Bittensor drain of 2 July 2024 (1 indicator).
  - `cases/2026-09-stakeconsole.csv`: fake Stake site and programs on Solana (18 indicators).
- Tron PQC case (published earlier today): added the control server and the earlier panel contract; reworded two roles to match the case page.

## 2026-12-13

- Removed the key-sweeper indicators while the case was under review.

## 2026-12-12

- Added 23 key-sweeper collectors (strong inference).
- README: addresses that paid a collector are to be treated as victims, not accomplices.

## 2026-12-11

- First release: Tron PQC migration scam indicators (CC BY 4.0).
- Added key-sweeper and Binance theft indicators.
