# Retail Sales Ingestion on Azure Databricks

![Azure Databricks, PySpark, ADLS Gen2, Auto Loader, Delta Lake](assets/stack.svg)

A product can sell across many stores, each with its own sales total. This pipeline keeps **one row per item and outlet** as retail data moves from Azure Data Lake Storage into Delta Lake.

The source pairs product attributes such as category, weight, and list price with store size, location tier, and outlet type. A batch read handles the initial extract. Auto Loader picks up files that arrive later.

## Highlights

| Feature | What it does |
| --- | --- |
| 📦 **Batch ingestion** | PySpark reads the sales extract from ADLS and assigns numeric types to prices, weights, and sales. |
| 🏷️ **Product labels** | Different spellings of the same fat-content category map to a single label for reporting. |
| 🌊 **Incremental loads** | Auto Loader tracks processed files in a checkpoint so a restart can resume from the last completed batch. |
| 📊 **Store comparisons** | Sales roll up by item category, outlet type, and location tier while retaining the underlying item and store IDs. |

## From raw files to outlet sales

![Batch reads and Auto Loader feed a shared PySpark transformation and a Delta table at item and outlet grain.](assets/architecture.svg)

**Price and sales have different meanings.** `Item_MRP` describes an item's listed price. `Item_Outlet_Sales` measures sales at a particular outlet and supplies the amount for store and category totals.

## References

[▶ Azure Databricks Tutorial Overview](https://youtu.be/7pee6_Sq3VY) · Ansh Lamba &nbsp;·&nbsp; [Sales CSV](https://github.com/anshlambagit/Databricks-Masterclass/blob/main/Resources/Sales.csv)  
[PySpark reads · 1:51:19](https://youtu.be/7pee6_Sq3VY?t=6679) &nbsp;·&nbsp; [Auto Loader · 3:46:53](https://youtu.be/7pee6_Sq3VY?t=13613)
