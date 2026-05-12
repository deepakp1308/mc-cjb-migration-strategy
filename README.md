# Mailchimp · Classic Automations → Customer Journey Builder Migration Strategy

A standalone data-backed analysis answering a specific question: **how do we move the rest of Mailchimp's paid customers off Classic Automations and onto the Customer Journey Builder (CJB)?**

This page is intentionally separate from any email-editor analysis and does not draw comparisons to that migration. The single subject here is the automation product migration.

## What is in this dashboard
- The current global adoption split between CJB and Classic Automations among paid customers, with 12-month trend.
- Characteristics of each cohort: tenure, plan, contact size, and MRR.
- The CJB → Classic reverter cohort (people who tried the new product and went back), sized and profiled.
- Top cited and inferred reasons customers stay on Classic or revert from CJB.
- A parity backlog and sequenced migration strategy with risk and MRR exposure.

## Data sources
- `mc-business-intelligence.bi_aggregate.product_journey_monthly` — fresh today, segment-level CJB and Classic stage funnel (1_Unexplored, 2_Explore, 3_Try, 4_Establish, 5_Abandon).
- `mc-business-intelligence.bi_strategic_analytics.exit_survey_product_journey_data` — fresh today, user-level monthly stage codes by product (subset of paid users, used for cross-product cohort overlap).
- `mc-business-intelligence.bi_customer.am_users_info` — fresh today, user-level dimension table (plan, tenure, MRR, contact size, country).
- `mc-business-intelligence.bi_support_data.bi_zendesk` — last refreshed April 2025, support tickets for friction taxonomy (used cautiously due to staleness).

## Methodology, in one paragraph
Adoption splits and segment characteristics come from the aggregate monthly product-journey table for paid plans only (`package NOT IN ('free','free_monthly_plan_v0')`). Cross-product cohort overlap (who uses both, who reverted) is computed at the user level from the strategic-analytics journey table for April 2026, then joined to the user dimension for MRR, tenure, contact size, and plan. Reverter prevalence is extrapolated by applying the in-sample reverter rate to the global CJB Abandon population.

## Page
`index.html` is fully self-contained — open it locally or browse the live GitHub Pages version of this repo.
