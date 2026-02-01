# Hoostboost
## How to Run (Databricks Notebook)

This repository includes a Databricks notebook (`HostBoost.ipynb`) that:
1) cleans and standardizes the Airbnb / Holidays / FIFA datasets,
2) aligns join keys across datasets (country mapping),
3) runs an interpretable recommendation algorithm that outputs:
   - recommended publish date + campaign window
   - a bounded price uplift suggestion (%)

> Note: Per course instructions, data loading depends on your environment/credentials.  
> The notebook can be executed end-to-end once the input datasets are available in your workspace.

---

### 1) Prerequisites

- A Databricks workspace + running cluster (any recent Databricks Runtime with Spark).
- Network access from the cluster for `%pip install` (or install the libraries via cluster UI).
- Access to the input datasets (Airbnb, Holidays, FIFA schedule) in one of:
  - Azure Storage (Blob/ADLS) + SAS token / mount, or
  - DBFS files, or
  - Hive Metastore / Delta tables

---

### 2) Import the Notebook into Databricks

1. Open **Databricks Workspace**
2. **Workspace → Import**
3. Upload the file: `HostBoost.ipynb`
4. Attach the notebook to your cluster

---

### 3) Install Python dependencies (inside Databricks)

At the top of the notebook there is a cell:

- `%pip install reverse_geocoder pycountry`
- `dbutils.library.restartPython()`

Run that cell first.

⚠️ After `restartPython()`, rerun the following “Imports” cell so the session reloads the libraries.

---

### 4) Data Loading (environment-specific)

The notebook contains dedicated “Load … Dataset” cells:
- **Load Airbnb Dataset**
- **Load Holiday Dataset**
- **Load FIFA World Cup Dataset**

Update these cells to match **your** data location (Azure/DBFS/Delta).

✅ Recommended (secure) approach for SAS tokens:
- Store tokens in **Databricks Secrets**
- Read them in the notebook instead of hardcoding

Example:
```python
sas_token = dbutils.secrets.get("YOUR_SCOPE_NAME", "YOUR_SECRET_KEY")
spark.conf.set(f"fs.azure.sas.{container}.{storage_account}.blob.core.windows.net", sas_token)

UI : https://github.com/AmaneQaddah/LabProject
