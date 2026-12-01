> **Technical note for analysts.** Dense working notes with shorthand. New here? Start with the [plain-English summary](../../docs/01-summary.md). Research only, not advice.

ASX screen refresh and carried-name update (run 1 Dec 2026, about 1:56pm AEDT; TradingView scanner, same spec as 13 Oct). **Timing caveat:** the ASX session on 1 Dec was still open at that time (close 4pm AEDT), and the vendor does not timestamp quotes, so ASX prices below may be Monday's close or a delayed intraday print. They stay "unverified as current". Fundamentals are vendor fiscal-quarter fields.

## Pipeline counts

- Base pass (common, 0.0001 <= P/B(fq) <= 0.8, 0 <= D/E(fq) <= 1): **371** (Nov: 343)
- ASX gate (mcap >= A$30m): **137** (Nov: 130)
- Qualified (tangible book > 0, data sane): **123** (Nov: 119)
- Strict P/TBV <= 0.67: **79** (Nov: 75)
- Vendor net-net: **3** (Nov: 3): GRR (0.19 P/TBV), IRI (0.41), IMM (0.58). LEL, flagged last month, is not on the list now.
- Anomalies parked: **14** (Nov: 11): KGL, HLO, DDT, 3PL, EML, ATA, SBZ, CCR, DAI, AIM, PFG, PPE, ITS (computed P/TBV above 1.2 or not computable), KSN (vendor P/B < 0.03).

Sector mix of qualified list: 35 non-energy minerals, 34 finance, 11 energy minerals, 8 process industries. These need separate asset analysis.

## Lowest P/TBV ex-finance/mining (vendor fields, not diligenced)

BRL A$0.315 (0.26), BRK A$0.295 (0.33), OCA A$0.455 (0.33, aged-care operator with large liabilities), NVX A$0.078 (0.36), DGL A$0.245 (0.38), A1N A$0.30 (0.38), RFG A$0.775 (0.39), SHJ A$0.62 (0.40), SNZ A$4.95 (0.41), ZGL A$0.14 (0.41). Property developers and aged-care operators carry large liabilities, so reported book is hard to rely on. Listing is not a view.

## Carried names

- **IRI A$0.225** (Nov A$0.26, -13%): mcap about A$40.1m. Vendor fq fields (equity A$98.0m, current assets A$91.1m, liabilities A$22.1m) now put mcap at about 0.58x vendor NCAV, under the two-thirds line, where November was 0.69x. Vendor fields are not checked against the filings, so this stays unverified. AGM results (read 1 Dec): the remuneration report, re-election of Mark Brayan and the constitution replacement all carried; the performance-rights grant to Ian Lowe was withdrawn. Verdict: conditional, quote unverified.
- **OMH A$0.21** (Nov A$0.225, -6.7%): vendor P/TBV 0.22. Re-domiciliation from Bermuda to Singapore completed 18 Nov, with a Malaysian branch name change on 23 Nov (headlines only, not read). Commodity and smelter assets, cash burn and inventory stand. Verdict: specialist watch.
- **MCA A$0.15** (Nov A$0.14, +7%): AGM 26 Nov: all four resolutions carried, including the performance share rights to Steven Chaur (results read 1 Dec). Director interest notices 10, 15 and 30 Nov. No new financial report since the 30 Oct quarterly. Cash was A$2.86m then, still thin. Verdict: watch.
- **DBF A$0.32** (Nov A$0.335, -4.5%): AGM 17 Nov approved shortfall-note issues to Ed Peter and Stephen Duerden; the 20 Nov EGM notice (meeting 21 Dec, Adelaide) seeks approval for further participation, up to 500,000 notes to Ed Peter and 1,500,000 to Richard Magides at $1.00 each; 1,482,088 DBFAB convertible notes were issued 26 Nov (12% PIK or 7.5% cash coupon, convertible at 90% of the lowest 30-day VWAP). Documents read 1 Dec. Net overdraft A$14.0m at the 30 Oct quarterly and negative NCAV stand. Verdict: excluded.
- **GRR A$0.094** (Nov A$0.105, -10.5%): no new announcements in the feed since the 27 Oct quarterly (cash and liquid investments A$300.4m). Vendor P/TBV 0.19; net-net is formula only and mining, rehabilitation and commodity risks stand. Verdict: specialist watch.
- **CAA**: removed in November; not on this month's qualified list. No recheck.

Announcement headlines: https://asx.api.markitdigital.com/asx-research/1.0/companies/{iri,omh,mca,dbf,grr}/announcements (feed shows recent items only). Earlier source documents: GRR FID https://asx.api.markitdigital.com/asx-research/1.0/file/2924-03148079-3A704046, GRR quarterly https://asx.api.markitdigital.com/asx-research/1.0/file/2924-03154256-3A705168, MCA quarterly https://asx.api.markitdigital.com/asx-research/1.0/file/2924-03155651-2A1707130, DBF quarterly https://asx.api.markitdigital.com/asx-research/1.0/file/2924-03155874-2A1707229.
