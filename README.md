# AdventureWorks Data Warehouse & BI

An end-to-end sales analytics solution for AdventureWorks Cycles, a bike manufacturer. An SSIS pipeline moves sales data from a transactional SQL Server database into a star schema warehouse, and a four-page Power BI report sits on top of it.

I built this during my Data & Analytics internship at Ejada Systems (July to August 2026).

![Sales dashboard](images/power-bi/sales.png)

## Highlights

- **Incremental loading:** a watermark table tracks the last successful run, so each run pulls only new orders.
- **Change handling per entity:** orders are appended, customers are overwritten, and product cost and price keep their full history (SCD Type 2).
- **One package, two modes:** the same SSIS package handles a full initial load and the incremental runs after it, switched by a parameter.
- **Faster analytics:** the same sales query took 16 seconds on the source database and 1 second on the warehouse, with both returning 720 rows.

## Architecture

```mermaid
flowchart LR
    A[("OLTP<br/>normalized source")] -->|"new orders +<br/>full dimensions"| B[("Staging<br/>cleared every run")]
    B -->|"merge, clean,<br/>SCD, key lookup"| C[("Data warehouse<br/>star schema")]
    C --> D["Power BI<br/>4-page report"]
    W["Watermark"] -.->|"last run time"| B
    C -.->|"update after load"| W
```

| Layer | Tool |
|---|---|
| Source, staging and warehouse | SQL Server 2025 |
| ETL | SQL Server Integration Services (SSIS) |
| Reporting | Power BI (Power Query, DAX) |

## Data model

```mermaid
erDiagram
    DimCustomer ||--o{ FactSales : "CustomerKey"
    DimProduct ||--o{ FactSales : "ProductKey"
    DimDate ||--o{ FactSales : "OrderDateKey"
    DimDate ||--o{ FactSales : "ShipDateKey"
```

`FactSales` holds one row per order line and uses a clustered columnstore index for fast scans.

| Table | When the source changes | Approach |
|---|---|---|
| `FactSales` | Only new orders arrive | Append |
| `DimCustomer` | Details change, history is not needed | Overwrite (SCD Type 1) |
| `DimProduct`: cost, price | Values change and history matters | New version with start and end dates (SCD Type 2) |
| `DimProduct`: `SellStartDate` | Should not change | Fixed (SCD Type 0) |
| `DimProduct`: everything else | History is not needed | Overwrite across all versions (SCD Type 1) |

## The pipeline

![SSIS control flow](images/ssis/control-flow.png)

1. **Initial load (optional).** When `initial_load` is true, the package disables constraints, clears the warehouse and resets the watermark.
2. **Load staging.** It reads the watermark, clears staging, then copies the dimension tables in full and only the orders modified since the last run.
3. **Load dimensions.** Customers are joined to their main office address. Products are joined to their category, model and a description in the chosen language.
4. **Load the fact table.** Each order line gets its date keys, its customer key and the key of the current product version.
5. **Finish.** The watermark is updated and constraints are switched back on.

| Setting | Type | Purpose |
|---|---|---|
| `initial_load` | Package parameter | Full reload when true, incremental when false |
| `Language` | Package parameter | Product description language, `en` by default |
| `CurrentJobTime` | Variable | Upper time limit for the run |
| `LastJobTime` | Variable | Lower time limit, read from the watermark |

### Two runs

I ran the pipeline twice to check both modes:

| | Initial load | Incremental load |
|---|---|---|
| `CurrentJobTime` | 30 Dec 2022 | 30 Dec 2026 |
| Orders loaded | 17,000 | 8,000 |
| Order lines loaded | 277,880 | 133,085 |
| New product versions (SCD Type 2) | – | 283 |

**Product dimension, incremental run**

![Product dimension data flow](images/ssis/incremental-load-dim-product.png)

**Fact table, incremental run**

![Fact table data flow](images/ssis/incremental-load-fact-sales.png)

The other data flows are in [`images/ssis`](images/ssis).

### Source vs. warehouse

[`OLTP Query.sql`](sql/OLTP%20Query.sql) and [`OLAP Query.sql`](sql/OLAP%20Query.sql) answer the same question: monthly sales by country and category. Both return 720 rows. The times come from one run of each in SSMS.

| Source database: 16 seconds | Data warehouse: 1 second |
|---|---|
| ![OLTP query result](images/ssis/oltp-query-result.png) | ![OLAP query result](images/ssis/olap-query-result.png) |

## Power BI report

| Customer | Product |
|---|---|
| ![Customer page](images/power-bi/customer.png) | ![Product page](images/power-bi/product.png) |

| Page | What it shows |
|---|---|
| **Sales** | Revenue, cost and profit over time, and the top customers |
| **Customer** | Customer growth, shipping days and orders per customer |
| **Product** | Best-selling categories and models, and where profit comes from |
| **Orders** | Order-level records and a map of customer locations |

![Orders page](images/power-bi/orders.png)

## Repository structure

```
├── sql/            Warehouse and staging scripts, comparison queries
├── ssis/           SSIS solution (open DWH.slnx)
├── power-bi/       Report file and PDF export
├── presentation/   Project slides
└── images/         Pipeline and dashboard screenshots
```

## Getting started

**To explore the report**, open [`AdventureWorks_Sales_Report.pbix`](power-bi/AdventureWorks_Sales_Report.pbix) in Power BI Desktop. The data is stored in the file, so no database is needed. There is also a [PDF version](power-bi/AdventureWorks_Sales_Report.pdf).

**To run the pipeline**, you need SQL Server and Visual Studio with the SSIS extension. The source database is not included. It is a customized AdventureWorks database, so the public sample will not work without changes.

1. Restore the source database as `AdventureWorks-OLTP`.
2. Run [`Staging - Create.sql`](sql/Staging%20-%20Create.sql) and [`DWH Create.sql`](sql/DWH%20Create.sql). Both drop and recreate their database.
3. Open [`ssis/DWH.slnx`](ssis/DWH.slnx) and point the three connection managers at your servers. They currently use `AHMED-MOKHTAR\OLTP` and `AHMED-MOKHTAR\OLAP`.
4. Point the `Staging - Reset.sql` file connection at your copy of [that script](sql/Staging%20-%20Reset.sql).
5. Set `CurrentJobTime` in its expression, set `initial_load` to true, and run the package.
6. Set `initial_load` back to false for later runs.

To reset the warehouse, use `initial_load` rather than `DW - Reset.sql`. SQL Server does not allow `TRUNCATE` on tables that foreign keys point to.
