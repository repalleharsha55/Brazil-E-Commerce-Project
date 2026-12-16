<!-- ===================== BANNER ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24,30&height=260&section=header&text=Brazilian%20E-Commerce%20Dashboard&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Olist%20Sales%20and%20Operations%20Analysis%20%7C%20Power%20BI&descSize=20&descAlignY=58&animation=fadeIn" alt="Brazilian E-Commerce Dashboard banner" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=1E90FF&center=true&vCenter=true&width=640&lines=96K+Customers+%7C+99K+Orders+%7C+3K+Sellers;Interactive+Power+BI+Dashboard;Sales+%C2%B7+Customers+%C2%B7+Sellers+%C2%B7+Operations" alt="Typing animation: 96K customers, 99K orders, 3K sellers" />
</p>

<!-- ===================== BADGES ===================== -->
<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="DAX"/>
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Power Query"/>
  <img src="https://img.shields.io/badge/Data%20Modeling-6A5ACD?style=for-the-badge&logo=databricks&logoColor=white" alt="Data Modeling"/>
  <img src="https://img.shields.io/badge/Dataset-Olist-1E90FF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Olist dataset"/>
  <img src="https://img.shields.io/badge/Period-2016--2018-FF6B35?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Data period 2016 to 2018"/>
</p>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#key-metrics">Metrics</a> •
  <a href="#dashboard-preview">Preview</a> •
  <a href="#charts-and-analysis">Charts</a> •
  <a href="#insights-and-recommendations">Insights</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#dataset">Dataset</a> •
  <a href="#getting-started">Getting Started</a>
</p>

---

<a id="overview"></a>
## 📌 Overview

An **interactive Power BI dashboard** built on the **Olist Brazilian E-Commerce dataset** to analyze **sales, customer, seller, and operational performance** across Brazil between **2016 and 2018**.

The report has two pages:

| Page | Focus |
|------|-------|
| 🧭 **Executive Overview** | Headline KPIs, key insights, and business recommendations |
| 🏪 **Olist Store Analysis** | Payments, shipping performance, review scores, city and monthly trends |

---

<a id="key-metrics"></a>
## 🎯 Key Metrics

<table align="center">
  <tr>
    <td align="center"><h3>👥 96K</h3><b>Customers</b></td>
    <td align="center"><h3>🛍️ 33K</h3><b>Products</b></td>
    <td align="center"><h3>📦 99K</h3><b>Orders</b></td>
  </tr>
  <tr>
    <td align="center"><h3>🏬 3K</h3><b>Sellers</b></td>
    <td align="center"><h3>💰 R$ 13.59M</h3><b>Revenue</b></td>
    <td align="center"><h3>🧾 R$ 137</h3><b>Avg Order Value</b></td>
  </tr>
</table>

<details>
<summary><b>📊 Store Analysis KPIs (click to expand)</b></summary>
<br>

| KPI | Value |
|-----|------:|
| 👥 Total Unique Customers | **96.096K** |
| 💵 Total Profit | **R$ 2.42M** |
| 📈 Total Sales | **R$ 16.01M** |
| 🏬 Total Sellers | **3.094K** |
| 🗺️ Sales in Distrito Federal (DF) | **R$ 346,146.17** |

> **Why Revenue and Total Sales differ:** the Overview page reports *Revenue* (based on item price), while the Store Analysis page reports *Total Sales* (based on payment value, which also covers freight and instalment charges). They come from different measures, so the figures are not expected to match.

</details>

---

<a id="dashboard-preview"></a>
## 🖼️ Dashboard Preview

<details open>
<summary><b>🧭 Executive Overview</b></summary>
<br>
<p align="center">
  <img src="https://github.com/user-attachments/assets/921ae359-978e-469d-b811-2cd17d2384e1" alt="Executive Overview page of the Power BI dashboard showing headline KPIs, insights and recommendations" width="90%" />
</p>
</details>

<details open>
<summary><b>🏪 Olist Store Analysis</b></summary>
<br>
<p align="center">
  <img src="https://github.com/user-attachments/assets/2e22bb0f-b44d-444d-98fa-a0b934b6fe95" alt="Olist Store Analysis page showing payments, shipping, reviews and monthly sales" width="90%" />
