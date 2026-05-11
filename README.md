# PySpark Data Engineering — Hands-On Notebook

A beginner-to-intermediate PySpark notebook covering core Data Engineering concepts using the **BigMart Sales dataset**, built and tested on **Databricks**.

> The notebook is too large to preview on GitHub directly. View it here: [Open in nbviewer](https://nbviewer.org/github/Siddh-s/Databricks_PySpark/blob/main/PySpark_DE.ipynb)

---

## Dataset

**BigMart Sales Dataset** (`BigMart Sales.csv`)

| Column | Type | Description |
|---|---|---|
| `Item_Identifier` | String | Unique product ID |
| `Item_Weight` | Double | Weight of the product |
| `Item_Fat_Content` | String | Fat content category (Regular/Low Fat) |
| `Item_Visibility` | Double | Visibility of item in store |
| `Item_Type` | String | Category of the product |
| `Item_MRP` | Double | Maximum Retail Price |
| `Outlet_Identifier` | String | Unique store ID |
| `Outlet_Establishment_Year` | Integer | Year the outlet was established |
| `Outlet_Size` | String | Size of the outlet |
| `Outlet_Location_Type` | String | Location tier of the outlet |
| `Outlet_Type` | String | Type of outlet |
| `Item_Outlet_Sales` | Double | Sales of the product in the outlet |

---

## Topics Covered

1. **Reading Data** — CSV and JSON using `spark.read`, `inferSchema`, `printSchema()`
2. **Schema Definition** — DDL schema and `StructType` / `StructField`
3. **Select** — column selection by name, `col()`, and index slicing
4. **Alias** — temporary renaming with `.alias()`, permanent with `.withColumnRenamed()`
5. **Filter / Where** — single and multi-condition filtering with `&` and `|`
6. **withColumn** — creating/updating columns using `lit()` and `regexp_replace()`
7. **Type Casting** — `.cast("type")`, handling NULLs from invalid values
8. **Sort / OrderBy** — `.asc()`, `.desc()`, multi-column sorting
9. **limit()** — fetching first N rows for quick previews
10. **drop()** — removing one or multiple columns
11. **dropDuplicates()** — full and subset-based deduplication
12. **Handling Nulls** — `fillna()`, `dropna()`, `isNull()` filtering
13. **split() and Indexing** — splitting strings into arrays and indexing elements
14. **explode()** — expanding array elements into separate rows
15. **groupBy()** — aggregations: `count()`, `sum()`, `avg()`, `max()`, `min()`

---

## Environment

| Tool | Detail |
|---|---|
| Platform | Databricks (primary) |
| Language | Python (PySpark) |
| Spark Version | Spark 3.x |
| File Format | `.ipynb` |

> **Note:** `.display()` is Databricks-specific. Use `.show()` in Jupyter or VS Code.

---

## How to Use

**On Databricks**
1. Import `PySpark_DE.ipynb` into your Databricks workspace
2. Attach to a running cluster
3. Upload `BigMart Sales.csv` to your Volume path and update file paths in the notebook
4. Run all cells

**On Local Jupyter / VS Code**
```bash
pip install pyspark
```
Replace `.display()` with `.show()`, update file paths, and run cell by cell.

---

## Repository Structure

```
Databricks_PySpark/
├── PySpark_DE.ipynb       # Main notebook with all topics
└── README.md              # Project documentation
```

---

Built as part of a Data Engineering learning journey using PySpark and Databricks.
