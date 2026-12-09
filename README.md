# US Bank Email Readiness Index, 2026-Q4

The public email records (MX, SPF, DMARC, with DKIM reported) of FDIC-insured US banks, read from DNS and graded A to F.

- **Canonical page:** https://roimaxi.com/research/bank-email-readiness-index
- **Publisher:** ROI Maximizer (https://roimaxi.com)
- **Edition:** 2026-Q4
- **Records read:** 4 November 2026 (the 1,000-bank index) and 9 November 2026 (the all-bank aggregates)
- **Published on the canonical page:** 4 November 2026. This repository copy: 8 December 2026
- **Next edition:** due 2 February 2027
- **Licence:** CC BY 4.0 (see `LICENSE`)
- **Sister dataset:** the same checks on every US credit union: https://github.com/muhalaa/us-credit-union-email-readiness-index

Each bank in the index also has its own page on roimaxi.com with the records as published; the link is in the `page` column.

## What is in it

| File | Rows | What it is |
|---|---|---|
| `data/bank-email-readiness-index.csv` | 1,000 | The 1,000 largest active FDIC-insured banks by total assets, one row per bank, with grade and each check's result. |
| `data/bank-email-readiness-by-size.csv` | 7 | Every active FDIC-insured bank with a usable website (4,136 banks), aggregated by asset band. No bank is named. |
| `data/bank-email-readiness-by-state.csv` | 55 | The same 4,136 banks, aggregated by head-office state or territory. No bank is named. |
| `data/fintech-email-security-benchmark-2026.csv` | 476 | A sister study: the same checks on 478 ranked fintech and financial-services companies, aggregates only. See its own section below. |

The data is about institutions and their public DNS records. It contains no personal data: no names of people, no email addresses, no contact details.

## Headline figures (2026-Q4)

The 1,000 largest banks (999 graded, records read 4 November 2026):

| Reading | Value |
|---|---|
| Grade A | 67.4% (673 banks) |
| Grade D or F | 6.6% (66 banks) |
| DMARC p=reject | 56.0% (559 banks) |
| DMARC not enforcing (no record, p=none or invalid) | 18.7% (187 banks) |
| SPF over the 10-lookup limit (estimate) | 75 banks |

Every active FDIC-insured bank with a usable website (4,136 banks, 4,122 graded, records read 9 November 2026): 60.8% grade A, 12.3% grade D or F, 44.1% at DMARC p=reject, 72.4% enforcing DMARC (p=quarantine or p=reject).

## Method

**The bank list.** From the FDIC BankFind Suite API (`https://api.fdic.gov/banks/institutions`), active institutions sorted by total assets, descending. The list was fetched on 4 November 2026 from an FDIC index built on 30 October 2026, when there were 4,213 active institutions.

- For the index: the 1,000 largest that publish a usable web address. Of the 1,400 largest scanned, 13 listed no web address and 1 listed an address that is not a usable domain; the next largest took their places.
- For the aggregates: every active institution that lists a usable web address (4,136 banks).

**The domain.** Each bank's web address as filed with the FDIC, reduced to its registrable domain (scheme, `www.` and paths removed). Ten banks in the index share a domain with another bank in the index (a parent or sister institution), so 990 domains were checked for 1,000 banks; banks on the same domain get the same result.

**DNS.** Public DNS-over-HTTPS: Cloudflare (`cloudflare-dns.com`), with Google (`dns.google`) as the fallback. At most 8 queries in flight. A domain whose graded lookup failed was retried once.

**The checks.** The same code as the free email setup checker at https://roimaxi.com/tools/email-setup-checker:

- **MX:** the domain's MX records. No MX, or a null MX, fails.
- **SPF:** the SPF record, parsed, with includes and redirects followed and DNS lookups counted against the limit of 10 in RFC 7208. No record or `+all` fails; `?all` warns; `~all` and `-all` pass. Two SPF records or a syntax error fail. A record with no `all`, an estimated lookup count over 10, or an include with no SPF record warns.
- **DMARC:** the record at `_dmarc.<domain>`, or the organisational domain's when the checked domain inherits it, parsed for `p=`, `sp=`, `pct=` and `rua=`. No record fails; `p=none` warns; `p=quarantine` and `p=reject` pass unless `pct` is below 100 or `sp=none` (warn). A record with no valid `p=` warns when it has `rua=`, otherwise fails. Two DMARC records fail.
- **DKIM:** keys looked for on 10 common selectors (google, selector1, selector2, default, k1, s1, s2, resend, mail, dkim). Reported only, never graded: a key found is real, but a key not found proves nothing, because a domain's selectors cannot be listed from outside.

MTA-STS, BIMI and TLS-RPT are not read for the bank index.

## How grades are computed

MX, SPF and DMARC each end in pass, warn or fail. The grade is capped by the worst findings, never averaged:

| Grade | Rule | Meaning |
|---|---|---|
| A | no fail, no warn | Nothing in the records will stop mail |
| B | one warn | One setting does less than it seems to |
| C | two or more warns | Two settings do less than they seem to |
| D | one fail | One required record is missing or broken |
| F | two or more fails | Two or more essentials are missing or broken |

A bank is not graded when its domain did not exist in DNS or a graded lookup failed on the day. In this edition one bank in the index is not graded; its row has empty grade and state columns.

## Columns

### `bank-email-readiness-index.csv`

| Column | Type | Description |
|---|---|---|
| `edition` | string | Edition of the index, `2026-Q4`. |
| `rank_by_assets` | integer | Rank by total assets among the 1,000 banks (1 = largest). |
| `bank` | string | Institution name as filed with the FDIC. |
| `fdic_cert` | integer | FDIC certificate number, the FDIC's identifier for the institution. |
| `city` | string | Head-office city, as filed with the FDIC. |
| `state` | string | Head-office state or territory, two-letter code. |
| `total_assets_usd_thousands` | integer | Total assets as reported to the FDIC, in thousands of US dollars. |
| `domain` | string | Registrable domain taken from the bank's FDIC web address; the domain that was checked. |
| `grade` | string | A, B, C, D or F. Empty when not graded. |
| `mx_state` | string | MX check result: pass or fail. Empty when not graded. |
| `spf_state` | string | SPF check result: pass, warn or fail. Empty when not graded. |
| `dmarc_state` | string | DMARC check result: pass, warn or fail. Empty when not graded. |
| `mx_provider` | string | Inbound mail provider inferred from MX host names only: microsoft, google, proofpoint, mimecast, barracuda, cisco, self (MX hosts under the bank's own domain), other, none (no MX). A bank that routes through a gateway and then into Microsoft 365 counts as the gateway. |
| `spf_lookups` | integer | Estimated DNS lookups needed to evaluate the SPF record. Empty when there is no SPF record. |
| `spf_all` | string | How the SPF record ends: `-all`, `~all`, `?all`. Empty when there is no `all` or no record. |
| `spf_over_limit` | string | `yes` when the estimated lookup count is over 10, else `no`. |
| `dmarc_policy` | string | DMARC `p=` value: reject, quarantine, none; `missing` when there is no record; `invalid` when a record has no valid `p=`. |
| `dmarc_pct` | integer | DMARC `pct=` value when set. Empty means not set, which DMARC reads as 100. |
| `dmarc_rua` | string | `yes` when the record asks for aggregate reports (`rua=`), else `no`. |
| `dkim_selectors_found` | string | Space-separated list of the 10 common selectors on which a DKIM key was found. Empty means none of the 10 (not proof that there is no DKIM). |
| `checked` | date | Date the records were read (YYYY-MM-DD). |
| `page` | string | The bank's page on roimaxi.com, with the records as published. |

### `bank-email-readiness-by-size.csv`

One row per group. Shares (`_pct`) are percentages of graded banks, to one decimal place.

| Column | Description |
|---|---|
| `census_date`, `checked` | Date the records were read. |
| `size_band` | Asset band (`$100bn and over`, `$10bn to $100bn`, `$1bn to $10bn`, `Under $1bn`), or a summary group: the 1,000 largest, every other bank, all banks with a website. |
| `banks`, `graded`, `not_graded` | Banks in the group; graded; not graded. |
| `grade_a` ... `grade_f` | Count of banks at each grade. |
| `grade_a_pct`, `grade_d_or_f_pct` | Share at grade A; share at D or F. |
| `dmarc_reject`, `dmarc_quarantine`, `dmarc_none`, `dmarc_missing` | Count of banks by DMARC policy. |
| `dmarc_reject_pct`, `dmarc_enforcing_pct` | Share at p=reject; share at p=quarantine or p=reject. |
| `spf_missing`, `spf_over_limit` | Banks with no SPF record; banks over the 10-lookup limit. |
| `dkim_found_pct` | Share with a DKIM key on at least one of 10 common selectors (a lower bound). |
| `mx_microsoft` ... `mx_none` | Count of banks by inferred inbound mail provider (same values as `mx_provider` above). |

The "1,000 largest" row in this file was read on 9 November 2026 and so differs slightly from the index file, read on 4 November 2026.

### `bank-email-readiness-by-state.csv`

| Column | Description |
|---|---|
| `census_date`, `checked` | Date the records were read. |
| `state`, `state_name` | Head-office state or territory. |
| `banks`, `graded`, `not_graded` | Banks with a head office there; graded; not graded. |
| `dmarc_reject` | Banks at p=reject. |
| `dmarc_not_enforcing`, `dmarc_not_enforcing_pct` | Banks with no DMARC record, p=none or an invalid record; share of graded. |
| `dmarc_missing` | Banks with no DMARC record. |
| `grade_d_or_f`, `grade_d_or_f_pct` | Banks at grade D or F; share of graded. |
| `under_1bn_banks`, `under_1bn_graded`, `under_1bn_dmarc_not_enforcing`, `under_1bn_dmarc_not_enforcing_pct`, `under_1bn_dmarc_missing` | The same, for banks with under $1bn in total assets. |
| `fewer_than_20_graded` | `yes` when fewer than 20 banks were graded. Read the counts there: one bank moves the share by 5 points or more. |

## Limitations

- A grade reads a bank's main web domain on one day. A bank may send customer mail from another domain with its own records, and records change.
- It says nothing about a bank's inbound filtering beyond what the MX host names show, and nothing about the bank's security as a whole.
- DKIM is a lower bound: only 10 common selectors were tried.
- The SPF lookup count is an estimate. It follows every include and redirect it can; records that use macros or unreachable includes may count differently at a receiver.
- The MX provider is inferred from host names only.
- The domain comes from the FDIC filing. Where that address is out of date, the checked domain may not be the one the bank mails from.
- State figures depend on which banks happen to have a head office there; small states have few banks.

## Corrections

A bank that has changed its records can ask for a re-check through the canonical page or by opening an issue on this repository. The whole list is re-read every quarter.

## Sister dataset: fintech email security benchmark 2026

`data/fintech-email-security-benchmark-2026.csv` holds aggregates from a separate study, published at https://roimaxi.com/blog/fintech-email-security-benchmark-2026.

- **Sample:** 478 fintech and financial-services company domains from four public rankings (CNBC and Statista, The World's Top Fintech Companies 2025 and The UK's Top Fintech Companies 2025; Forbes Fintech 50 2026; Forbes Middle East Fintech 50 2026).
- **Checked:** 30 October 2026, by DNS-over-HTTPS lookups of MX, SPF, DMARC, DKIM (10 common selectors), BIMI, MTA-STS and TLS-RPT, with the same grading code.
- **Aggregates only:** overall, by segment and by region. No company is named; groups under 20 domains would be suppressed (none are).
- **Columns:** `scope` (overall, segment, region), `group`, `n` (domains in the group), `measure` (machine name), `measure_label` (plain description), `count`, `percent` (count / n * 100, one decimal place).
- **Limits:** one day's snapshot; DKIM is a lower bound; award lists favour larger firms, so this is a best-case view of the sector.

## How to cite

> ROI Maximizer. *US Bank Email Readiness Index*, edition 2026-Q4. https://roimaxi.com/research/bank-email-readiness-index

BibTeX:

```bibtex
@misc{roimaxi_bank_email_readiness_2026q4,
  author       = {{ROI Maximizer}},
  title        = {US Bank Email Readiness Index, 2026-Q4},
  year         = {2026},
  month        = nov,
  howpublished = {\url{https://roimaxi.com/research/bank-email-readiness-index}},
  note         = {Dataset, CC BY 4.0. Mirror: https://github.com/muhalaa/us-bank-email-readiness-index}
}
```

For the sister dataset: ROI Maximizer. *Fintech email security benchmark 2026*. https://roimaxi.com/blog/fintech-email-security-benchmark-2026

`CITATION.cff` in this repository holds the same citation in machine-readable form.

## Licence

Data released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0). You may share and adapt it for any purpose, including commercial use, as long as you credit ROI Maximizer and link to https://roimaxi.com/research/bank-email-readiness-index. Full text in `LICENSE`.

The bank list and assets come from the FDIC BankFind Suite API, which is public US government data. The DNS records are public.