</p>
</details>

---

<a id="charts-and-analysis"></a>
## 📈 Charts & Analysis

<details open>
<summary><b>📅 Monthly Sales (sum of payment value)</b></summary>

```mermaid
xychart-beta
    title "Monthwise Total Sales (in millions)"
    x-axis [Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec]
    y-axis "Sales (M)" 0 --> 2.2
    bar [1.03, 1.10, 1.43, 1.61, 1.77, 1.67, 1.48, 1.97, 0.68, 0.80, 0.77, 1.10]
```

**Takeaway:** sales build from January to a peak of **1.97M in August**, then fall to **0.68M in September**.

> **Read with care:** this view stacks the same calendar month across all years. January to August include both 2017 and 2018, while September to December are almost entirely 2017 (the dataset ends in 2018 and 2016 is sparse). The September drop therefore reflects **data coverage, not a real decline**. A Year × Month view separates the two.

</details>

<details>
<summary><b>💳 Weekday vs Weekend Payments</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'pie1':'#1E90FF','pie2':'#FF6B35'}}}%%
pie showData
    title Share of Payment Value by Day Type (%)
    "Weekdays" : 77
    "Weekend" : 23
```

**Takeaway:** weekdays account for **77%** of payment value and weekends for **23%**. Per day, that is roughly 15.4 points per weekday against 11.5 per weekend day, so a weekend day brings in about **three-quarters** of a typical weekday.

</details>

<details>
<summary><b>⭐ 5-Star Orders by Payment Type</b></summary>

```mermaid
xychart-beta
    title "Orders with Review Score 5 (in thousands)"
    x-axis [credit_card, boleto, voucher]
    y-axis "Orders (K)" 0 --> 50
    bar [44, 11, 2]
```

**Takeaway:** credit card leads among top-rated orders with **44K**. This mostly mirrors how customers pay overall, so it shows popularity of the method rather than higher satisfaction.

</details>

<details>
<summary><b>🚚 Shipping Days vs Review Score</b></summary>

```mermaid
xychart-beta
    title "Average Shipping Days by Review Score"
    x-axis ["1 star", "2 stars", "3 stars", "4 stars", "5 stars"]
    y-axis "Avg shipping days" 0 --> 25
    line [21, 17, 14, 12, 11]
```

**Takeaway:** faster delivery goes hand in hand with better reviews. 1-star orders average **21 days**, 5-star orders only **11 days**, a gap of nearly **10 days**.

</details>

<details>
<summary><b>📦 Average Shipping Days by Product Category</b></summary>

```mermaid
xychart-beta
    title "Average Shipping Days by Category"
    x-axis [fashion_sport, pet_shop, dvds_blu_ray, electronics]
    y-axis "Days" 0 --> 15
    bar [10, 11, 12, 13]
