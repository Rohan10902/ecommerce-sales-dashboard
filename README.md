# E-commerce sales and order operations

[Open the interactive dashboard](https://rohan10902.github.io/ecommerce-sales-dashboard/)

Across 5,095 orders, **Intel** led by order value at 18.76 million. **Samsung** sold the most units at 2,965. Use the year filter to see how the rankings changed.

[![Monthly order value for 2020–2022 combined. March led with 27.9 million.](assets/order-value.svg)](https://rohan10902.github.io/ecommerce-sales-dashboard/)

## Sales by year

| Year | Orders | Units sold | Order value |
| --- | ---: | ---: | ---: |
| 2020 | 1,646 | 4,142 | 32,319,599 |
| 2021 | 1,717 | 4,276 | 33,657,455 |
| 2022 | 1,732 | 4,253 | 33,320,989 |
| **Total** | **5,095** | **12,671** | **99,298,043** |

The source covers 1,082 distinct product names. Order value includes all order statuses. The source does not specify a currency.

## Why the sales totals disagreed

The original Power BI trend charts added unit prices and showed 40,178,970. That calculation counted a multi-unit order at the price of a single unit.

Multiplying unit price by quantity for each order brought the total to **99,298,043**. The monthly, quarterly, category and supervisor breakdowns all reconcile to that figure.

## Explore the report

- **Sales overview** compares monthly and quarterly sales, top brands and product categories.
- **Order operations** compares sales, units and order status across six anonymized supervisors.

The browser version uses HTML, CSS and JavaScript with aggregated data from the Power BI project. To run it offline, download [index.html](./index.html) and open it in a browser. No sign-in or installation is needed.
