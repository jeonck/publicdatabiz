---
title: "HR, Labor Relations & Organizational Design"
weight: 2
description: "How early-stage data and AI companies should approach hiring, compensation and equity design, labor law compliance, and organizational design as they scale."
---

Hiring the first ten people at a data or AI startup is a founder-led, instinct-driven process. Hiring the next ninety is not — and companies that don't deliberately redesign HR, compensation, and organizational structure as they cross that line tend to hit a wall around Series A/B where founder-centric decision-making stops scaling. This page covers HR fundamentals for early teams, the specifics of Korean labor law compliance that catch technical founders off guard, and how to redesign the organization as it grows from founder-led to functional.

## Why It Matters

Labor compliance failures are disproportionately expensive relative to their apparent size: a single unpaid-overtime dispute or a botched severance calculation can trigger a Ministry of Employment and Labor investigation that examines your entire payroll history, not just the one complaint. On the talent side, data/AI companies compete for scarce ML engineers and data scientists against well-funded incumbents, which means compensation and equity design has to be both competitive and legally clean — badly structured stock options can create tax liabilities for the very employees you're trying to retain. And organizational design failures are silent until they aren't: a company that's still routing every technical decision through the founder at 80 employees isn't failing today, but it is guaranteed to fail at 150.

## Core Concepts

### Hiring and compensation design

Early hiring should optimize for people who can operate with minimal process, because minimal process is what you have. As the company grows past roughly 15-25 people, informal hiring (founder networks, referrals) stops covering the pipeline and a real recruiting function — job architecture, leveling, structured interviews — becomes necessary to keep hiring quality consistent. Compensation for data/AI talent typically blends base salary, a cash bonus tied to company or team milestones, and equity. In Korea, equity compensation for early employees is almost always structured as 스톡옵션 (stock options) rather than restricted stock, both because option grants are simpler to unwind for departing employees and because of tax treatment specific to certified venture companies (see below).

### Equity and stock option tax treatment

Korea gives outsized tax breaks to stock options granted by certified venture companies (벤처기업 인증) — a strong reason to pursue venture certification early (see the [Venture/Innobiz Certification & Government Grants](../venture-certification-government-grants/) page). Exercise profit on venture-company stock options is tax-exempt up to an annual cap of roughly KRW 200 million and a cumulative cap of roughly KRW 500 million; profit above that is taxed as ordinary income, which can run close to 49.5% at the top marginal rate without the exemption. The government extended this special taxation regime through the end of 2027, and separately allows venture-company option holders to spread withholding on exercise profit over up to five years rather than paying it all at once — both meaningfully de-risk equity comp for employees joining certified startups. Non-certified companies' option holders get none of this, which is a real, quantifiable reason to certify before your first meaningful option grants.

### Labor law compliance basics

Korea's standard workweek cap is 40 hours plus up to 12 hours of overtime, for a 52-hour ceiling — phased in by company size (300+ employees from July 2018, 50-299 from January 2020, 5-49 from July 2021) and applying to essentially all employers with five or more employees, with no grace period remaining since July 2021. Overtime is paid at 150% of ordinary wage; work between 10pm and 6am adds another 50%, so late-night crunch work by salaried engineers is not "just how startups are" — it is a wage liability if hours aren't tracked and compensated correctly, and Korean tech companies have been under increasing regulatory and media scrutiny for exactly this pattern. Severance pay (퇴직금) is mandatory for any employee with at least one year of continuous service, calculated as roughly 30 days' average wage per year of service, and must be paid within 14 days of the employee's last day absent a separate agreement — this applies even to voluntary resignations, which surprises many first-time Korean employers used to US-style at-will norms. National pension and health insurance contributions are shared roughly equally between employer and employee, with the pension contribution rate scheduled to rise incrementally from 9.5% (2026) toward 13% by 2033 — a cost curve worth modeling into long-run headcount plans.

### Organizational design as you scale

The classic progression is founder-led → functional → divisional/matrix. In the founder-led stage (roughly 1-20 people), the founder(s) are the primary decision-makers across product, engineering, and go-to-market, and this is appropriate — velocity matters more than process. Between 20-100 people, a functional structure (VP Engineering, Head of Data, Head of Sales, etc.) becomes necessary because no founder can stay in every technical and commercial decision; the key failure mode here is founders who delay this transition because they don't trust anyone else's judgment yet, which caps growth. Past 100-150 people, especially for companies serving multiple verticals or geographies (common for public-data and B2G-facing companies), a divisional or matrix structure that groups people around products or customer segments, not just functions, usually becomes necessary to keep decision-making close to the customer.

## Current Landscape (2025-2026)

