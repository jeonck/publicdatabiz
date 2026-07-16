---
title: "Tax, Accounting & Valuation"
weight: 1
description: "A practitioner guide to startup tax structure, financial management, and technology/business valuation for data and AI companies, with Korea-specific detail on R&D credits and KIBO valuation."
---

Every data or AI startup eventually has to answer three unglamorous questions with real precision: how is the company taxed, are the books clean enough to survive due diligence, and what is the business actually worth. Founders who treat these as back-office chores until a term sheet or grant deadline forces the issue routinely lose weeks of runway to remediation. This page covers entity and tax fundamentals, day-to-day financial management discipline, and the valuation methods — including Korea's KIBO technology-valuation system — that determine how much equity you give up and how much non-dilutive capital you can access.

## Why It Matters

Tax and accounting decisions compound. An entity structure chosen for convenience at incorporation can block a foreign VC's investment two years later. Missing the paperwork to register an in-house R&D unit (전담부서/연구소) before spending on development means losing a 12-40% tax credit retroactively — Korean tax law generally does not allow you to claim R&D credits for expenses incurred before the unit was registered. On the fundraising side, investors, banks, and government evaluators all use different valuation logic: a VC wants a defensible comparables-based pre-money number, a bank or guarantee fund wants a KIBO or NICE technology-credit rating, and a grant reviewer wants a budget that matches the government's own cost-accounting categories. Getting these wrong doesn't just cost money — it costs credibility with every counterparty who reviews your numbers.

## Core Concepts

### Entity structure and tax basics

Most Korean data/AI startups incorporate as a 주식회사 (stock corporation), since it is the only structure most VCs, TIPS operators, and K-Startup programs will fund, and the only one compatible with stock options and SAFE/CB-style instruments in practice. Corporate income tax in Korea is tiered: roughly 9% on the first KRW 200 million of taxable income, 19% up to KRW 20 billion, 21% up to KRW 300 billion, and 24% above that, plus a local surtax of about 10% of the corporate tax due. VAT is a flat 10% on most goods and services, with standard quarterly/semiannual filing obligations.

Startups get meaningful relief on top of this baseline. The 창업중소기업 세액감면 (startup SME tax reduction) can cut corporate tax by 50-100% for a window of years depending on sector, founder age, and location — technology-intensive and youth-founded startups outside the Seoul metropolitan area get the most generous treatment. A 2026 revision tiered the reduction rate more finely within the capital region: startups founded from January 2026 still get a full 100% reduction outside the capital region, but within it the reduction falls to 75% for youth founders (age 15-34) versus just 25% for other founders, and to a flat 50% for either group inside Seoul's overcrowd-restriction zone (수도권과밀억제권역). Layered on top, R&D tax credits run about 12% for general SME R&D spend, rising to as much as 40% for SMEs working in "national strategic technologies" — a list that explicitly includes AI, semiconductors, quantum, and advanced biotech — with an additional incremental credit of up to 10%. In February 2026, the Ministry of Science and ICT finalized a revised Restriction of Special Taxation Act enforcement decree adding the cost of purchasing external data for AI model training to the R&D tax credit base — up to 50% for SMEs and 40% for larger firms, applied to qualifying R&D expenses incurred from January 1, 2026 — a direct response to how expensive licensed training data has become. Unused credits carry forward for up to 10 years, so a pre-revenue startup is not penalized for having no tax liability yet.

### Financial management practices

Clean books are a fundraising and grant-compliance asset, not just a compliance chore. Practices worth instituting from month one: monthly close with a real trial balance (not just a bank-balance check), a live cap table reconciled against your corporate register at every issuance, and — critically for any company touching government grants — cost segregation by project code. Korean government-funded R&D projects (국고보조금 과제) are audited against their own budget categories (인건비, 재료비, 외주용역비, etc.), and commingling grant-funded spend with general operating spend is one of the most common findings in government project audits, sometimes triggering clawback. Track burn rate and runway monthly, not quarterly; investors doing diligence will ask for a rolling 13-week cash flow and will discount your credibility if you can't produce one on short notice.

### Technology and business valuation methods

Three valuation families come up constantly:

**Discounted cash flow** (DCF) projects future free cash flows and discounts them to present value. For pre-revenue or early-revenue data/AI companies, DCF is fragile — small changes in terminal growth rate or discount rate swing the output wildly — but investors still expect founders to be able to build and defend one, especially for later-stage or Series B+ rounds.

**Comparables** (comps) value the company against observed multiples (revenue multiple, ARR multiple, or per-user value) from similar recently funded or acquired companies. This is the dominant method for early-stage SaaS and data-platform startups because it reflects what the market is actually paying, not a theoretical cash flow model.

**IP/technology-based valuation** is distinct from both, and central to the Korean funding ecosystem. Korea Technology Finance Corporation (KIBO, 기술보증기금) and NICE평가정보 run formal technology valuation and credit-rating processes that score a company's patents, know-how, and technical team against standardized rubrics, producing a technology credit grade used to size KIBO-guaranteed bank loans, support venture capital co-investment guarantees, and — for companies pursuing a 기술특례상장 (technology-exception KOSDAQ listing) — to satisfy the exchange's requirement for an independent technology assessment. KIBO has been expanding its AI- and big-data-based evaluation models and runs sector-specific programs (including a data/AI-focused venture camp) to speed up assessment for exactly the kind of company this site is written for.

