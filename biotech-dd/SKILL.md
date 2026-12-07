---
name: "biotech-dd"
description: "Run a biotech due-diligence framework on a ticker (quick screen, full DD, update, why-it-moved, or claims check) with a fixed checklist, minimal tool calls, and a standard output template."
---

# Biotech DD

Modes (default = full):
- `quick TICKER`: go / no-go in at most 4 tool calls (data script + 2-3 searches). Sections 1, 5, 7, 9, 11, plus a one-line mechanism precedent from section 2 (background knowledge is fine, labeled).
- `full TICKER`: complete checklist, target at most 14 tool calls (up to 3 for the section 2 mechanism precedent search, up to 2 for trial-registry and regulatory-history checks).
- `update TICKER`: read the last saved file `dd/TICKER-*.md` first, then refresh only price, cash, catalysts and news since that date (at most 4 calls).
- `why TICKER`: diagnose a sharp move in at most 3 calls (data script, one news / 8-K search, one EDGAR filings check), using the "Why did it move?" list in section 10.
- `claims TICKER`: fact-check a transcript, post or bull/bear thesis claim by claim against filings (the section 8 claims table) in at most 5 calls.

## Usage rules (keep token use low)
1. First call is always the data script below. Never browse quote pages for prices or financials.
2. Prefer primary sources: the latest 8-K / 6-K press release from SEC EDGAR (curl with User-Agent "Research script admin@example.com"), the latest earnings-call summary, and the pivotal-trial abstract or press release.
3. One search per open question, fetch at most 1-2 pages per question, never re-fetch the same page.
4. Stable facts (modality track records, historical analogs) may come from background knowledge, labeled "(background, not re-verified)".
5. If a repo is available, save the result to `dd/TICKER-YYYY-MM-DD.md` so later runs can use update mode.
6. Every figure that came from a search must be traceable in a Sources list at the end.
7. Share count: use the latest 10-Q / 10-K cover count plus pre-funded warrants, warrants, options/RSUs and convertibles (fully diluted). Never trust a share count from a stream, an old model or a quote site.
8. Tag claims by source: [src] filing or press release, [MS] Shkreli or another commentator, [assumption] editable input. Livestream transcripts have auto-caption errors (garbled drug names and tickers), so confirm each name before using it.
9. Keep personal notes (positions, cost basis, account details) out of `dd/` files.

## Data script (one Bash call)
```bash
python3 - <<'EOF' TICKER
import sys, yfinance as yf, pandas as pd, warnings; warnings.filterwarnings("ignore")
s=sys.argv[1]; t=yf.Ticker(s); d=t.history(period="2y"); c=d.Close
r=c.diff(); up=r.clip(lower=0).ewm(alpha=1/14).mean(); dn=(-r.clip(upper=0)).ewm(alpha=1/14).mean(); rsi=100-100/(1+up/dn)
y=c[c.index>=f"{pd.Timestamp.now().year-1}-12-31"]
print(f"{s} {c.iloc[-1]:.2f} 1m {c.iloc[-1]/c.iloc[-22]-1:+.0%} 3m {c.iloc[-1]/c.iloc[-64]-1:+.0%} YTD {c.iloc[-1]/y.iloc[0]-1:+.0%} 52w {d.Low.tail(252).min():.2f}-{d.High.tail(252).max():.2f} 50d {c.tail(50).mean():.2f} 200d {c.tail(200).mean():.2f} RSI {rsi.iloc[-1]:.0f} $vol20 {(d.Close*d.Volume).tail(20).mean()/1e6:.1f}M")
bs=t.quarterly_balance_sheet; cf=t.quarterly_cashflow; q=t.quarterly_income_stmt
for df,keys in [(bs,["Cash Cash Equivalents And Short Term Investments","Total Debt","Ordinary Shares Number"]),(cf,["Operating Cash Flow","Issuance Of Capital Stock"]),(q,["Total Revenue","Net Income"])]:
    for k in keys:
        if k in df.index: print(k, [None if pd.isna(x) else round(x/1e6,1) for x in df.loc[k].iloc[:4]], [str(x.date()) for x in df.columns[:4]])
EOF
```
Then compute: market cap, EV (market cap - cash + debt), cash per share, quarterly burn, runway in quarters, and share-count change over the last year.

## Checklist

### 1. Snapshot
Price, market cap, EV, cash per share, YTD / 1m / 3m, 52-week range, 50/200-day averages, RSI, average daily dollar volume, short interest as % of float.