The 52-hour cap has applied to all businesses with five or more employees since July 2021, with no small-employer grace period left to rely on; a temporary special-extended-work scheme allowing up to 64 hours with worker consent and government approval was introduced but is being scaled back, so founders should not plan around it as a durable compliance strategy. A presidential advisory body recommended in February 2026 that Korea reconsider the uniform cap and add limited exceptions for startups and national-strategic-technology R&D, and by mid-2026 the ruling party signaled openness to easing it for R&D roles in innovation zones — neither is enacted law yet, but both are worth tracking. Minimum wage rose to KRW 10,320/hour for 2026 (from KRW 10,030 in 2025), a modest but real increase that flows through to intern and junior-hire cost models. On the equity side, the extension of the venture-company stock option tax exemption through 2027 is a live policy tool worth using now — but usage has actually been declining industry-wide (grants fell from roughly 15,000 recipients in 2022 to under 11,000 in 2024), which policymakers and industry groups attribute partly to founders not understanding or not bothering to use the exemption, not to the exemption itself becoming less generous.

## Playbook

{{% steps %}}

### Step 1: Formalize offer letters and employment contracts from hire #1
Korean labor law requires written employment terms covering wages, working hours, and leave from the very first hire — verbal agreements are not compliant and are unenforceable in your favor in a dispute. Use a standard template reviewed by a labor attorney (노무사), not a generic downloaded contract.

### Step 2: Pursue venture certification before your first big option grant round
If you qualify, get 벤처기업 certification before granting meaningful stock options — the tax exemption applies going forward, not retroactively, so timing certification ahead of major hiring pushes materially changes what your equity is worth to recipients.

### Step 3: Build a time-tracking system that makes 52-hour compliance visible
Don't rely on trust or manager judgment. Implement clock-in/out or project time tracking so overtime, night work, and weekly totals are auditable — this protects both the company (from wage claims) and employees (from silent unpaid overtime).

### Step 4: Design a leveling and comp band structure before you need it
Once you're hiring more than one person per role per quarter, write down leveling criteria and comp bands. This prevents the common startup failure mode of wildly inconsistent offers negotiated ad hoc, which becomes a retention and morale problem within a year.

### Step 5: Plan the founder-to-functional transition deliberately
Around 20-30 employees, identify which functional leads need to own real decision rights (not just execution), and explicitly hand those off. Document the decision — a functional org chart that exists only informally invites confusion about who actually owns what.

### Step 6: Budget for severance and pension cost growth
Model 퇴직금 accrual and the rising pension contribution rate into multi-year headcount and burn projections, not just current-year payroll — these are legally mandatory costs that compound as tenure and headcount grow.

{{% /steps %}}

## Common Pitfalls

- **Assuming Korean employment is at-will.** It is not; termination without cause or proper severance exposes the company to real legal and reputational risk.
- **Granting stock options before venture certification when certification was achievable.** This permanently forfeits the tax exemption for that grant tranche.
- **Treating the 52-hour cap as advisory for "passionate" engineering teams.** Regulatory and media scrutiny of exactly this pattern in Korean tech has intensified, not eased.
- **Delaying the functional-organization transition out of founder control instinct.** This is the single most common cause of growth stalling between Series A and B in founder interviews and org-design research.
- **No written leveling/comp framework.** Ad hoc negotiated offers create internal pay inequity that surfaces expensively during the first real retention crisis.

## Key Resources

| Resource | What it provides |
|---|---|
| Ministry of Employment and Labor (고용노동부) | Official labor law text, workweek and wage regulations |
| 노무사 (certified labor attorney) | Contract review, compliance audits, dispute handling |
| Korea Venture Business Association (KOVA) | Venture certification guidance tied to option tax benefits |
| K-Startup / KISED | HR and organizational-design mentoring for scaling startups |

## References

- [As China's 996 culture spreads, South Korea's tech sector grapples with 52-hour limit, TechCrunch](https://techcrunch.com/2025/10/22/as-chinas-996-culture-spreads-south-koreas-tech-sector-grapples-with-52-hour-limit/)
- [South Korea's maximum working week to be reduced to 52 hours, Ius Laboris](https://iuslaboris.com/insights/south-koreas-maximum-working-week-to-be-reduced-to-52-hours/)
- [South Korea Urged to Revisit Uniform 52-Hour Workweek, UPI](https://www.upi.com/Top_News/World-News/2026/02/26/presidential-advisory-body-recommended-52-hour-workweek-exception/5071772153875/)
- [Understanding Labour and Employment Laws in South Korea, Acclime](https://korea.acclime.com/guides/employment-law/)
- [The Ultimate Guide to Payroll in Korea (2025-2026), Ian Labor Law Firm](https://www.ianhr.com/en/guidetopayrollinkorea/)
- [Article 16-3 (Stock Option of Venture Business), Korea Legislation Research Institute](https://elaw.klri.re.kr/eng_service/jomunPrint.do?hseq=32491&cseq=789732)
- [Startup Stock Option Grants Fall Nearly 30%: Korea's Need for Smarter Tax Incentives, KoreaTechDesk](https://koreatechdesk.com/startup-stock-option-grants-korea-tax-incentives)
- [10 Things Employers Should Know About Korean Labor Law, Littler](https://www.littler.com/news-analysis/asap/10-things-employers-should-know-about-korean-labor-law)
