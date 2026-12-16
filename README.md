<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B192E,100:1667A0&height=215&section=header&text=Brazilian%20E-Commerce%20Dashboard&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=Sales%20%7C%20Customer%20Experience%20%7C%20Operations&descSize=17&descAlignY=58" alt="Brazilian E-Commerce Dashboard" width="100%"/>
</p><h1 align="center">Olist E-Commerce Analytics</h1><p align="center">
  An interactive Power BI report exploring Brazilian marketplace performance from 2016 to 2018.
</p><p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/DAX-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="DAX"/>
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Power Query"/>
  <img src="https://img.shields.io/badge/Data%20Modeling-475569?style=flat-square" alt="Data Modeling"/>
</p><p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#dashboard">Dashboard</a> ·
  <a href="#analysis">Analysis</a> ·
  <a href="#recommendations">Recommendations</a> ·
  <a href="#data-and-methodology">Methodology</a> ·
  <a href="#getting-started">Getting Started</a>
</p>Overview
This project uses the Olist Brazilian E-Commerce dataset to evaluate sales performance, customer behaviour, payment preferences, seller activity and delivery efficiency.

The report is designed around two complementary views:
Report page	Business focus
Executive Overview	Headline KPIs, performance drivers and recommendations
Olist Store Analysis	Payment patterns, shipping time, customer ratings and sales trends
Key performance indicators
<table>
  <tr>
    <td align="center" width="33.33%"><h2>R$ 13.59M</h2><b>Revenue</b></td>
    <td align="center" width="33.33%"><h2>99K</h2><b>Orders</b></td>
    <td align="center" width="33.33%"><h2>R$ 137</h2><b>Average order value</b></td>
  </tr>
  <tr>
    <td align="center"><h2>96K</h2><b>Customers</b></td>
    <td align="center"><h2>33K</h2><b>Products</b></td>
    <td align="center"><h2>3K</h2><b>Sellers</b></td>
  </tr>
</table>Store analysis metric	Value
Total sales (payment value)	R$ 16.01M
Total profit (derived measure)	R$ 2.42M
Unique customers	96.096K
Sellers	3.094K
Sales in Distrito Federal	R$ 346,146.17
Metric definitions: Revenue uses item prices, while total sales uses payment values, which include amounts beyond item prices such as freight. The two measures are not directly interchangeable. Profit is a derived figure rather than a verified operating margin because the dataset does not contain cost data.

Dashboard
Executive Overview
<p align="center">
  <img src="https://github.com/user-attachments/assets/921ae359-978e-469d-b811-2cd17d2384e1" alt="Executive Overview page of the Power BI dashboard showing headline KPIs, insights and recommendations" width="100%" />
</p>Olist Store Analysis
<p align="center">
  <img src="https://github.com/user-attachments/assets/2e22bb0f-b44d-444d-98fa-a0b934b6fe95" alt="Olist Store Analysis page showing payments, shipping, reviews and monthly sales" width="100%" />
