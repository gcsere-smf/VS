# Common Telesales Process

## 1. Purpose and scope

The Common Telesales process defines a unified, data-driven way to decide which customers are contacted via telesales each week, and how those call lists are produced, governed, and monitored.

The key business objective is to increase long-term customer value while:

- strictly complying with legal and consent requirements,
- respecting contact frequency limits and previous customer interactions, and
- avoiding over-contacting households so that the telesales channel remains acceptable and effective in the long run.

This documentation is intended for both business stakeholders (sales, marketing, customer value management, legal) and technical stakeholders (data scientists, data engineers, BI, IT). It explains the end-to-end flow at a level that supports conceptual understanding and technical follow-up.

## 1.1 End-to-end process overview

The Common Telesales process consists of three main components.

1. Purchase propensity calculation (Databricks)
- Using data from the central data warehouse, a machine-learning model calculates a Purchase Propensity Score on customer level (customer_id level; one real person may have multiple customer_ids).
- Input data originates from several operational systems: CRM, Kayak billing, Braze, CDP, and in the future additional systems such as Google Analytics and other digital tools.
- Source data is stored in Snowflake and accessed from Databricks for modelling and scoring.
- Output is a scored customer base that can be filtered and prioritized in the next steps.

2. Weekly plan generation including household logic (Databricks)
- Once per week (Mondays), Databricks generates the weekly plan: the list of customers that may be called from Monday to Friday.
- A household_umbrella_id is calculated using graph-theory-based logic over identifiers: gedi, household_id, email, phone number, and door number (doorno).
- Customers connected via these identifiers are grouped under a common household_umbrella_id.
- The weekly plan guarantees that each household_umbrella_id appears at most once, so:
  - the same real person is not called multiple times through different customer_ids,
  - products that already exist in the household are excluded from the offer set.
- During weekly plan generation, the process applies:
  - legal and consent filters (opt-outs and PIA-approved rules),
  - business and frequency rules (to avoid over-contact and low-value calls), and
  - prioritization rules based on segment and Purchase Propensity Score.

3. Distribution to internal and external agencies (Databricks plus Snowflake)
- After weekly plan finalization, data is enriched with business and technical fields required by:
  - internal telesales teams,
  - external telesales agencies.
- This distribution step is implemented partly in Databricks and partly in Snowflake.
- Distribution deadline is Monday 15:00.

## 1.2 Legal, consent, and PIA framework

The Common Telesales process operates within a defined legal and compliance framework.

- Opt-out and consent data is stored in CRM and or Snowflake.
- During weekly plan generation, these are applied as hard filters (excluded entirely from call list).
- The exact list of consent and opt-out fields and interpretations is maintained in a dedicated consent field reference chapter.
- The full process is documented and approved under PIA (Privacy Impact Assessment).
- Filters and rules defined in PIA are implemented consistently across scoring, weekly selection, and distribution.
- Any change to these rules follows the same governance and approval process.

## 1.3 Business and frequency rules

To protect customer experience and preserve channel reputation, the process applies frequency caps and exclusion rules.

1. Contact frequency limits
- A customer (combination of customer_id and phone number) can be selected at most 2 times within 21 days.
- Within two weeks, the same customer-product combination (customer_id + phone number + product) cannot appear more than once.

2. Post-contact cooling periods
- After successful contact (correct person reached), the same product, and in some cases the same product family, is not offered again for one month from the last call.

3. Risk and quality filters
- Customers with payment problems in the last three years are excluded.
- Customers called at least 10 times without answer are excluded.
- Customers with phone number changes that lead to wrong-person contacts are excluded.
- Detailed implementation logic for these filters is documented in technical rule specifications.

## 1.4 Prioritization logic and Purchase Propensity Score usage

Weekly plan selection has two layers.

1. Eligibility layer
- Remove all customers failing legal, consent, or frequency rules.
- Remaining population forms the weekly eligible base.

2. Household-level prioritization layer
- Because each household_umbrella_id may appear at most once, segment hierarchy is used to select the best customer-product combination per household.

Segment hierarchy from highest to lowest:

1. S1 (retention segment)
2. JP (recent free-sample follow-up)
3. S2 (fresh passive customers)
4. J (free sample less than four months ago)
5. N (non-passive, no previous paid subscription)
6. S3 (last subscription ended at least 510 days ago)

Within a segment:

- For S1, JP, S2, J:
  - if multiple options exist within same household and segment, select the entry with highest standardized Purchase Propensity Score (z-score),
  - segment and business rules are generally more decisive than score.
- For N and S3:
  - score has strongest effect and more directly drives who enters target group.

As hierarchy fills households from top priority down, lower-priority segments (especially S3) compete for remaining unassigned households, making score impact greater there.

## 1.5 Geographic, channel, and product scope

1. Geography and customer type
- Finland only.
- B2C customers only.

2. Channel scope
- Outbound telesales and inbound telesales are both in scope.
- Alignment with digital, email, and SMS channels is ongoing, but those channels are not yet fully integrated.

3. Product scope
- Covers relevant business lines (news, SLS/Kids) except entertainment.

Included products:

AA, AE, AJ, AL, ET, EV, GK, GL, GR, HS, HSTE, JAN, JS, KAS, KK, KMV, LU, MK, MN, MT, NU, PS, RKS, SK, SKK, SUK, SYS, TD, TE, TL, TYR, US, VKO, VS.

Technically feasible but currently not used:

ALL, RUUT, SUP.

Examples of products not covered by this process:

ISTV, IS, RL.

Regional logic:

- Some products are regional.
- The process only offers products in valid customer regions.

## 1.6 Monitoring, reporting, and governance

1. Technical and compliance checks (Databricks)
- Databricks control reports verify:
  - filter behavior,
  - legal and PIA compliance,
  - business rule implementation (including frequency caps).
- Additional feedback from telesales agents and customer feedback loops is used for continuous refinement.

2. Business performance reporting (Power BI)
- Weekly plan reporting validates volumes and distributions by product, segment, and region.
- Additional Power BI reporting tracks:
  - target-group success rates (for example pull percentage),
  - business outcomes such as sales and revenue.

3. Ownership and development responsibilities
- Monikanavainen uusmyynti group owns overall process operation.
- Telesales group defines and prioritizes development needs (new rules, new segments, model improvements).

## 1.7 Operational reliability and reruns

To ensure weekly continuity:

- If Monday calculation fails, automatic email notification is sent to responsible owner.
- Owner runs manual rerun when needed.
- Hard cut-off for successful calculation, validation, and distribution is Monday 15:00.

## 1.8 Glossary

- customer_id: Technical customer identifier used by source systems and analytics.
- household_umbrella_id: Household-level identifier grouping related customer records.
- Purchase Propensity Score: Model score estimating purchase likelihood.
- z-score: Standardized score used for fair ranking within a segment.
- weekly plan: Final weekly list of callable customer-product records.
- PIA: Privacy Impact Assessment.
