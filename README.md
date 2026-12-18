# E-commerce sales and order operations

Interactive browser edition of Rohan Salunke’s Power BI project. Open [the dashboard](https://rohan10902.github.io/ecommerce-sales-dashboard/) when GitHub Pages is enabled, or download index.html and open it locally.

## What the report shows

The 2020–2022 dataset covers 5,095 orders, 12,671 units and 1,082 distinct product names. Use the year selector to compare the sales mix and switch to Order operations to compare volume and status across six anonymized supervisors.

Intel led order sales at 18.76M. Samsung led volume at 2,965 units. The highest revenue brand and the highest volume brand differ, which matters when setting inventory priorities.

## Data checks

The original trend charts summed unit prices, producing 40,178,970. Multiplying each price by its quantity before aggregation reconciled monthly, quarterly, category and supervisor sales to 99,298,043. Order sales include every status. The source currency is unspecified.

## Implementation

The Power BI analysis is presented as a static HTML, CSS and JavaScript dashboard with precomputed aggregates. It works offline without credentials, external dependencies or a live Power BI connection. The source PBIX, names and individual orders are excluded. Each supervisor has a stable team label across years.

For GitHub Pages, publish the root of the main branch. No build is required.