</p>Analysis
Sales performance
Monthly sales
```mermaid
xychart-beta
    title "Monthwise Total Sales (in millions)"
    x-axis [Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec]
    y-axis "Sales (M)" 0 --> 2.2
    bar [1.03, 1.10, 1.43, 1.61, 1.77, 1.67, 1.48, 1.97, 0.68, 0.80, 0.77, 1.10]
```
August records the highest aggregated monthly payment value (R$ 1.97M), followed by a September figure of R$ 0.68M. These figures combine calendar months across years: January–August includes 2017 and 2018, whereas September–December is mainly 2017. The apparent drop should therefore not be interpreted as a like-for-like decline.
Weekday vs. weekend payments
```mermaid
%%{init: {'theme':'base','themeVariables':{'pie1':'#1E90FF','pie2':'#FF6B35'}}}%%
pie showData
    title Share of Payment Value by Day Type (%)
    "Weekdays" : 77
    "Weekend" : 23
```
Weekdays contribute 77% of payment value, compared with 23% on weekends. On a per-day basis, an average weekend day generates roughly 75% of a weekday's payment value.
Customer experience
Shipping time and review score
```mermaid
xychart-beta
    title "Average Shipping Days by Review Score"
    x-axis ["1 star", "2 stars", "3 stars", "4 stars", "5 stars"]
    y-axis "Avg shipping days" 0 --> 25
    line [21, 17, 14, 12, 11]
```
One-star orders average 21 days of shipping time, compared with 11 days for five-star orders. The 10-day difference suggests a strong association between delivery speed and customer satisfaction.
Five-star orders by payment method
```mermaid
xychart-beta
    title "Orders with Review Score 5 (in thousands)"
    x-axis [credit_card, boleto, voucher]
    y-axis "Orders (K)" 0 --> 50
    bar [44, 11, 2]
```
Credit cards account for 44K five-star orders, compared with 11K for boleto and 2K for vouchers. These counts reflect payment-method popularity; satisfaction rates by method would require comparing each count against its respective total.
Operational performance
Average shipping time by category
```mermaid
xychart-beta
    title "Average Shipping Days by Category"
    x-axis [fashion_sport, pet_shop, dvds_blu_ray, electronics]
    y-axis "Days" 0 --> 15
    bar [10, 11, 12, 13]
```
The selected product categories average 10–13 days in shipping time, a narrower range than the difference between review-score groups.
Average payment vs. item price in São Paulo
Measure	Value
Average payment value	R$ 134.30
Average item price	R$ 106.87
Difference	R$ 27.43 (approximately 26%)
The difference may reflect freight and other amounts captured in the payment records. The report uses separate measures for payment value and item price.
Recommendations
Business area	Finding	Recommended action
Regional sales	São Paulo leads revenue contribution	Prioritise high-performing markets
Product mix	Health & Beauty is the top revenue category	Align inventory planning with demand
Payments	Credit card is the most popular method	Maintain a reliable card-payment experience
Order fulfilment	Delivered orders make up the majority	Monitor cancellations and unavailable orders
Delivery	Longer shipping times are associated with lower reviews	Improve slow fulfilment routes and seller performance
Demand	Weekdays generate 77% of payment value; customer activity trends upward overall	Test targeted weekend campaigns and track incremental demand
Seller performance	Performance varies across sellers	Support strong sellers and address underperformance
Data and methodology
Dataset
Attribute	Description
Source	Olist Brazilian E-Commerce Public Dataset
Coverage	Brazil, 2016–2018
Scale	Approximately 100K orders, 96K unique customers, 3K sellers and 33K products
Format	Nine anonymised relational CSV tables
Publisher	Olist
Data model
```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    ORDERS ||--o{ ORDER_PAYMENTS : "settled by"
    ORDERS ||--o{ ORDER_REVIEWS : receives
    PRODUCTS ||--o{ ORDER_ITEMS : "listed in"
    SELLERS ||--o{ ORDER_ITEMS : fulfills
    PRODUCTS }o--|| CATEGORY_TRANSLATION : "named by"
    CUSTOMERS }o--o| GEOLOCATION : "zip prefix"
    SELLERS }o--o| GEOLOCATION : "zip prefix"
```
Orders are linked to items, payments and reviews. Customer, seller, product, category and location tables provide supporting dimensions for geographic and product-level analysis.
Source table	Analytical purpose
orders	Order status, purchase and delivery dates
order_items	Products, sellers, item price and freight
order_payments	Payment types, instalments and values
order_reviews	Customer review scores and feedback
customers	Unique customers and locations
sellers	Seller distribution and performance
products	Product attributes and categories
geolocation	Geographic mapping by ZIP prefix
product_category_name_translation	English category names
Analytical workflow
```mermaid
flowchart LR
    A["CSV files"] --> B["Power Query"]
    B --> C["Data model"]
    C --> D["DAX measures"]
    D --> E["Power BI report"]
```
Stage	Implementation
Data preparation	Set data types, standardise fields, handle missing values and duplicates
Transformation	Translate categories, derive date attributes and calculate delivery duration
Modeling	Relate orders, items, payments, reviews and supporting tables
Measurement	Create DAX measures for sales, profit, order value and entity counts
Reporting	Build interactive visuals, KPI cards and slicers
Data quality and assumptions
- Time coverage: 2016 is sparse and 2018 is partial; use year-month comparisons for seasonality.
- Record grain: aggregate items and payments appropriately before joining them to orders to avoid inflated totals. Geolocation also requires deduplication by ZIP prefix.
- Customer identity: use customer_unique_id, rather than customer_id, for distinct customer counts.
- Order status: distinguish delivered orders from cancelled, unavailable and other statuses.
- Profit: the dataset does not include cost data; the reported profit is a derived measure, not a verified margin.
- Currency: monetary values are in Brazilian reais (BRL).
Getting started
Prerequisite: Power BI Desktop for Windows.
1. Clone or download this repository.
2. Download the nine CSV files from the Olist dataset on Kaggle and place them in the data/ folder.
3. Open Olist_Dashboard.pbix in Power BI Desktop.
4. If prompted, update the CSV locations under Transform data → Data source settings, then refresh the report.
Project structure
.
├── README.md
├── Olist_Dashboard.pbix
├── images/
│   ├── dashboard-overview.png
│   └── dashboard-store-analysis.png
└── data/                         # Downloaded CSV files
License and attribution
The source dataset is provided by Olist on Kaggle under CC BY-NC-SA 4.0. The project is intended for educational and portfolio use.
Author
Repalle Harshavardhan Reddy

GitHub · Email
