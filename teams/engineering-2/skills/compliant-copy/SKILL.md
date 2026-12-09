---
name: compliant-copy
description: Use before any CCG/Patriot Lending marketing or borrower-facing copy goes out, to check Reg Z trigger terms, NMLS/DRE IDs, Equal Housing, RESPA co-marketing, and guarantee/approval promises.
---

# Compliant-copy reviewer (CCG / Patriot Lending)

Run this checklist on every marketing or borrower-facing draft before it goes out: ads, flyers, websites, social posts, emails to borrowers or the public, co-branded pieces with a realtor, builder, or other settlement-service provider, and borrower education one-pagers that state credit terms.

This skill checks copy. It does not approve a loan, set a rate, or authorize a send.

Drafted by Scribe, reviewed by Ace, saved by Chief 2026-11-14.

## How to run a check

1. Work from the exact draft text, not a paraphrase.
2. Score each of the five items **PASS** or **FLAG**.
3. For every FLAG, quote the exact offending phrase and give a suggested fix.
4. If an item does not apply (for example, the piece is not co-branded), mark **PASS** and say why (N/A with reason).
5. Do not invent numbers, rates, or license IDs. Use only the IDs in item 2.
6. If a rule could not be confirmed at the source, mark **GAP** and do not guess.

Output shape:

```
Check: <short name of the piece>
Item 1 Reg Z / Reg N: PASS or FLAG — <exact phrase if FLAG, including 1026.24(i) and 12 CFR 1014.3 when they apply> — fix: <suggested language or "add required disclosures">
Item 2 IDs: PASS or FLAG — ...
Item 3 Equal Housing: PASS or FLAG — ...
Item 4 RESPA co-marketing: PASS or FLAG — ...
Item 5 No guarantee / fee wording: PASS or FLAG — ...
Overall: PASS only if every item is PASS; otherwise FLAG
```

---

## 1) Reg Z advertising trigger terms

Use the closed-end rule for mortgage ads (purchase, refinance, closed-end second). Use the open-end rule for HELOC / open-end home-secured ads. CCG's typical borrower-facing ads are closed-end credit secured by a dwelling, so start with **12 CFR 1026.24**. Use **12 CFR 1026.16** when the product is an open-end plan (including a HELOC subject to 12 CFR 1026.40).

Sources checked 2026-11-14:
- https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-C/section-1026.24
- https://www.consumerfinance.gov/rules-policy/regulations/1026/24/
- https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-B/section-1026.16

### Closed-end trigger terms — 12 CFR 1026.24(d)(1)

If the copy sets forth any of the following, it must also state the additional terms in 1026.24(d)(2):

- The amount or percentage of any downpayment. (d)(1)(i)
- The number of payments or period of repayment. (d)(1)(ii) — examples from the official interpretation: "48-month payment terms," "30-year mortgage."
- The amount of any payment. (d)(1)(iii) — examples: "$25 weekly," "$500,000 loan for just $1,650 per month."
- The amount of any finance charge. (d)(1)(iv)

Required additional terms, as applicable, 12 CFR 1026.24(d)(2):

- The amount or percentage of the downpayment.
- The terms of repayment, reflecting the repayment obligations over the **full term** of the loan, including any balloon payment.
- The "annual percentage rate," using that term (the abbreviation "APR" is allowed by the official interpretation), and, if the rate may be increased after consummation, that fact.

Official interpretation note (Comment 24(d)(1)-1.ii, on the CFPB 1026.24 page): statements such as "no downpayment" or "no trade-in required" do **not** trigger the additional disclosures under the downpayment prong. A payment amount such as "$2,100/mo" **does** trigger 1026.24(d)(1)(iii), even if the ad also says "$0 down" or "no money down."

### Rate stated must be accompanied by APR — 12 CFR 1026.24(c)

If an advertisement states a rate of finance charge, it shall state the rate as an "annual percentage rate," using that term. If the APR may be increased after consummation, the advertisement shall state that fact. For credit secured by a dwelling, the ad shall not state any other rate, except that a simple annual rate applied to an unpaid balance may be stated in conjunction with, **but not more conspicuously than**, the APR.

### Extra rules when the credit is secured by a dwelling — 12 CFR 1026.24(f)

If the ad states a simple annual rate and more than one simple annual rate will apply over the term, disclose each rate, the period each applies, and the APR, with equal prominence and in close proximity to the advertised rate. (f)(2).