## Current Landscape (2025-2026)

Three shifts matter right now. First, the AI-training-data deduction effective January 2026 makes data acquisition costs materially cheaper for any company licensing third-party datasets for model training — worth structuring data-purchase contracts to clearly itemize this cost separately from general software spend so it's auditable. Second, the "integrated investment tax credit" regime continues to fold multiple prior credit categories into a simplified structure through at least 2029 (2031 for semiconductors), with national-strategic-technology rates holding at up to 40% for SMEs — confirm current-year rates before modeling, since these are revisited annually in the tax law. Third, the grace period for companies graduating out of SME status (losing SME-only tax benefits as headcount/revenue grow) was extended from three to five years generally, and seven years for companies that list on KOSDAQ/KRX — a meaningful runway extension for scaling startups that used to face a tax-benefit cliff right when they needed capital most.

## Playbook

{{% steps %}}

### Step 1: Lock the entity structure early
Incorporate as a 주식회사 unless you have a specific reason not to (e.g., planning a US-parent flip for direct US VC investment). Confirm founders' equity split and vesting are documented in the shareholder agreement, not just verbally agreed — this becomes the seed for your cap table and every future valuation exercise.

### Step 2: Register your R&D function before you spend
File for 기업부설연구소 (in-house research institute) or 연구개발전담부서 (dedicated R&D department) status with the Korea Industrial Technology Association before significant R&D spend begins. This is a prerequisite for claiming R&D tax credits — you cannot retroactively apply it to prior spending.

### Step 3: Segregate accounting by funding source from day one
Set up your chart of accounts so grant-funded, investor-funded, and revenue-funded spend can be reported separately. Reconcile monthly. This single habit prevents most audit failures on government-funded projects.

### Step 4: Get an external technology valuation before you need one
Engage KIBO or a NICE평가정보 technology assessment ahead of a guarantee-loan application, VC co-investment guarantee, or KOSDAQ tech-listing track — not after a lender or exchange asks for it. The assessment itself takes weeks; starting early avoids becoming the bottleneck in a financing timeline.

### Step 5: Build both a comps model and a DCF for fundraising
Prepare a revenue/ARR-multiple comps table using recent comparable-stage funding data in your sector, and a basic DCF as a sanity check. Investors will probe both; internal consistency between them is more persuasive than either number alone.

### Step 6: Put tax and audit dates on a recurring calendar
Map out corporate tax filing (typically due three months after fiscal year-end), VAT filing, R&D credit claim deadlines, and any grant-specific audit windows. Missing a filing date forfeits credits that cannot be reclaimed later.

{{% /steps %}}

## Common Pitfalls

- **Spending on R&D before registering the R&D unit.** The credit cannot be claimed retroactively, and founders routinely lose a full year of eligible credits this way.
- **Commingling grant funds with general operating cash.** Government project audits specifically check cost-category compliance; a single mixed transaction can trigger a broader audit.
- **Treating DCF as gospel for an early-stage company.** Investors read an overconfident DCF with an aggressive terminal growth rate as a red flag about founder judgment, not a strength.
- **Waiting until a term sheet to get a technology valuation.** KIBO and NICE assessments take real calendar time; starting during due diligence delays closing.
- **Letting cap table and legal register drift apart.** Every stock option grant, SAFE conversion, or advisor grant must be reflected in both the internal cap table and the corporate registry — discrepancies are a common diligence killer.

## Key Resources

| Resource | What it provides | Link |
|---|---|---|
| National Tax Service (국세청) | Official corporate tax filing rules, credit/deduction guidance | [nts.go.kr](https://www.nts.go.kr) |
| KIBO (기술보증기금) | Technology valuation, guarantee-backed lending for tech SMEs | [kibo.or.kr](https://www.kibo.or.kr) |
| InvestKOREA | English-language summaries of Korean tax incentives for founders/investors | [investkorea.org](https://www.investkorea.org) |
| PwC Korea Tax Summaries | Plain-English corporate tax rate and credit reference, updated annually | [taxsummaries.pwc.com](https://taxsummaries.pwc.com) |

## References

- [Korea, Republic of - Corporate - Tax credits and incentives, PwC Tax Summaries](https://taxsummaries.pwc.com/republic-of-korea/corporate/tax-credits-and-incentives)
- [Incentives, InvestKOREA](https://www.investkorea.org/ik-en/cntnts/i-5006/web.do)
- [AI 학습용 데이터 구매비용도 연구개발 세액공제 대상에 포함, Ministry of Science and ICT via 대한민국 정책브리핑](https://www.korea.kr/briefing/pressReleaseView.do?newsId=156745696)
- [2026 Korea Startup Tax Incentives and Capital Market Support, Start Company Korea](https://www.startcompanykorea.com/posts/2026-korea-startup-tax-incentives-capital-market-support-foreign-founders/)
- [조세특례제한법 제6조 (창업중소기업 등에 대한 세액감면), 국가법령정보센터](https://www.law.go.kr/LSW//lsLawLinkInfo.do?chrClsCd=010202&lsId=001584&lsJoLnkSeq=900239530&print=print)
- [KIBO 기술보증기금 창업·투자](https://www.kibo.or.kr/vc/index.do)
- [법인세 공제·감면사항, National Tax Service](https://www.nts.go.kr/nts/cm/cntnts/cntntsView.do?cntntsId=7987&mi=6561)
