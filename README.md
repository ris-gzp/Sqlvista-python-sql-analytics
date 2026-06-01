<div align="center">

<h1>🔍 SQLVista — Inventory & Supply Chain Analytics Platform</h1>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
</p>

<p>
  <img src="https://img.shields.io/badge/SQL-Stored%20Procedures-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/SQL-Transactions%20%28COMMIT%2FROLLBACK%29-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/SQL-Views%20%26%20Subqueries-green?style=flat-square" />
  <img src="https://img.shields.io/badge/UI-Interactive%20Dashboard-red?style=flat-square" />
</p>

</div>

---

## 📌 Project Overview

**SQLVista** is a Python-driven interactive **Inventory and Supply Chain Management** dashboard that demonstrates production-level SQL engineering through a clean Streamlit UI. Built on **MySQL**, it exposes real-world database workflows — product management, supplier tracking, reorder handling, and historical stock analytics — using advanced SQL constructs including **stored procedures**, **ACID transactions**, **views**, and **correlated subqueries**, all orchestrated from a live Python backend.

---

## 🖥️ Screenshots

<table>
  <tr>
    <td><img src="screenshots/Screenshot 2026-01-04 223742.png" alt="Basic Information Dashboard" width="100%"/></td>
    <td><img src="screenshots/Screenshot 2026-01-04 223803.png" alt="Operational Tasks" width="100%"/></td>
  </tr>
  <tr>
    <td align="center"><sub>Basic Information — KPI metrics & inventory tables</sub></td>
    <td align="center"><sub>Operational Tasks — Add product, place & receive reorders</sub></td>
  </tr>
</table>

---

## 🗄️ Database Schema

```
┌──────────────────────────────────────────────────────────────────────┐
│                        MYSQL DATABASE SCHEMA                         │
└──────────────────────────────────────────────────────────────────────┘

 suppliers                          products
 ┌──────────────────┐               ┌───────────────────────────────┐
 │ supplier_id  PK  │◄──────────────│ supplier_id  FK               │
 │ supplier_name    │               │ product_id   PK               │
 │ contact_name     │               │ product_name                  │
 │ email            │               │ category                      │
 │ phone            │               │ price                         │
 └──────────────────┘               │ stock_quantity                │
                                    │ reorder_level                 │
                                    └───────┬───────────────────────┘
                                            │
              ┌─────────────────────────────┼──────────────────────┐
              │                             │                      │
 reorders     ▼          shipments          ▼      stock_entries   ▼
 ┌────────────────┐      ┌──────────────────────┐  ┌──────────────────────┐
 │ reorder_id  PK │      │ shipment_id  PK       │  │ entry_id   PK        │
 │ product_id  FK │      │ product_id   FK       │  │ product_id FK        │
 │ reorder_qty    │      │ supplier_id  FK       │  │ change_quantity       │
 │ reorder_date   │      │ quantity_received     │  │ change_type          │
 │ status         │      │ shipment_date         │  │  (Sale / Restock)    │
 └────────────────┘      └──────────────────────┘  │ entry_date           │
                                                    └──────────────────────┘
                                                             │
                                            ┌────────────────▼───────────────┐
                                            │  VIEW: product_inventory_history│
                                            │  UNION ALL of shipments +       │
                                            │  stock_entries per product      │
                                            └────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **UI / Frontend** | ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) — interactive dashboard with sidebar navigation |
| **Backend** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) — business logic, DB orchestration |
| **Database** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) — stored procedures, views, transactions |
| **Data Layer** | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) — DataFrame rendering in UI |
| **Connector** | `mysql-connector-python` |

---

## ✨ Key Features

### 📊 Basic Information Dashboard
Real-time KPI cards and inventory tables fetched directly from MySQL:

| Metric | SQL Technique |
|---|---|
| Total Suppliers & Products | `COUNT(*)` aggregations |
| Total Categories | `COUNT(DISTINCT category)` |
| Total Sale Value (Last 3 months) | `SUM(ABS(quantity) * price)` with correlated `DATE_SUB` subquery |
| Total Restock Value (Last 3 months) | Same window pattern, filtered on `change_type = 'Restock'` |
| Products Below Reorder (no pending orders) | `NOT IN` subquery against `reorders` table |

Detailed tables rendered as interactive DataFrames:
- **Supplier Contact Details** — name, contact person, email, phone
- **Products with Supplier & Stock** — JOIN across `products` and `suppliers`
- **Products Needing Reorder** — filtered where `stock_quantity <= reorder_level`

### ⚙️ Operational Tasks

**1. Add New Product**
Form-based product creation that calls the `AddNewProductManualID` stored procedure — a single atomic DB operation that:
- Generates the next `product_id` with `MAX(product_id) + 1`
- Inserts into `products`
- Creates an initial `shipments` record
- Logs an initial `stock_entries` (Restock) entry

**2. Product History**
Dropdown-driven per-product history view powered by the `product_inventory_history` **SQL VIEW** — a `UNION ALL` of `shipments` and `stock_entries`, sorted descending by date, showing all inbound shipments and stock movements in one unified timeline.

**3. Place Reorder**
Raises a purchase order for any product with auto-incremented `reorder_id`, writing to the `reorders` table with status `"Ordered"`.

**4. Receive Reorder**
Marks a pending order as received via the `MarkReorderAsReceived` stored procedure — a full **ACID transaction**:
```sql
START TRANSACTION;
  UPDATE reorders    SET status = 'Received'       WHERE reorder_id = ?;
  UPDATE products    SET stock_quantity += qty      WHERE product_id = ?;
  INSERT INTO shipments   (shipment record...);
  INSERT INTO stock_entries (Restock entry...);
