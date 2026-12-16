# Tokyo Olympics Data Analytics | Azure End-to-End Data Engineering Project

An end-to-end data engineering and analytics project on the Tokyo 2020 (held in 2021) Olympics dataset. A CSV dataset on GitHub is ingested with **Azure Data Factory** into **ADLS Gen2**, transformed in **Azure Databricks**, written back to ADLS Gen2, analysed in **Azure Synapse Analytics**, and visualised in Synapse or **Power BI**.

---

## Architecture
GitHub (CSV) → Azure Data Factory → ADLS Gen2 (raw-data)
→ Azure Databricks → ADLS Gen2 (transformed-data)
→ Azure Synapse Analytics → Synapse / Power BI

## Dataset
Details of over 11,000 athletes across 47 disciplines, plus 743 teams in the 2021 (2020) Tokyo Olympics. It covers athletes, coaches, teams and entries by gender, with names, countries, disciplines, gender of competitors and coach names.

Source (Kaggle): [2021 Olympics in Tokyo](https://www.kaggle.com/datasets/arjunprasadsarkhel/2021-olympics-in-tokyo)

## Azure Services Used

| Service | Purpose |
|---|---|
| Azure Data Factory | Ingest data from GitHub |
| Azure Data Lake Storage Gen2 | Primary storage for raw and transformed data |
| Azure Databricks | Data transformation |
| Azure Synapse Analytics | In-depth analytics |
| Power BI (optional) | Reporting and visualisation |

---

## Workflow

### 1. Initial Setup
1. Create an Azure free subscription account.
2. Create a resource group named `tokyo-olympic-data` to hold all project resources.
3. In the resource group, create a storage account with ADLS Gen2 (hierarchical namespace) enabled.
4. Create a container with two directories: `raw-data` and `transformed-data`.


### 2. Data Ingestion with Azure Data Factory
1. Create an Azure Data Factory workspace in the same resource group.
2. Launch Azure Data Factory Studio.
3. Upload the Tokyo Olympics dataset from Kaggle to GitHub.
4. Create a new pipeline and add a **Copy Data** activity.
5. Configure the source using the **HTTP** connector, since the data is fetched from a GitHub repo.
6. Create the source linked service.
7. Set the file format and create the sink linked service (ADLS Gen2).
8. Repeat for all datasets.
9. Connect the Copy Data activities and run them together.
10. After the run, check the `raw-data` folder in ADLS Gen2 for files such as `athletes.csv` and `medals.csv`.


### 3. Data Transformation with Azure Databricks
1. Create an Azure Databricks workspace in the resource group and launch it.
2. Configure compute.
3. Create a notebook with a meaningful name.
4. Connect to ADLS Gen2 using a service principal (Client ID, Tenant ID and Secret).
5. Mount ADLS Gen2 in the notebook.
6. Write the transformations.
7. Write the transformed data to the `transformed-data` folder in ADLS Gen2.


### 4. Azure Synapse Analytics
1. Create a Synapse Analytics workspace.
2. Go to **Data**, choose **Lake Database** and create a database named `TokyoOlympicDB`.
3. Create tables from the `transformed-data` folder in ADLS Gen2.


### 5. Data Analysis
Write SQL scripts in Synapse for exploratory data analysis. You can also build reports in Power BI.


---