If the ad states the amount of any payment, disclose the amount of each payment that will apply over the term (including any balloon), the period each applies, and, for a first lien, the fact that the payments do not include amounts for taxes and insurance premiums, if applicable, and that the actual payment obligation will be greater. (f)(3). Those payment-stream disclosures must be equally prominent and in close proximity to the advertised payment.

### Prohibited acts in ads for credit secured by a dwelling — 12 CFR 1026.24(i)

Wording verified 2026-11-14 against the eCFR text of 12 CFR 1026.24(i): https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-C/section-1026.24 (also on the CFPB 1026.24 page: https://www.consumerfinance.gov/rules-policy/regulations/1026/24/). These acts or practices are prohibited in advertisements for credit secured by a dwelling:

- **(i)(1) Misleading advertising of "fixed" rates and payments.** Using the word "fixed" to refer to rates, payments, or the credit transaction in an advertisement for variable-rate transactions or other transactions where the payment will increase, unless the stated conditions are met: for a variable-rate ad, the phrase "Adjustable-Rate Mortgage," "Variable-Rate Mortgage," or "ARM" appears before the first use of "fixed" and is at least as conspicuous as any use of "fixed," and each use of "fixed" to refer to a rate or payment is accompanied by an equally prominent and closely proximate statement of the time period for which the rate or payment is fixed and the fact that the rate may vary or the payment may increase after that period. Parallel conditions apply to stepped-rate (non-variable) ads where the payment will increase, and to ads that mix variable-rate and non-variable-rate products. See 12 CFR 1026.24(i)(1)(i)–(iii).
- **(i)(2) Misleading comparisons.** Making any comparison in an advertisement between actual or hypothetical credit payments or rates and any payment or simple annual rate that will be available under the advertised product for a period less than the full term of the loan, unless the advertisement includes a clear and conspicuous comparison to the information required under 12 CFR 1026.24(f)(2) and (3). If the ad is for a variable-rate transaction and the advertised payment or simple annual rate is based on the index and margin that will be used for later adjustments, it must also include an equally prominent statement in close proximity that the payment or rate is subject to adjustment and the time period when the first adjustment will occur. Flag teaser or hypothetical "save $X/month" or "compared with a typical payment of $Y" comparisons that omit those disclosures.
- **(i)(3) Misrepresentations about government endorsement.** Making any statement in an advertisement that the product offered is a "government loan program", "government-supported loan", or is otherwise endorsed or sponsored by any Federal, state, or local government entity, unless the advertisement is for an FHA loan, VA loan, or similar loan program that is, in fact, endorsed or sponsored by a Federal, state, or local government entity.
- **(i)(4) Misleading use of the current lender's name.** Using the name of the consumer's current lender in an advertisement that is not sent by or on behalf of the consumer's current lender, unless the advertisement discloses with equal prominence the name of the person or creditor making the advertisement and includes a clear and conspicuous statement that the person making the advertisement is not associated with, or acting on behalf of, the consumer's current lender.
- **(i)(5) Misleading claims of debt elimination.** Making any misleading claim in an advertisement that the mortgage product offered will eliminate debt or result in a waiver or forgiveness of a consumer's existing loan terms with, or obligations to, another creditor.
- **(i)(6) Misleading use of the term "counselor".** Using the term "counselor" in an advertisement to refer to a for-profit mortgage broker or mortgage creditor, its employees, or persons working for the broker or creditor that are involved in offering, originating or selling mortgages.
- **(i)(7) Misleading foreign-language advertisements (split-language).** Providing information about some trigger terms or required disclosures, such as an initial rate or payment, only in a foreign language in an advertisement, but providing information about other trigger terms or required disclosures, such as information about the fully-indexed rate or fully amortizing payment, only in English in the same advertisement.

### Teaser / promotional rates, and open-end "fixed"

- **Open-end "fixed":** 12 CFR 1026.16(f) — an ad may not refer to an APR as "fixed," or use a similar term, unless it specifies a time period the rate will be fixed and the rate will not increase during that period, or, if no period is given, the rate will not increase while the plan is open.
- **Teaser / discounted / promotional rates (closed-end dwelling):** if more than one simple annual rate will apply, 12 CFR 1026.24(f)(2) requires each rate, each period, and the APR, equally prominent and close. Official interpretation 24(c)-4 covers discounted variable-rate ads. A teaser comparison to a hypothetical or current payment also has to clear 1026.24(i)(2).
- **HELOC promotional rates and payments:** 12 CFR 1026.16(d)(2) and 1026.16(d)(6) — if an initial APR is not based on the index and margin used for later adjustments, state with equal prominence and in close proximity the period the initial rate will be in effect and a reasonably current APR using the index and margin. Promotional rates and payments need the promotional period and the post-promotional rate or payments.

### "Low rate" and terms that are not actually available

"Low rate," "low rates," or similar puffery is not itself a listed trigger term in 1026.24(d)(1). Still flag it when it is not accompanied by an APR, or when it implies a specific credit term that is not actually available. 12 CFR 1026.24(a) / 1026.16(a): if an ad states specific credit terms, it shall state only those terms that actually are or will be arranged or offered.

### Open-end / HELOC reminder — 12 CFR 1026.16

If an ad for a home-equity plan subject to 1026.40 states terms required under 1026.6(a)(1) or (a)(2), or the payment terms of the plan, it must also clearly and conspicuously state the loan fee that is a percentage of the credit limit and an estimate of other fees to open the plan, any periodic rate expressed as an APR, and the maximum APR that may be imposed in a variable-rate plan. 12 CFR 1026.16(d)(1). Balloon-payment and tax-implication rules are in 1026.16(d)(3) and (d)(4). Misleading "free money" language is barred by 1026.16(d)(5).

### Also check Regulation N — 12 CFR Part 1014 (Mortgage Acts and Practices — Advertising)

Verified 2026-11-14 from the eCFR: https://www.ecfr.gov/current/title-12/chapter-X/part-1014 and 12 CFR 1014.3: https://www.ecfr.gov/current/title-12/chapter-X/part-1014/section-1014.3

12 CFR 1014.3 makes it a violation to make any material misrepresentation, expressly or by implication, in any commercial communication, regarding any term of any mortgage credit product. Key prohibited misrepresentations include (the list in the rule is not exclusive):

- Interest, including how much interest is owed or whether unpaid interest is added to the amount due. 12 CFR 1014.3(a)
- The APR, simple annual rate, periodic rate, or any other rate. 12 CFR 1014.3(b)
- The existence, nature, or amount of fees or costs, including misrepresentations that no fees are charged. 12 CFR 1014.3(c)
- Variability of interest, payments, or other terms, including misrepresentations using the word "fixed." 12 CFR 1014.3(g)
- Comparisons between a rate or payment available for less than the full term and any actual or hypothetical rate or payment. 12 CFR 1014.3(h)
- Government affiliation or endorsement: that the provider is, or is affiliated with, a governmental entity, or that the product is a government benefit or is endorsed, sponsored by, or affiliated with any government or other program, including through formats, symbols, or logos that resemble those of such an entity. 12 CFR 1014.3(n)
- The source of the communication, including that it is made by or on behalf of the consumer's current mortgage lender or servicer. 12 CFR 1014.3(o)
- The consumer's ability or likelihood to obtain a mortgage credit product or term, including whether the consumer has been preapproved or guaranteed for the product or term. 12 CFR 1014.3(q)
- The availability, nature, or substance of counseling services or any other expert advice, including the qualifications of those offering the services or advice. 12 CFR 1014.3(s)

Score Reg N findings under Item 1 when the issue is an advertising misrepresentation (rates, fees, government affiliation, comparisons, "counselor"/counseling, current-lender name). Score them under Item 5 when the issue is a guarantee, preapproval, or "no fees" / "no cost to you" promise. Quote the exact phrase and the 1014.3 paragraph.

Scope note, quoted from 12 CFR 1014.1: this part "applies to persons over which the Federal Trade Commission has jurisdiction under the Federal Trade Commission Act." The CFPB issued the rule; do not treat this skill as a coverage opinion for a particular entity. 12 CFR 1014.5 also requires covered persons to keep copies of materially different commercial communications, and related product records, for 24 months.

---

## 2) IDs present

Required identifiers on CCG / Patriot Lending marketing and borrower-facing copy:

| What | Number | Who it belongs to |
|---|---|---|
| Individual MLO NMLS unique identifier | **240556** | John Cramer |
| Company NMLS unique identifier | **240626** | Cramer Consulting Group / Patriot Lending |
| CA DRE broker license | **01437002** | John / the CCG brokerage |

Source for the split: CA DRE public license record for broker 01437002, verified by Scout on 2026-11-14 (Staff). John's site and patriotlending.io show the same split. **FLAG any copy that calls 240626 John's individual number.** 240626 is the company number.

### California advertising / solicitation rules (checked 2026-11-14)

- Cal. Bus. & Prof. Code § 10235.5(a): a real estate licensee or mortgage loan originator shall not place an advertisement disseminated primarily in this state for a loan unless the Department of Real Estate number and the NMLS unique identifier under which the loan would be made or arranged are disclosed in the printed (or oral, for radio/TV) text. https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=10235.5
- Cal. Bus. & Prof. Code § 10236.4(a): every licensed real estate broker shall also display the license number on advertisements that solicit borrowers or potential investors; every mortgage loan originator shall also display that individual's NMLS unique identifier on advertisements that solicit borrowers. https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=10236.4
- Cal. Bus. & Prof. Code § 10140.6(b): first-point-of-contact solicitation materials must disclose the licensee's name, DRE license identification number, NMLS unique identifier if the licensee is an MLO, and the responsible broker's identity.
- DRE form RE 858 (Rev. 6/24), License Disclosure Requirements for Mortgage Advertising: for ads soliciting borrowers, disclose the 8-digit DRE license number of each licensee in the ad **and** of the broker, plus the NMLS unique identifier of each licensee in the ad **and** of the broker. Font size no less than the smallest font used in the advertisement. https://www.dre.ca.gov/files/pdf/forms/re858.pdf

DRE's advertising guidelines (RE 27, August 2020) also point to Bus. & Prof. Code §§ 10235.5 and 10236.4 and Commissioner's Regulation 2847.3 for the "Real estate broker, California Department of Real Estate" (or equivalent) licensure phrase. https://www.dre.ca.gov/files/pdf/re27.pdf

### NMLS Consumer Access convention

Point consumers to the public registry at **https://www.nmlsconsumeraccess.org/** so they can look up the unique identifiers.

**GAP:** The California sections checked on 2026-11-14 (BPC 10235.5, 10236.4, 10140.6, and DRE RE 858) require the unique identifier and the DRE number. They do not, in the text reviewed, require the nmlsconsumeraccess.org URL itself on the ad. Some other states do. Include the URL as CCG convention; do not treat a missing URL as a cited CA statutory violation unless a CA source is later found.

---

## 3) Equal Housing Opportunity statement / logo

Flag copy that is missing both an Equal Housing Opportunity logo (or equivalent insignia) and an Equal Housing Opportunity statement or slogan.

Official insignia, statement, and slogan are published in the Appendix to Subpart M of 24 CFR Part 200 (FHA Affirmative Fair Housing Marketing). Checked 2026-11-14: https://www.ecfr.gov/current/title-24/subtitle-B/chapter-II/subchapter-A/part-200/subpart-M/appendix-Appendix%20to%20Subpart%20M%20of%20Part%20200

- Slogan: "Equal Housing Opportunity."
- Official statement (quoted as published; see the note below): "We are pledged to the letter and spirit of U.S. policy for the achievement of equal housing opportunity throughout the Nation. We encourage and support an affirmative advertising and marketing program in which there are no barriers to obtaining housing because of race, color, religion, sex, or national origin."

HUD still publishes Equal Housing Opportunity graphics at https://www.hud.gov/contactus/hudgraphics

Discriminatory advertising is independently prohibited by **24 CFR 100.75** (Fair Housing Act implementing rule). It is unlawful to make, print, or publish an advertisement with respect to the sale or rental of a dwelling that indicates any preference, limitation, or discrimination because of race, color, religion, sex, handicap, familial status, or national origin. https://www.ecfr.gov/current/title-24/subtitle-B/chapter-I/part-100/subpart-B/section-100.75

**Note on the 1975 official statement:** the Part 200 appendix wording does not list handicap/disability or familial status, which 24 CFR 100.75 does list. Do not treat that quoted statement as a complete modern protected-class list. Prefer the slogan or logo plus a statement that tracks current protected classes, or the logo/slogan alone with no outdated class list.

**GAP:** 24 CFR 100.75(d) still refers readers to 24 CFR part 109 for advertising guidance. Part 109 (older HUD Fair Housing Advertising guidance, including the recommendation that all advertising of residential real estate for sale, rent, or financing contain an EHO logotype, statement, or slogan) is widely described as withdrawn. This draft did not retrieve a current, generally applicable CFR section that independently *mandates* the logo on every mortgage-broker advertisement. CCG practice is still to require the logo or statement on marketing and borrower-facing copy. FHA program rules and HUD's published insignia remain the cited sources for the artwork and wording.

---

## 4) RESPA Section 8 co-marketing — 12 CFR 1024.14

Applies when the copy is co-branded, co-advertised, or jointly paid with a realtor, builder, title company, or any other settlement-service provider, or when CCG would pay (or be paid) for marketing that could look like a referral fee.

Sources checked 2026-11-14:
- https://www.ecfr.gov/current/title-12/chapter-X/part-1024/subpart-B/section-1024.14
- https://www.consumerfinance.gov/rules-policy/regulations/1024/14/
- CFPB RESPA FAQs (Compliance Aid; last updated Oct. 7, 2020; read 2026-11-14): https://www.consumerfinance.gov/compliance/compliance-resources/mortgage-resources/real-estate-settlement-procedures-act/real-estate-settlement-procedures-act-faqs/

Rules to apply:

- **No thing of value for referrals.** 12 CFR 1024.14(b): no person shall give or accept any fee, kickback, or other thing of value pursuant to any agreement or understanding that settlement-service business involving a federally related mortgage loan shall be referred. "Thing of value" is broad and includes services at special or free rates and payment of another person's expenses. 12 CFR 1024.14(d).
- **Pay only for services actually performed, at a price reasonably related to market value.** 12 CFR 1024.14(c); 1024.14(g)(1)(iv); 1024.14(g)(2). If the payment "bears no reasonable relationship to the market value of the goods or services provided, then the excess is not for services or goods actually performed." The value of any referral / additional business **cannot** be counted in that market-value analysis. 12 CFR 1024.14(g)(2). The CFPB MSA FAQs repeat this: payments under a marketing services agreement are not prohibited if the marketing services are actually provided and the payments are reasonably related to the market value of those services only.
- **Do not defray the other party's expenses, and do not condition the arrangement on referrals.** "Normal promotional and educational activities" are permitted only if they are not conditioned on the referral of business and do not involve defraying expenses that the referral source would otherwise incur. 12 CFR 1024.14(g)(1)(vi). Paying a realtor's or builder's full ad cost, or more than CCG's fair share of a joint piece, is the fact pattern to flag.
- **Document the cost split and keep the records.** Each party should pay its proportional share of the actual cost, at fair market value, in proportion to its prominence / space in the piece (design, production, placement, and distribution). Write down the split, the invoice, who paid what, and how fair market value was determined. 12 CFR 1024.14(h) requires documents provided under this section to be retained for five years from the date of execution.

**GAP:** The exact phrase "each party pays its proportional share of the advertisement based on prominence" is the standard compliance method for meeting 1024.14(g)(2) and 1024.14(g)(1)(vi). It is not verbatim in the text of 12 CFR 1024.14. Cite the regulation and the CFPB MSA FAQs for the legal test (actual services, reasonable relationship to market value, no payment for referrals, no defraying of a referral source's expenses). Treat a missing written cost-split as a FLAG on co-branded work even though the "proportional share" wording itself is practice, not a quoted CFR sentence.

If the piece is CCG-only (no co-brand, no joint payor), item 4 is **PASS (N/A — not co-branded)**.

---

## 5) No guarantee or approval promises; John's fee wording

Flag, and do not ship, any of the following (and close variants):

- "guaranteed approval"
- "everyone qualifies" / "everyone is approved"
- "pre-approved" or "pre-approval" without a stated basis (a real pre-approval or pre-qualification that actually exists for that person)
- "no credit check"
- "lowest rate guaranteed" / "best rate guaranteed"
- "no fees" / "no cost to you" as a claim that the mortgage has no cost to the consumer

Also flag language that promises an outcome the file has not earned: "you're approved," "this is pre-approved financing," "we guarantee this rate," "we can get anyone qualified."

These overlap Regulation N. 12 CFR 1014.3(q) prohibits material misrepresentations about whether the consumer has been preapproved or guaranteed for a mortgage credit product or term; 12 CFR 1014.3(c) covers misrepresentations that no fees are charged; 12 CFR 1014.3(s) covers counseling services or expert advice. Cite those paragraphs when they apply. Verified 2026-11-14: https://www.ecfr.gov/current/title-12/chapter-X/part-1014/section-1014.3

**John's fee rule (2026-11-12, his words, sourced in `/workspace/state/pellegrino_options_2026-11-12.md`):** tell the client the fee up front. **Never say "the lender pays me" or "no cost to you."** The fee affects the rate; the client is paying it. On the Loan Estimate, point them to **Section A**. Section A is CCG and the lender — that is what they are shopping. Taxes, insurance, and the other non-A charges are not the CCG fee.

Suggested replacement language, in plain words: "Here is our fee. It is in Section A of the Loan Estimate, with the lender's charges. That is what you are shopping. The fee is reflected in the rate; it is not a free service from the lender."

---

## Three sample checks (EXAMPLE DATA ONLY)

The copy below is made-up example data for reviewer training. It is not a real ad, not a real client, and not a real realtor. Do not treat the names, numbers, or addresses as facts about any CCG file.

### Sample 1 — EXAMPLE ad that triggers Reg Z

**EXAMPLE copy (labeled example data):**

> "Buy now with $0 down and payments of $2,100/mo! Low rate, 30-year fixed. Save $800 a month compared with a typical $2,900 payment. Patriot Lending — your approval is as good as done."
> — EXAMPLE only; not a real advertisement.

**Check: Example 1 — '$0 down, $2,100/mo' ad**

- Item 1 Reg Z: **FLAG** — exact phrases: "$0 down and payments of $2,100/mo," "Low rate," "30-year fixed," "Save $800 a month compared with a typical $2,900 payment." The payment amount is a trigger term under 12 CFR 1026.24(d)(1)(iii); "30-year" is a period of repayment under 1026.24(d)(1)(ii). Official interpretation 24(d)(1)-1.ii says a "no downpayment" statement does not by itself trigger the downpayment prong, but that does not save this ad, because the payment amount and the 30-year term already trigger 1026.24(d)(2). The ad is missing the APR (using that term), a statement of whether the APR may increase after consummation, full-term repayment terms equally prominent to "$2,100/mo," and, for a first-lien payment ad, the 1026.24(f)(3) taxes-and-insurance caveat. "Low rate" has no APR and is not an actually stated available rate under 1026.24(c) / 1026.24(a). "Fixed" is acceptable for a true fixed-rate product, but only if the product is in fact fixed for the full term; if this is an ARM or a payment that will increase, 1026.24(i)(1) is also violated. The "Save $800 a month compared with a typical $2,900 payment" line is a comparison to a hypothetical payment, with no 1026.24(f)(2) and (3) disclosures, and is a FLAG under 12 CFR 1026.24(i)(2) and under Regulation N, 12 CFR 1014.3(h). — **Fix:** Either remove the payment, down-payment figure, term, and hypothetical comparison, or keep the payment terms and add, with equal prominence and in close proximity, a representative example: down payment, the number and amount of each payment over the full term (and any balloon), the APR using that term, whether the APR can increase, and that the payment does not include taxes and insurance and the actual obligation will be greater. Any comparison to another payment or rate must include a clear and conspicuous comparison to the 1026.24(f)(2) and (3) information. State a simple annual rate only in conjunction with, and not more conspicuously than, the APR. Drop "low rate" or replace it with the actual APR.
- Item 2 IDs: **FLAG** — no NMLS or DRE numbers appear. — **Fix:** Add individual NMLS 240556 (John), company NMLS 240626 (CCG / Patriot Lending), CA DRE 01437002, and the NMLS Consumer Access URL https://www.nmlsconsumeraccess.org/.
- Item 3 Equal Housing: **FLAG** — no Equal Housing Opportunity logo, statement, or slogan. — **Fix:** Add the Equal Housing Opportunity logo or the slogan "Equal Housing Opportunity."
- Item 4 RESPA co-marketing: **PASS (N/A — not co-branded).**
- Item 5 No guarantee / fee wording: **FLAG** — exact phrase: "your approval is as good as done." That is an approval promise. — **Fix:** Delete it. Replace, if needed, with "This is an advertisement, not a loan approval or a rate quote. Any loan depends on your documents and the lender's review."
- **Overall: FLAG**

### Sample 2 — EXAMPLE co-branded realtor flyer missing cost split and EHO

**EXAMPLE copy (labeled example data):**

> "Alex Rivera, Example Realty, and John Cramer, Patriot Lending, present: Open House, 123 Example Lane. Ask Alex about financing — John can get you into a home. Call us today."
> No cost-split notation. No Equal Housing logo. No NMLS or DRE numbers.
> — EXAMPLE only; not a real flyer, not a real realtor, not a real property.

**Check: Example 2 — co-branded realtor flyer**

- Item 1 Reg Z: **PASS** — no down payment, payment amount, term, finance-charge amount, or rate is stated, so 12 CFR 1026.24(d) and (c) are not triggered. (If a later version adds payments or a rate, re-run item 1.)
- Item 2 IDs: **FLAG** — no individual NMLS 240556, company NMLS 240626, or CA DRE 01437002. A loan-related first-point-of-contact / borrower-solicitation flyer needs them under BPC 10235.5, 10236.4, and 10140.6, and DRE RE 858. — **Fix:** Add all three IDs, in a font no smaller than the smallest type on the flyer, plus https://www.nmlsconsumeraccess.org/.
- Item 3 Equal Housing: **FLAG** — no Equal Housing Opportunity logo, statement, or slogan. — **Fix:** Add the logo or the slogan "Equal Housing Opportunity."
- Item 4 RESPA co-marketing: **FLAG** — the flyer is co-branded with a realtor and has no documented cost split. Under 12 CFR 1024.14(b), (g)(1)(vi), and (g)(2), CCG may not defray the realtor's advertising expense or give a thing of value for referrals; any payment must be reasonably related to the market value of the marketing actually received, not to referral volume. — **Fix:** Do not use the flyer until each party pays its proportional share of the fair-market cost (design, printing, and placement) based on prominence and space, the split is written down with the invoice, and the arrangement is not conditioned on referrals. If CCG did not pay, and the realtor absorbed CCG's share, that is the fact pattern to stop.
- Item 5 No guarantee / fee wording: **FLAG** — exact phrase: "John can get you into a home." That reads as an outcome promise. — **Fix:** Replace with "John can talk with you about mortgage options. Any loan depends on your documents and lender review."
- **Overall: FLAG**

### Sample 3 — EXAMPLE social post with 'guaranteed approval' and 'the lender pays my fee'

**EXAMPLE copy (labeled example data):**

> "Guaranteed approval this week. No credit check. Government loan program. And the lender pays my fee — no cost to you. DM me! — John Cramer, Patriot Lending"
> — EXAMPLE only; not a real post.

**Check: Example 3 — social post**

- Item 1 Reg Z: **FLAG** — exact phrase: "Government loan program." No payment, down payment, term, finance-charge amount, or rate is stated, so 12 CFR 1026.24(d) and (c) are not triggered, but 12 CFR 1026.24(i)(3) prohibits stating that the product is a "government loan program" or "government-supported loan," or is otherwise endorsed or sponsored by a government entity, unless the ad is for an FHA, VA, or similar loan program that is in fact endorsed or sponsored by that entity. The same phrase is a FLAG under Regulation N, 12 CFR 1014.3(n). — **Fix:** Delete "Government loan program." If the product is actually an FHA or VA loan, say that plainly (for example, "FHA loan") and do not imply a general government endorsement.
- Item 2 IDs: **FLAG** — the post names John and Patriot Lending but omits individual NMLS 240556, company NMLS 240626, and CA DRE 01437002. Electronic-media ads and first-point-of-contact solicitations are covered by BPC 10140.6 / 10235.5 / 10236.4 and DRE RE 858. — **Fix:** Add the three IDs and https://www.nmlsconsumeraccess.org/. Do not list 240626 as John's individual number.
- Item 3 Equal Housing: **FLAG** — no Equal Housing Opportunity logo, statement, or slogan. — **Fix:** Add "Equal Housing Opportunity" to the post or the linked profile/bio that the post uses as its required disclosure location, and keep the logo or slogan on the destination page.
- Item 4 RESPA co-marketing: **PASS (N/A — not co-branded).**
- Item 5 No guarantee / fee wording: **FLAG** — exact phrases: "Guaranteed approval," "No credit check," "the lender pays my fee," "no cost to you." The first two are approval / underwriting promises. "Guaranteed approval" is also a FLAG under Regulation N, 12 CFR 1014.3(q) (misrepresentation that the consumer has been guaranteed for a product or term). "no cost to you" is also a FLAG under 12 CFR 1014.3(c) (misrepresentation that no fees are charged). The last two phrases also violate John's 2026-11-12 fee rule: the client's rate carries the fee; never say the lender pays the broker or that the service is at no cost to the client. — **Fix:** Delete all four phrases. Replace with: "I can review your options. This is not an approval or a rate quote. Our fee is disclosed up front and appears in Section A of the Loan Estimate, with the lender's charges. That is what you shop. The fee is reflected in the rate."
- **Overall: FLAG**

---

## Sources (checked 2026-11-14, America/Los_Angeles)

- 12 CFR 1026.24 (Reg Z, closed-end advertising), eCFR: https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-C/section-1026.24
- 12 CFR 1026.24 plus official interpretations, CFPB: https://www.consumerfinance.gov/rules-policy/regulations/1026/24/
- 12 CFR 1026.16 (Reg Z, open-end / HELOC advertising), eCFR: https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-B/section-1026.16
- 12 CFR 1026.24(i) wording re-verified 2026-11-14 from eCFR: https://www.ecfr.gov/current/title-12/chapter-X/part-1026/subpart-C/section-1026.24
- 12 CFR Part 1014 (Regulation N, Mortgage Acts and Practices — Advertising), eCFR, verified 2026-11-14: https://www.ecfr.gov/current/title-12/chapter-X/part-1014
- 12 CFR 1014.3 (Reg N prohibited representations), eCFR, verified 2026-11-14: https://www.ecfr.gov/current/title-12/chapter-X/part-1014/section-1014.3
- 12 CFR 1024.14 (RESPA Section 8 / Regulation X), eCFR: https://www.ecfr.gov/current/title-12/chapter-X/part-1024/subpart-B/section-1024.14
- 12 CFR 1024.14, CFPB: https://www.consumerfinance.gov/rules-policy/regulations/1024/14/
- CFPB RESPA FAQs, including Marketing Services Agreements (updated Oct. 7, 2020; read 2026-11-14): https://www.consumerfinance.gov/compliance/compliance-resources/mortgage-resources/real-estate-settlement-procedures-act/real-estate-settlement-procedures-act-faqs/
- 24 CFR 100.75 (discriminatory advertisements): https://www.ecfr.gov/current/title-24/subtitle-B/chapter-I/part-100/subpart-B/section-100.75
- 24 CFR Part 200, Appendix to Subpart M (Equal Housing Opportunity insignia, statement, slogan): https://www.ecfr.gov/current/title-24/subtitle-B/chapter-II/subchapter-A/part-200/subpart-M/appendix-Appendix%20to%20Subpart%20M%20of%20Part%20200
- HUD Equal Housing Opportunity graphics: https://www.hud.gov/contactus/hudgraphics
- Cal. Bus. & Prof. Code § 10235.5: https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=10235.5
- Cal. Bus. & Prof. Code § 10236.4: https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=10236.4
- Cal. Bus. & Prof. Code § 10140.6: https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=BPC&sectionNum=10140.6
- DRE RE 858 (Rev. 6/24), License Disclosure Requirements for Mortgage Advertising: https://www.dre.ca.gov/files/pdf/forms/re858.pdf
- DRE Real Estate Advertising Guidelines (RE 27, August 2020): https://www.dre.ca.gov/files/pdf/re27.pdf
- NMLS Consumer Access: https://www.nmlsconsumeraccess.org/
- NMLS IDs 240556 (individual) and 240626 (company), CA DRE 01437002: Scout's 2026-11-14 check of the CA DRE public record for broker 01437002.
- John's fee rule (2026-11-12): `/workspace/state/pellegrino_options_2026-11-12.md`

## GAP list

1. **EHO logo mandate:** No current, generally applicable CFR section was retrieved that independently requires the Equal Housing logo on every mortgage-broker ad. 24 CFR 100.75(d) still points to part 109, which this draft did not retrieve as a current regulation. Practice requirement stands; legal mandate beyond FHA program rules is a GAP.
2. **NMLS Consumer Access URL in California:** Convention, not a cited CA statutory requirement in the sections checked. Other states require the URL; CA sources checked require the unique identifier and DRE number.
3. **RESPA "proportional share" wording:** The fair-market-value and no-defraying-expenses tests are in 12 CFR 1024.14 and the CFPB MSA FAQs. The exact "pay in proportion to prominence" formula is compliance practice, not a quoted sentence of the CFR.
4. **This skill is not legal advice** and was not reviewed by counsel. Ace reviewed 2026-11-14; Chief saves.

## Review log

Ace review 2026-11-14 ~9:53 AM PT: notes merged by Scribe.

Saved by Chief 2026-11-14.