```

**Takeaway:** among the categories shown, averages span only **3 days** (10 to 13), so delivery time varies far more between review scores than between these categories.

</details>

<details>
<summary><b>🏙️ Average Payment vs Price in São Paulo</b></summary>

| Metric | Value (R$) |
|--------|-----------:|
| Average payment value | **134.30** |
| Average price | **106.87** |
| Difference | **27.43** (about 26% above price) |

**Takeaway:** customers pay noticeably more than the listed price, which likely reflects freight and instalment charges included in the payment value.

</details>

---

<a id="insights-and-recommendations"></a>
## 💡 Insights & Recommendations

<table>
<tr>
<td width="50%" valign="top">

### 🔍 Key Insights

- 🏙️ **São Paulo** has the highest revenue contribution among the states and cities analyzed.
- 💄 **Health & Beauty** is the leading product category by revenue.
- 💳 **Credit card** is the most commonly used payment method.
- ✅ **Delivered** orders account for the majority of orders.
- 📈 Customer activity shows an overall **upward trend**.
- 🚚 **Delivery speed drives satisfaction:** 1-star orders take about 21 days versus 11 for 5-star orders.
- 📆 **Weekdays carry 77%** of payment value.

</td>
<td width="50%" valign="top">

### ✅ Recommendations

- 🎯 Focus marketing efforts on **high-revenue regions**.
- 📦 Maintain inventory for **high-performing categories**.
- 🚨 Monitor **cancelled and unavailable** orders.
- 🤝 Support high-performing sellers and **improve lower-performing** ones.
- ⏱️ **Prioritize faster delivery**, especially for slow regions and sellers, to lift review scores.
- 📣 Time promotions for **weekends** to lift the quieter days.

</td>
</tr>
</table>

---

<a id="tech-stack"></a>
## 🛠️ Tech Stack

<details>
<summary><b>Tools & techniques used (click to expand)</b></summary>
<br>

| Tool / Skill | Purpose |
|--------------|---------|
| ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black) | Interactive dashboards and reports |
| ![DAX](https://img.shields.io/badge/DAX-0078D4?logo=microsoft&logoColor=white) | Measures and calculated columns |
| ![Power Query](https://img.shields.io/badge/Power%20Query-217346?logo=microsoftexcel&logoColor=white) | Data cleaning and transformation |
| ![Modeling](https://img.shields.io/badge/Data%20Modeling-6A5ACD) | Star-style relationships across tables |
| ![Visualization](https://img.shields.io/badge/Data%20Visualization-FF6B35) | Charts, KPI cards, slicers |

</details>

---

<a id="dataset"></a>
## 📚 Dataset

The analysis uses the **Olist Brazilian E-Commerce Public Dataset**, a real, anonymized commercial dataset released by [Olist](https://olist.com/), a Brazilian marketplace integrator that connects small and medium-sized merchants to major online sales channels. It covers the full order lifecycle, from purchase and payment through delivery and customer review.

### 🔖 Dataset at a Glance

| Attribute | Detail |
|-----------|--------|
| **Source** | [Olist Brazilian E-Commerce Public Dataset (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) |
| **Publisher** | Olist |
| **Coverage** | Brazil, 2016 – 2018 |
| **Scale** | ~100K orders, ~96K unique customers, ~3K sellers, ~33K products |
| **Files** | 9 relational CSV tables |
| **Privacy** | Customer and seller identifiers anonymized; partner names in review text replaced |
| **License** | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (non-commercial, attribution required) |

### 🧩 Data Model

<details open>
<summary><b>Entity-relationship diagram</b></summary>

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

`ORDERS` is the central fact table. `ORDER_ITEMS` carries the price and freight values, `ORDER_PAYMENTS` carries the payment value and method, and `ORDER_REVIEWS` carries the 1–5 satisfaction score.

</details>

### 🗃️ Table Catalog

<details>
<summary><b>Overview of the 9 source tables (click to expand)</b></summary>
<br>

| Table | Grain | Key fields | Used for |
|-------|-------|------------|----------|
| `orders` | One row per order | `order_id`, `customer_id`, `order_status`, purchase / approved / delivered / estimated timestamps | Order volume, status mix, delivery time |
| `order_items` | One row per item in an order | `order_id`, `product_id`, `seller_id`, `price`, `freight_value` | Revenue, price analysis, seller performance |
| `order_payments` | One row per payment instalment or method | `order_id`, `payment_type`, `payment_installments`, `payment_value` | Payment method and payment value analysis |
| `order_reviews` | One row per review | `review_id`, `order_id`, `review_score`, comment text, review dates | Customer satisfaction |
| `customers` | One row per customer record | `customer_id`, `customer_unique_id`, `zip_code_prefix`, `city`, `state` | Customer counts, geographic analysis |
| `sellers` | One row per seller | `seller_id`, `zip_code_prefix`, `city`, `state` | Seller distribution and performance |
| `products` | One row per product | `product_id`, `category_name`, weight and dimensions | Category analysis |
| `geolocation` | One row per zip prefix coordinate | `zip_code_prefix`, `lat`, `lng`, `city`, `state` | Mapping and regional analysis |
| `product_category_name_translation` | One row per category | Portuguese name, English name | Translating category labels |

</details>

<details>
<summary><b>🔑 Key business fields and values</b></summary>
<br>

| Field | Description | Typical values |
|-------|-------------|----------------|
| `order_status` | Stage of the order lifecycle | `delivered`, `shipped`, `canceled`, `unavailable`, `invoiced`, `processing`, `approved`, `created` |
| `payment_type` | Method used to pay | `credit_card`, `boleto`, `voucher`, `debit_card` |
| `review_score` | Customer satisfaction rating | `1` (worst) to `5` (best) |
| `price` | Item price in Brazilian reais | R$ |
| `freight_value` | Shipping cost per item | R$ |
| `payment_value` | Total amount paid per payment record | R$ |
| `customer_unique_id` | Identifies a returning customer across orders | Used for the unique-customer count |

</details>

### 🧹 Data Preparation Workflow

<details>
<summary><b>From raw CSV to report-ready model (click to expand)</b></summary>
<br>

```mermaid
flowchart LR
    A[📥 Raw CSVs<br/>9 tables] --> B[🧹 Power Query<br/>clean & transform]
    B --> C[🧩 Data Model<br/>relationships]
    C --> D[🧮 DAX<br/>measures]
    D --> E[📊 Power BI<br/>dashboards]
