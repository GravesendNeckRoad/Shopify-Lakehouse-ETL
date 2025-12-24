<div align="center">

<br>

### This is a first-draft Lakehouse ETL pipeline for Shopify API data, implementing Data Factory, Databricks, ADLS2 and PowerBI, and using standard medallion architecture:
<br>


🥉 **Bronze** — Raw Shopify API responses are stored as NDJSON.  
🥈 **Silver** — The data is normalized to tabular format and appropriately warehoused.  
🥇 **Gold** — The data is then aggregated for analytics, and warehoused.

<br>

*A run is initiated by recurring CRON trigger, and the gold data is ultimately passed via Unity Catalog to a PowerBI Server dashboard.*

<br>



</div>