### 2. Science, chemistry and mechanism (think like a medicinal chemist and drug-delivery scientist)
- **Target and pathway:** what the target does, where it sits in the pathway, and how strong the validation is: human genetics (loss-of-function carriers, GWAS), approved drugs on the same target or pathway, or animal models only. Note how well animal models have predicted human results in this disease (stroke neuroprotection, ALS and sepsis models translate poorly).
- **Mechanism precedent table (required in full mode):** every drug that hit the same target, the same pathway, or used the same modality in the same disease. Columns: drug, company, mechanism, furthest phase, endpoint and effect size, approved or failed, and why it failed (efficacy, safety, PK or exposure, trial design, commercial). Then state plainly: what is different about this drug, and does that difference plausibly fix the reason the earlier drugs failed? "Better molecule, same biology" rarely rescues a failed pathway.
- **Modality track record:** for example, peptide cancer vaccines have a poor Phase 3 record; siRNA and antisense are strong; local antibiotics for surgical infections have mostly failed; gene and cell therapies carry durability and manufacturing risk.
- **The molecule itself:** selectivity vs related targets; off-target liabilities (hERG / QT, liver, kidney); on-target toxicity in other tissues; PK/PD (half-life, exposure at the target tissue vs potency IC50/EC50, target engagement or receptor occupancy data, tissue penetration such as blood-brain barrier or tumor); dosing frequency; therapeutic window. Was a dose-response shown, and was the dose chosen from exposure data or just the maximum tolerated dose?
- **Biomarkers and surrogates:** does the biomarker move, and has that biomarker predicted clinical outcomes for earlier drugs?
- **Delivery and CMC:** route, formulation, manufacturing complexity and scale-up, and known manufacturing problems for this modality.
- **Plausibility of the effect size:** is the reported effect larger than the mechanism and its precedents would predict? Results that look too good deserve extra scrutiny of design and data.
- **Recursive rule:** if the precedent is unclear, run one more targeted search (for example "[target] inhibitor phase 3 results", "[pathway] clinical trial failed", "[mechanism] [disease] review") until a concrete prior can be stated. Stop after 3 extra calls and mark it "unresolved".
- **Output of this section:** a prior probability of success from mechanism and precedent alone, before looking at this company's data. Section 3 then updates that prior with the trial data.

### 3. Clinical data quality
- Design: randomized, blinded or open-label (open-label risks: dropouts, control-arm treatment mix), choice of control arm, endpoint (overall survival is objective; surrogates need FDA buy-in), patients and events.
- Statistics: effect size AND p-value. Hazard-ratio SE is about 2/sqrt(events); give the 95% CI. Fragility: how many events would flip p across 0.05. Interim boundaries and what not stopping early implies. Stratified vs unstratified p.
- Did the control arm over- or under-perform the design assumption?
- Consistency checks: do the medians match the HR; do reported results fit any event or death counts disclosed before unblinding; did a failed trial's subgroup get confirmed in a redesigned trial.
- A p-value is not an effect size: a small trial with a real moderate effect can show p around 0.03. Combine with prior evidence (Bayesian view).
- Missing data: dropout rates by arm and the reasons. An imbalance (for example 36% on drug vs 6% on placebo) plus optimistic imputation can manufacture a win. Ask which imputation method was used and what the completers-only result is.
- Endpoint and analysis changes: compare the ClinicalTrials.gov record history and earlier company statements with what was reported (primary endpoint, success threshold, number of events, sample size). Late changes, or changes without FDA sign-off, are a red flag. Note any data monitoring committee futility recommendation.
- Weak control designs: external or natural-history controls, crossover that erases the randomized comparison, controls assembled after results were known, single-arm trials. These need a much larger effect to be believed.
- Kind of trial: dose-finding or exploratory Phase 2 (small arms, no powered primary endpoint) vs a powered registrational trial. Expect Phase 2 effects to shrink in Phase 3; cut the effect size before using it in the model.
- Presentation tricks: "mean maximal" or best-timepoint numbers, responder subsets, post hoc subgroups, pooled cohorts, percent change from tiny baselines, missing confidence intervals. Restate the result in its plainest form.
- Blinded pooled data (before unblinding): a long-running trial or good pooled survival does not show which arm is winning; it fits the drug working and the control arm being underestimated equally well.

### 4. Analogs and base rates
- Use the section 2 precedent table; add how analogs that were approved actually launched commercially.
- Phase-transition base rates by therapeutic area (oncology lowest, rare disease and validated-genetics targets highest), labeled background if not re-verified.
- FDA approval odds factors: priority review; labeling discussions already started (good sign); advisory committee planned; single trial plus confirmatory evidence; manufacturing / pre-approval inspection (foreign site, first product, management silence on it); a PDUFA date on a weekend or holiday usually means action a few days earlier.
- Regulatory history: designations (Breakthrough, Fast Track, Orphan, Rare Pediatric Disease, which can earn a priority review voucher); accelerated vs full approval and the required confirmatory trial; any prior complete response letter and whether it was about manufacturing or efficacy; mid-cycle review comments; inspection results (BIMO, Form 483s); read-through from other products made at the same site.
- FDA precedent on the same surrogate or control design (for example RGX-121 rejected on a natural-history control plus a single heparan sulfate surrogate, while Denali was approved on CSF heparan sulfate). Name the closest precedent each way.
- Non-US regulators (EMA, MHRA, PMDA) if the filing or launch depends on them.