```

| Stage | Activities |
|-------|-----------|
| **Ingest** | Load the nine CSV files into Power BI through Power Query |
| **Clean** | Set data types, standardize text and date fields, handle nulls, remove duplicates |
| **Enrich** | Translate category names to English, derive date attributes (year, month, weekday / weekend), compute delivery duration |
| **Model** | Relate the tables on their keys to form the star-style model shown above |
| **Measure** | Create DAX measures for sales, profit, average order value, customer, order and seller counts |
| **Visualize** | Build KPI cards, slicers and charts for the two report pages |

</details>

### ⚠️ Data Considerations

<details>
<summary><b>Notes for interpreting the results (click to expand)</b></summary>
<br>

- **Partial coverage at the edges:** the 2016 data is sparse and the dataset ends in 2018, so month-level comparisons across years should be read with care (see the monthly sales chart).
- **One order, many rows:** an order can have several items, payments and, occasionally, reviews. Joining these tables without aggregating first can inflate totals.
- **Customer identity:** `customer_id` is assigned per order, so use `customer_unique_id` to count unique customers.
- **Order status matters:** cancelled and unavailable orders are included in the data, so state clearly whether a metric is filtered to delivered orders.
- **Geolocation duplicates:** the `geolocation` table holds many rows per zip prefix, so aggregate it to one row per prefix before relating it to customers or sellers.
- **No cost data:** Olist does not publish product or operating costs, so *Total Profit* is a derived measure and not a true margin. See its DAX definition in the `.pbix` file.
- **Currency:** all monetary values are in Brazilian reais (R$).

</details>

### 📜 License & Attribution

> The dataset is shared under **CC BY-NC-SA 4.0**. This repository is for educational and portfolio purposes only. All credit for the data goes to **Olist** and the original Kaggle publication.

---

<a id="getting-started"></a>
## 🚀 Getting Started

**Requirements:** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).

```bash
# 1. Clone the repository
git clone https://github.com/repalleharsha55/<repo-name>.git

# 2. Download the Olist dataset from Kaggle and place the CSVs in /data

# 3. Open the .pbix file in Power BI Desktop and refresh the data
```

If Power BI asks for file locations, point the data source to your local `data` folder (**Transform data → Data source settings**).

<details>
<summary><b>📁 Project structure</b></summary>

```text
.
├── README.md
├── images/
│   ├── dashboard-overview.png
│   └── dashboard-store-analysis.png
├── data/                  # Olist CSV files (not committed)
└── Olist_Dashboard.pbix   # Power BI report
```

</details>

---

## 👤 Author

<p align="center">
  <b>Repalle Harshavardhan Reddy</b><br><br>
  <a href="https://github.com/repalleharsha55"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="mailto:repalleharshavardhanreddy55@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <!-- Add your LinkedIn here:
  <a href="https://www.linkedin.com/in/your-profile"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  -->
</p>

<p align="center">⭐ If you found this project useful, consider giving it a star!</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24,30&height=120&section=footer" width="100%" alt="footer"/>
