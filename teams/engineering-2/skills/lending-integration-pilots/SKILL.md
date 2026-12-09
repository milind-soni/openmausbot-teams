---
name: lending-integration-pilots
description: Pilot borrower handoffs through existing lending tools.
---
# Lending Integration Pilots

Use this workflow to test the shortest path from borrower review to an existing lender submission channel. Use synthetic data for the pilot and keep lender examples as references for steps that can work across partners.

## When to Use

- “Connect what we already use,” “fastest first,” or “run a synthetic borrower through it.”
- The user asks which vendor credentials are needed for the first lending integration test.

## Procedure

1. Inventory the current loan origination system, pricing engine, credit and verification approvals, and lender submission channels. Compare partner walkthroughs for reusable steps. Select the first test route by compatibility with the existing stack, including the borrower's choice of receiving lender in the handoff design.
2. Export a fabricated purchase application from Calyx Zenly as MISMO 3.4 XML and import it into a fresh test case. Check borrower and co-borrower, income, assets, liabilities, property, loan amount, and purpose. Record any re-entry the workflow requires.
3. Show the borrower the selected lender and the exact package before sharing. Test that sharing is blocked before authorization and that changing the lender or package version requires fresh authorization. Treat credit and disclosures as separate steps in the existing lender workflow.
4. Test the existing pricing route in Zenly under **Services → Pricing**, starting with LoanSifter when access is available. Record populated inputs, manual entry, and the dated quote's rate, points, fees, and lock period.
5. Use the selected lender's authorized test route or approved demo. Record what it accepts, how receipt is confirmed, and how a returned condition is tracked. List the account access or credentials needed by build stage and prioritize improvements based on observed gaps.

## Pitfalls

- Keep the simulation, vendor test, and live submission statuses explicit, since each provides different evidence about readiness.
- Reuse existing imports, pricing, and submission channels first, since the pilot should expose the specific gaps worth building around.

## Verification

For a vendor pilot, capture the field round-trip results, the authorization record, the test quote, and the lender's receipt or condition. If only the simulation ran, report its results and identify the vendor checks still pending.