### 5. Catalyst timeline (dated table)
Data readouts, filing, FDA acceptance (~60 days after submission), PDUFA (priority = 8 months, standard = 12 months from submission), advisory committee, launch, medical conferences, earnings, J.P. Morgan conference (mid-January), tax-loss selling window (December), warrant or lockup expirations.

### 6. Commercial, IP and legal
- **Patients:** for rare diseases build a cohort model (prevalent patients at launch plus new diagnoses each year, diagnosis delay, newborn screening or not, how much treatment extends survival), not prevalence x share. Check company estimates against published epidemiology.
- **Label and revenue split:** likely label breadth; for marketed drugs, the share of revenue from each indication (for example PAH vs PH-ILD) and which share is at risk.
- **Price:** comparable drugs' list prices (for example Brineura for brain-delivered enzyme therapy), gross-to-net discount, ex-US price and launch timing.
- **Access and adoption:** payer step therapy (generics, Avastin or biosimilars first, which also means a sicker real-world population than in the trial); administration burden (surgical port, infusions, specialist centers); hospital pharmacy committees and fixed per-procedure payments; Medicare NTAP, 340B, Part B/D, IRA negotiation, most-favored-nation pricing, drug tariffs.
- **Competition:** approved and late-stage competitors, dosing and convenience differences. Me-too drugs can still sell well in very large markets (Kodiak lesson).
- **Launch analogs:** how comparable launches actually did vs forecasts (ultra-rare forecasts often miss, for example Kanuma).
- **Partner economics:** upfront, milestones, royalty rates owed out and owed in; royalties already sold to Royalty Pharma or others.
- **IP and exclusivity:** composition-of-matter expiry vs later formulation / method-of-use / salt patents (the later ones invite generic challenges); regulatory exclusivity (US biologic 12 years, new chemical entity 5 years, US orphan 7 years, EU orphan 10 years; verify); loss of exclusivity for current products.
- **Litigation:** patent suits, rulings and remedies, appeals, securities class actions.
- **Peak sales:** bear / base / bull range; for commercial-stage companies, the path to profitability (cost cuts, guidance).

### 7. Cash, dilution, capital structure
Cash vs quarterly burn and runway; at-the-market program or shelf; share-count trend; recent raises and their prices; convertibles, debt and maturities; warrants; likely timing of the next raise (often right after good news); non-dilutive sources (priority review vouchers ~$150-200M, royalty sales, partnering).
- **Hidden dilution and claims:** pre-funded warrants (count them as shares), warrants that become exercisable on a trial result, debt tranches conditional on milestones, debt covenants, royalty-financing liabilities (reported royalty revenue may be non-cash), authorized-share increases, option repricings.
- **Warning signs:** going-concern language, repeated raises at falling prices, a share count up several-fold, late filings, numbers that differ between the 10-K and 10-Q.
- **Per-share value after the next raise:** include the likely raise (size and price) before computing per-share targets. An active at-the-market program tends to cap rallies near events.
- **Failure floor:** (cash at the event - burn until then - liabilities) / fully diluted shares, plus a realistic value for what remains of the pipeline. This is the landing zone if the key event fails, and it sets put strikes and downside. Biotechs often trade below cash after a failure.

### 8. People and ownership (Shkreli lens)
- Management, CMO and CSO track records; prior failed programs; reverse splits; promotional behavior (TV appearances, "transformative" language); trial-design changes such as cutting the number of events; timing games around announcements.
- Credibility of inventors and scientific advisors.
- Ownership: are specialist biotech funds (RA Capital, Baker Bros, OrbiMed, Deerfield, BVF, Perceptive, RTW, etc.) long, or only index and arbitrage funds; specialist funds holding puts in 13F filings; insider buying and selling (buys only matter if past buys worked); short interest and borrow.
- Governance: related-party transactions (for example companies affiliated with the CEO being paid by the company), executive pay vs results, litigation and regulator actions, filing delays. Does management's guidance record hold up (past guidance vs results)?
- Board and M&A history: have the CEO or directors sold companies to big pharma before? Reported takeover talks (including failed ones) and which buyers would want the asset.
- Short-seller reports (for example Culper on PRAX): list each allegation and check it against filings, the trial registry and FDA communications.
- Earnings calls: listen for admissions by key opinion leaders and management (for example step-therapy comments, or conceding the drug works less well in some patients); these are often the best bear points.
- **Claims table** for any outside thesis (Shkreli, a streamer, a short seller, a sell-side note): claim | what the filings say | verdict (right / wrong / unverifiable). Rerun their math with correct inputs (share count, debt, R&D, competitor data).
- Source bias and record: does the source own the stock or puts; recent hits and misses (Shkreli missed on Capricor and Kodiak); building conviction by repeating a thesis is not evidence. Weigh outside bulls and bears by their specific arguments, not their conclusion.

