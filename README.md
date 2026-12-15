# Impact Analysis of GoodThought NGO Initiatives

An exploratory SQL analysis of GoodThought NGO's assignment, donation, and donor data — built to answer two questions: **which assignments attract the most funding**, and **which assignment delivers the highest impact in each region**.

The analysis runs entirely in an in-memory **DuckDB** engine queried from a Jupyter notebook via **JupySQL**, so there is no database server to install or seed.

<img src="ngo_project_image.jpg" alt="GoodThought NGO" width="720" />

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Entity Relationship Diagram](#entity-relationship-diagram)
- [Analysis](#analysis)
- [Key Findings](#key-findings)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Data Quality Notes](#data-quality-notes)
- [Tech Stack](#tech-stack)
- [Acknowledgements](#acknowledgements)

---

## Overview

GoodThought NGO works across education, healthcare, and sustainable development. This project uses its historical operating data to connect **money in** (donations from individuals, organizations, and corporates) with **outcomes out** (impact scores per assignment), so that future funding can be directed where it does the most good.

**Objectives**

1. Identify the assignments that raise the most donation money, broken down by donor type.
2. Find the highest-impact assignment in each region, along with how many donations it received.

---

## Dataset

Three CSV files, each with 5,000 rows and a surrogate `index` column.

### `Assignments.csv`

| Column | Type | Description |
| --- | --- | --- |
| `index` | integer | Row index from the source export |
| `assignment_id` | integer | Primary key |
| `assignment_name` | string | Project name (`Assignment_1` … `Assignment_999`) |
| `start_date` | string | Project start date |
| `end_date` | string | Project end date |
| `budget` | float | Allocated budget |
| `region` | string | `North`, `South`, `East`, `West` |
| `impact_score` | float | Measured impact, range `1.0` – `10.0` |

### `Donations.csv`

| Column | Type | Description |
| --- | --- | --- |
| `index` | integer | Row index from the source export |
| `donation_id` | integer | Primary key |
| `donor_id` | integer | Foreign key → `Donors.donor_id` |
| `amount` | float | Donation amount |
| `donation_date` | timestamp | Date of the donation |
| `assignment_id` | integer | Foreign key → `Assignments.assignment_id` |

### `Donors.csv`

| Column | Type | Description |
| --- | --- | --- |
| `index` | integer | Row index from the source export |
| `donor_id` | integer | Primary key |
| `donor_name` | string | Donor name (`Donor_1` … `Donor_999`) |
| `donor_type` | string | `Individual`, `Organization`, `Corporate` |

**At a glance**

| Metric | Value |
| --- | --- |
| Assignments | 5,000 |
| Donations | 5,000 |
| Donors | 5,000 |
| Total donated | 2,526,579.29 |
| Assignments receiving at least one donation | 3,188 |
| Donors who made at least one donation | 3,145 |
| Mean donation | 505.32 |
| Impact score range | 1.0 – 10.0 (mean 5.44) |

---

## Entity Relationship Diagram

<img src="ERD.png" alt="ERD" width="720" />

`Donations` is the fact table; `Assignments` and `Donors` are dimensions. A donation links exactly one donor to exactly one assignment, so the natural grain for analysis is the assignment × donor-type pair.

---

## Analysis

All work lives in [`notebook.ipynb`](notebook.ipynb).

**Workflow**

1. Install and load `jupysql` / `duckdb-engine`, then connect to an in-memory DuckDB database.
2. Register the three CSVs as `assignments`, `donations`, and `donors` tables with `read_csv`.
3. Validate the load: row counts, `information_schema.columns`, and `SUMMARIZE` for min/max/null/quantiles.
4. Preview each table, then run the two analytical queries.

**Query 1 — Top funded assignments by donor type**

Joins all three tables and sums donation amounts per assignment, region, and donor type, returning the top five by total raised.

```sql
SELECT
    a.assignment_name,
    a.region,
    ROUND(SUM(dn.amount)::numeric, 2) AS rounded_total_donation_amount,
    dr.donor_type
FROM donations dn
JOIN assignments a ON dn.assignment_id = a.assignment_id
JOIN donors dr     ON dn.donor_id = dr.donor_id
GROUP BY a.assignment_name, a.region, dr.donor_type
ORDER BY rounded_total_donation_amount DESC
LIMIT 5;
```

**Query 2 — Highest-impact assignment per region**

Aggregates donation counts per assignment, ranks them within each region with `ROW_NUMBER()` on `impact_score` (ties broken by `assignment_id`), and keeps rank 1.

```sql
SELECT assignment_name, region, impact_score, num_total_donations
FROM (
    SELECT
        a.assignment_name,
        a.region,
        a.impact_score,
        COUNT(d.donation_id) AS num_total_donations,
        ROW_NUMBER() OVER (
            PARTITION BY a.region
            ORDER BY a.impact_score DESC, a.assignment_id
        ) AS rn
    FROM assignments a
    JOIN donations d ON a.assignment_id = d.assignment_id
    GROUP BY a.assignment_id, a.assignment_name, a.region, a.impact_score
) sub
WHERE rn = 1
ORDER BY region ASC;
```

---

## Key Findings

**Top funded assignment / donor-type combinations**

| Rank | Assignment | Region | Total Donations | Donor Type |
| --- | --- | --- | --- | --- |
| 1 | Assignment_3033 | East | 3,840.66 | Individual |
| 2 | Assignment_300 | West | 3,133.98 | Organization |
| 3 | Assignment_4114 | North | 2,778.57 | Organization |
| 4 | Assignment_1765 | West | 2,626.98 | Organization |
| 5 | Assignment_268 | East | 2,488.69 | Individual |

**Highest-impact assignment per region**

| Region | Assignment | Impact Score | Donations Received |
| --- | --- | --- | --- |
| East | Assignment_316 | 10.00 | 2 |
| North | Assignment_2253 | 9.99 | 1 |
| South | Assignment_3547 | 10.00 | 1 |
| West | Assignment_2794 | 9.99 | 2 |

**Takeaways**

- The best-funded assignments raise roughly **3.1k–3.8k** in total, which is only about **6–8 average-sized donations** each — funding is spread thin across a long tail rather than concentrated.
- The highest-impact assignments in every region received only **1–2 donations**, meaning the top performers are *not* the best-funded ones. Impact and funding are effectively decoupled here.
- **Organization** donors appear three times in the top five funded combinations; **Individual** donors take the other two. No **Corporate** donor makes the top five.
- All four regions perform within 0.01 impact points of each other at the top (9.99–10.00), so region is not a meaningful differentiator for peak impact.

---

## Getting Started

### Prerequisites

- Python 3.9+
- Jupyter (Notebook, Lab, VS Code, or Google Colab)

### Installation

```bash
git clone <repository-url>
cd "Impact Analysis of GoodThought NGO Initiatives"
pip install jupysql duckdb duckdb-engine pandas
```

### Run

```bash
jupyter notebook notebook.ipynb
```

Run all cells top to bottom. The first cell also self-installs the dependencies (`%pip install -q jupysql duckdb duckdb-engine pandas`), so a fresh environment only needs Jupyter itself.

The three CSVs must sit in the same directory as the notebook — the `read_csv` calls use relative paths.

---

## Project Structure

```
.
├── notebook.ipynb            # Full analysis: setup, validation, and both queries
├── Assignments.csv           # 5,000 project records
├── Donations.csv             # 5,000 donation records
├── Donors.csv                # 5,000 donor records
├── ERD.png                   # Entity relationship diagram
├── ngo_project_image.jpg     # Cover image
└── README.md
```

---

## Data Quality Notes

Worth handling before extending this analysis:

- **Mixed date formats.** `start_date` and `end_date` are strings containing at least three layouts — `YYYY-MM-DD`, `DD/MM/YYYY`, and `MM-DD-YYYY` — so lexicographic min/max on those columns is meaningless. Parse explicitly before any duration or trend analysis. `donation_date` is already a proper timestamp.
- **Negative budgets.** 1,730 of 5,000 assignments have a negative `budget`. Treat these as data-entry errors or refunds rather than real allocations.
- **Partial joins.** Only 3,188 assignments and 3,145 donors appear in `Donations`. Inner joins silently drop the rest; use `LEFT JOIN` when the full population matters.
- **Surrogate keys.** `assignment_name` and `donor_name` have fewer distinct values than rows (4,964 / 5,154 unique), so `assignment_id` and `donor_id` are the reliable join keys.
- **Synthetic identifiers.** Names follow the `Assignment_N` / `Donor_N` pattern, indicating anonymized or generated data.

---

## Tech Stack

| Layer | Tool |
| --- | --- |
| Query engine | [DuckDB](https://duckdb.org/) (in-memory) |
| Notebook SQL | [JupySQL](https://jupysql.ploomber.io/) |
| Driver | `duckdb-engine` |
| DataFrames | pandas |
| Environment | Jupyter / Google Colab |

---

## Acknowledgements

Dataset and project brief provided as part of a DataCamp data-analysis workspace project. GoodThought NGO and its records are used here for analytical practice.
