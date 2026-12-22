# ostrakon-ioc

Indicators from cases published on [ostrakonosint.com](https://ostrakonosint.com): attacker addresses and scam domains, each with its role and how confident the finding is.

## What is here and what is not

- **Included:** addresses of attackers, collectors and intermediaries on the counterparty side, and scam domains, as published on the case page.
- **Never included:** victims. A victim's address stays out of every public list.
- **Services** (exchanges, bridges, swap and OTC desks) are not listed as attackers: a deposit at a service says nothing about the service.
- **Treat an address that paid a collector as a victim, not an accomplice.** Do not flag the senders.
- Domains are defanged (`hxxps://example[.]tld`): do not visit them.

## Format

One CSV per case in `cases/`, with these columns:

| Column | Content |
|---|---|
| `case` | Stable case identifier; the case page is in `reference` |
| `network` | Blockchain, or `web` for domains. `evm`: the same address was used on several EVM chains |
| `indicator` | Full address, or defanged domain |
| `type` | `address`, `contract`, `domain` |
| `role` | What it does in the case |
| `confidence` | `documented fact` or `strong inference` |
| `first_seen_utc` | Date of the first on-chain event that ties it to the case, UTC |
| `reference` | Link to the case page |

Fields that contain a comma are quoted (RFC 4180): read the files with a CSV parser, not by splitting on commas. EVM addresses are lowercase unless the case page shows them otherwise.

`all.csv` joins every case. Every change is listed in [CHANGELOG.md](CHANGELOG.md).

## Use

Data under [CC BY 4.0](LICENSE.txt): free to use, with a link back to the case page. Findings are graded: read the case page before acting on a `strong inference`.
A wrong entry? Write to contact@ostrakonosint.com with the evidence: corrections are logged with a date in [CHANGELOG.md](CHANGELOG.md).

I never contact anyone first and never offer fund recovery.
