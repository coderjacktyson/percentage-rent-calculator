# Calculate Percentage Rent

Percentage rent is a lease arrangement, common in shopping centers and other retail property, where part of the rent depends on how much the tenant sells. Instead of paying only a fixed monthly amount, the tenant pays a base rent plus an agreed percentage of sales, often only on sales above a threshold called the breakpoint. Landlords like the structure because they share in a successful store's growth, and tenants like it because the extra rent only appears when trading is strong enough to support it. This repository contains a small calculator built with plain HTML, CSS, and JavaScript. For a quick online version with the same method, try this [percentage rent calculator](https://percentagedecreasecalculator.com/percentage-rent-calculator/) and compare it with the examples below.

## What is percentage rent?

Percentage rent is rent calculated as a percentage of a tenant's gross sales. In many retail leases it sits on top of a fixed base rent and applies only to sales above a breakpoint, which is the sales level at which the percentage begins. A natural breakpoint is often set so that the percentage of sales at that level equals the base rent, but leases also use negotiated artificial breakpoints that are higher or lower. Some leases have no breakpoint at all, so the percentage applies to every sale from the first dollar. The percentage rate itself is negotiated by trade category: a high-margin jeweler might pay a different rate from a low-margin grocer, and restaurants, cinemas, and service businesses each have their own typical ranges. Because the calculation depends on reported sales, percentage-rent leases usually include reporting and audit clauses.

## Formula

When the lease has a breakpoint, the formula is:

**Percentage rent = (sales above the breakpoint) x percentage rate**

In symbols, if sales are S, the breakpoint is B, and the rate is r expressed as a decimal, percentage rent equals (S - B) x r, provided sales exceed the breakpoint. If sales are at or below the breakpoint, percentage rent is zero and only the base rent is due. When there is no breakpoint, the formula simplifies to sales x rate. For example, with sales of 500,000, a breakpoint of 300,000, and a rate of 5 percent, sales above the breakpoint are 500,000 - 300,000 = 200,000, and percentage rent is 200,000 x 0.05 = 10,000. Total rent for the period would then be the base rent plus this 10,000. Always convert the percentage rate to a decimal before multiplying: 5 percent becomes 0.05, not 5.

## Examples

Example one: a clothing store sells 500,000 in a year, its breakpoint is 300,000, and the rate is 5 percent. Sales above the breakpoint are 200,000, so percentage rent is 200,000 x 0.05 = 10,000 for the year. Example two: a cafe sells 420,000 with a breakpoint of 400,000 and a rate of 6 percent, giving (420,000 - 400,000) x 0.06 = 1,200. Example three: a kiosk has no breakpoint and pays 8 percent of all sales; on sales of 150,000 that is 150,000 x 0.08 = 12,000. Example four: a store sells 280,000 against a 300,000 breakpoint, so sales do not exceed the threshold and percentage rent is 0, leaving only the base rent. These examples show why two tenants with identical sales can owe very different percentage rent: the breakpoint and rate in the lease matter as much as the sales figure itself.

## How to use

Open `index.html` in any modern browser; no server, build step, or account is needed. Enter the tenant's gross sales for the period, the breakpoint from the lease (enter 0 if there is no breakpoint), and the percentage rate, then press the calculate button. The result shows the percentage rent due for that period, rounded to two decimal places. Check the calculator with the main example first: sales of 500,000, a breakpoint of 300,000, and a rate of 5 should return 10,000. Then enter your own lease figures, making sure the sales period matches the breakpoint period, since an annual breakpoint should not be compared with one month of sales. The code validates the inputs and treats sales below the breakpoint as zero percentage rent rather than a negative amount. You can copy the short calculation function into a spreadsheet or property-management workflow if you prefer.

## Common mistakes

The most common mistake is applying the percentage rate to all sales when the lease only charges it on sales above the breakpoint, which greatly overstates the rent. The reverse error also happens: subtracting a breakpoint that the lease does not contain. A second mistake is forgetting to convert the rate from a percent to a decimal, producing a result one hundred times too large. A third is mixing periods, such as comparing monthly sales with an annual breakpoint, or forgetting that some leases calculate percentage rent monthly with an annual reconciliation. A fourth is using net profit instead of gross sales; percentage rent is almost always based on gross sales as defined in the lease, with specific exclusions such as refunds, taxes collected, or gift-card sales that the lease may or may not count. Read the sales definition in the lease before relying on any calculation.

## FAQs

**What is a breakpoint in percentage rent?** It is the sales threshold above which percentage rent starts. Sales up to the breakpoint attract no percentage rent; sales above it are charged at the agreed rate.

**What is a natural breakpoint?** It is the sales level at which the percentage rate multiplied by sales equals the base rent. For base rent of 15,000 and a 5 percent rate, the natural breakpoint is 15,000 / 0.05 = 300,000.

**Is percentage rent paid instead of base rent?** Usually it is paid in addition to base rent, although some leases use percentage rent alone or a minimum rent against a percentage, whichever is greater.

**How often is percentage rent calculated?** Monthly, quarterly, or annually, depending on the lease, often with monthly estimates and a year-end reconciliation against audited sales.

## About this project

This project keeps the arithmetic transparent: three labelled inputs, simple validation, and one clear formula in JavaScript. Fork it to add base rent and total rent outputs, monthly and annual views, or a comparison of two lease offers side by side, while keeping the breakpoint logic exactly as described above.
