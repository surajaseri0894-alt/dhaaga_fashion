# Dhaaga Fashion Retail Dashboard (Power BI)

An interactive Power BI report that analyses sales, returns, products, geography, promotions and customer behaviour for a multi-country fashion retailer.

## Dashboard Pages

| # | Page | What it shows |
|---|------|---------------|
| 1 | **Sales & Returns** | Revenue, returns and return rate overview |
| 2 | **Category & Product Insights** | Top categories, revenue share, return rate by category, active SKUs |
| 3 | **Geographic Insights** | Revenue by country (map), top 10 cities by revenue, revenue growth % by country, customers and average spend per region |
| 4 | **Promotion Effectiveness** | Share of sales under promotion, promo vs regular revenue, promo lift and ROI |
| 5 | **Customer Behavior** | Total, new and repeat customers, AOV, average basket size, customers by segment, revenue from repeat customers |

Each page has slicers (date range, payment method, country, city) and a custom pink/purple theme (`Dhaaga_Theme.json`) with page background images.

## Data Model

| Table | Description |
|-------|-------------|
| `transactions` | About 6.4M invoice lines (sales and returns), 2023 to 2025 |
| `customer` | Customer details and segment (New / Repeat) |
| `products` | Product and category details |
| `stores` | Store, city, country, coordinates, standardised country name |
| `discounts` | Promotion start and end dates |
| `employees` | Employee details |
| `DateTable` | Calendar table |
| `measure` | Table that holds all DAX measures |

**Relationships:** `transactions` connects to `products` (Product ID), `stores` (Store ID) and `customer` (Customer ID).

**Countries:** United States, China, Germany, United Kingdom, France, Spain, Portugal.

## Key Measures (DAX)

- `Total Revenue`, `Line Revenue`: unit price x quantity x (1 - discount)
- `Total Returns`, `Return Rate %`, `Category Return Rate %`
- `Revenue Growth %`: month-over-month revenue growth
- `Revenue Share %`: category share of revenue
- `Total Customers`, `Repeat Customers`, `New Customers`, `Repeat Customer %`
- `AOV`, `Avg Basket Size`, `Avg Spend per Region`, `Customers by Region`
- `Discounted Revenue`, `% Sales Promoted`, `Promo Lift %`, `Promo ROI`

## Recent Chart Fixes

- **Revenue Growth % by Country (page 3):** the axis now shows Year and Month so years are no longer merged, and countries use the standardised country name.
- **Revenue from Repeat Customers (page 5):** replaced a missing measure with Total Revenue filtered to repeat customers.

## Known Issues / To Do

- About 61% of `transactions[Date]` values are blank, so monthly charts only reflect the rows that have a date. Check the column type and locale in Power Query.
- `DateTable[Date]` is not related to `transactions[Date]`. Create the relationship, then use `DateTable[YearMonth]` on the axis of the Revenue Growth % chart so the month-over-month measure works.
- Revenue is summed across CNY, EUR, GBP and USD without currency conversion. Per-country views are fine, but combined totals mix currencies.

## How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Download the `.pbix` file from this repository. It is stored with Git LFS, so use `git lfs pull` if you clone the repository.
3. Open the file in Power BI Desktop and refresh if prompted.

## Tools Used

- Power BI Desktop (DAX, data modelling, custom theme)

## Author

Suraj