COMMIT;
```
If any step fails, the entire operation rolls back — no partial state.

---

## 🔑 Advanced SQL Concepts

| Concept | Where Used |
|---|---|
| **Stored Procedures** | `AddNewProductManualID` (product creation), `MarkReorderAsReceived` (reorder fulfilment) |
| **ACID Transactions** | `START TRANSACTION / COMMIT` inside `MarkReorderAsReceived` — 4-table atomic update |
| **SQL Views** | `product_inventory_history` — `UNION ALL` of shipments + stock_entries |
| **Correlated Subqueries** | 3-month sales window using nested `DATE_SUB(MAX(entry_date), INTERVAL 3 MONTH)` |
| **Joins** | `products ↔ suppliers`, `products ↔ stock_entries`, `reorders ↔ products` |
| **Aggregations** | `COUNT`, `SUM`, `ROUND`, `AVG`, `COUNT(DISTINCT ...)` |
| **Conditional Filtering** | `NOT IN` subquery to find at-risk products with no pending reorder (`status = 'Ordered'`) |

---

## 📁 Project Structure

```
Sqlvista-python-sql-analytics/
│
├── app.py                    # Streamlit UI — sidebar nav, page rendering, form logic
├── db_functions.py           # All MySQL query functions & stored procedure calls
├── requirements.txt          # Python dependencies
│
├── sql/
│   └── mysql_code.sql        # Stored procedures, views, and analytical queries (tables must be pre-created)
│
├── notebooks/
│   └── Untitled.ipynb        # Exploratory scratch notebook (local analysis)
│
├── screenshots/
│   ├── Screenshot 2026-01-04 223742.png   # Basic Information page
│   └── Screenshot 2026-01-04 223803.png   # Operational Tasks page
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- MySQL Server running locally
- Database `new_schema` created and seeded

### Installation

```bash
# Clone the repo
git clone https://github.com/ris-gzp/Sqlvista-python-sql-analytics.git
cd Sqlvista-python-sql-analytics

# Install dependencies
pip install -r requirements.txt
```

### Database Setup

You need an existing MySQL database with the required tables (`products`, `suppliers`, `reorders`, `shipments`, `stock_entries`). Then run the views and stored procedures:

```bash
# Load stored procedures, views, and analytical queries
mysql -u root -p new_schema < sql/mysql_code.sql
```

### Environment Variables

Copy `.env.example` to `.env` and fill in your database credentials — **never hardcode credentials in source files**:

```bash
cp .env.example .env
```

```env
DB_HOST=localhost
DB_USER=your_user
DB_PASSWORD=your_password
DB_NAME=new_schema
```

### Run the App

```bash
streamlit run app.py
```

Navigate to `http://localhost:8501` in your browser.

---

## 📈 Results & Impact

<table>
  <tr>
    <td align="center" width="25%">
      <h3>5</h3>
      <sub>Interconnected MySQL tables with full referential integrity</sub>
    </td>
    <td align="center" width="25%">
      <h3>2</h3>
      <sub>Stored procedures with multi-table atomic operations</sub>
    </td>
    <td align="center" width="25%">
      <h3>1</h3>
      <sub>SQL View unifying shipment + stock history into a single timeline</sub>
    </td>
    <td align="center" width="25%">
      <h3>6</h3>
      <sub>Live KPI metrics with 3-month rolling window analytics</sub>
    </td>
  </tr>
</table>

---

<div align="center">

**Built by [Rishu Yadav](https://github.com/ris-gzp)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rishuyadav2001/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ris-gzp)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ris.gzp@gmail.com)

</div>