### 9. Valuation
- 12-18 month scenario table (bear / base / bull with prices and probabilities). Report expected value, chance of loss, chance of -30% or worse, and score = (expected return - 3.7% cash yield) / standard deviation. Compare against the current focus-list scores.
- Long-term holds: 5-year median annual return and chance of beating an ~8%/yr index fund.
- Risk-adjusted NPV sanity check: peak sales x royalty or margin x multiple x approval probability + cash, vs EV.
- **What the price implies:** solve for the peak sales, approval odds or win probability the current price assumes, and say whether that is reachable.
- **Sum of the parts:** value per share for each asset and for cash, so one failure can be repriced quickly; what is left if the lead asset fails.
- **Strategic value:** what a buyer might pay (precedent deals, EV / peak-sales multiples, typical premiums) and a deal probability, kept separate from standalone value.
- **Street:** analyst target range, median and recent rating changes; context, not value.
- **Entry price:** break-even entry price, plus expected return and win probability across a range of entry prices.

### 10. Technicals and trading
50/200-day averages, RSI, support and resistance (prior bases, offering prices, gaps), volume and liquidity. For options: implied volatility, implied move vs historical moves, expected value of specific strikes, and strike choice that still pays if a bad result gets spun (Capricor lesson).
- **Why did it move?** Check in order: 8-K / press release, offering or at-the-market use, Form 4 insider sales, 13D/13G amendments by big holders, competitor or read-through news, analyst actions, and performance vs XBI. If nothing explains it, say so.
- **Event price patterns:** run-up into decision dates; sell-the-news after approval or after a big run; stock sales right after good news; drift lower in quiet stretches before a catalyst as funds trim. Check how this stock reacted to past readouts of similar size.
- **Odds of a pre-event move:** use realized volatility to estimate the chance of reaching a target price before the event.
- **Two lenses:** hold through the data vs sell into the run-up; give a plan for each.
- **Microcap liquidity:** float, average daily volume, bid/ask spread, share of float held by insiders and big funds. Reverse splits and gaps make chart support unreliable; use fundamental anchors (cash per share, failure floor) instead.
- **Squeeze risk** for bearish bets: short interest, borrow cost, a specialist fund owning a large share of the float (Kodiak lesson).
- **Options mechanics:** price off the bid/ask midpoint in illiquid chains; pick expiry from the realistic event date (for event-driven trials, the event accrual pace) plus a buffer.

### 11. Portfolio fit and rules
- Caps: any single name at most ~30%; any single binary event at most ~8-10%; keep a ~15% cash floor.
- Correlation: count biotech names with binary events in the same window as one bet. Sector risk can be hedged (for example XBI puts); single-event risk only by size.
- Sizing: position at most (loss you could accept) / (worst-case drop), for example -85% if both drugs are rejected; cross-check with half-Kelly from the scenario table.
- Opportunity cost: compare the score with the current focus list and say where the money comes from; enter in tranches tied to events or prices.
- Written rules before buying: thesis-break triggers, a sell target that does not get raised later (greed lesson), and no averaging down once the thesis has broken.
- Taxes: 30-day wash-sale window before and after (a loss washed into an IRA is lost permanently); current-year vs next-year bracket; harvest gains in low-income years and losses in high-income years.
- Cash-account limits: no shorting; in-the-money options must be sold before expiration.
- Disclose any business relationship between the AI model's developer and a company being discussed. If you work at the company, note insider-trading-policy considerations. End with "Not financial advice."

## Output template
1. **Verdict** (one or two sentences: buy / wait for a price / pass, and the key reason).
2. **Snapshot** (one line of numbers).
3. **Catalyst table** (date, event, what it means).
4. **Mechanism and precedents** (the precedent table, what is different this time, and the mechanism-only prior), then **Data** (bullets: the evidence, its weak points, and how it updates the prior).
5. **Approval / success odds** with reasons for and against.
6. **Cash and dilution** (runway, next likely raise).
7. **People and ownership** (bullets).
8. **Scenario table** with expected value and score, what the price implies, and the failure floor.
9. **Claims check** (when an outside thesis is involved).
10. **Plan**: entry tranches, size as % of account, exit rules, tax notes.
11. **Sources**.