#  Data Pipeline: Municipal Electricity Consumption (RN)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jeppa1/rn-energy-consumption-pipeline/blob/main/API_EPE.ipynb)

This repository contains an automated Python data pipeline (ETL) developed to process, estimate, and standardize electricity consumption data for the 167 municipalities of Rio Grande do Norte (RN), Brazil, covering the historical period from 2004 to 2023.

##  Project Objective
Manual processing of public databases using traditional spreadsheets presents scalability limitations and data integrity risks. This project implements a programmatic solution to solve three core challenges in regional data analysis:

1. **Data Disaggregation (Macro to Micro):** Downscaling state-level electricity consumption to the municipal level using the annual demographic weight of each city (IBGE data).
2. **Energy Equivalence:** Converting the original units (Megawatt-hour - MWh) to Tonnes of Oil Equivalent (TOE), enabling a unified comparison and joins with other energy matrices (firewood, diesel, gas).
3. **Relational Integrity (Strong Key):** Rigorous string standardization for municipality names (accent removal and standard capitalization) integrated with the official IBGE directory to ensure flawless merges with third-party datasets (e.g., INPE, SICONFI).

##  Technologies & Libraries Used
- **Language:** Python 3
- **Data Manipulation:** `pandas`, `unicodedata`
- **Datalake Extraction:** `basedosdados` (BigQuery/GCP)

## 📊 Data Sources
Raw data was extracted via SQL through the public datalake [Base dos Dados](https://basedosdados.org/):
- `br_mme_consumo_energia_eletrica.uf`: Historical electricity consumption.
- `br_ibge_populacao.municipio`: Annual estimated population.
- `br_bd_diretorios_brasil.municipio`: Official Brazilian directory of identifiers (IDs and names).

## 🚀 How to Run

1. Clone the repository:

        git clone https://github.com/jeppa1/rn-energy-consumption-pipeline.git

2. Install the required dependencies:

        pip install pandas basedosdados

3. Run the `API_EPE.ipynb` notebook or the main script. (Remember to configure your Google Cloud Platform `billing_project_id` to use the `basedosdados` library).

##  Output Structure
The pipeline generates the final consolidated file `consumo_eletrico_RN_municipal_tep_nomes.csv`, containing the following main columns:
- `ano`: Reference year.
- `id_municipio`: 7-digit IBGE code.
- `municipio_padronizado`: Strong text key for joins (e.g., "Acu", "Sao Goncalo Do Amarante").
- `consumo_total_tep`: Sum of consumption across all classes (Captive, Residential, Commercial, Industrial, Others) converted to TOE.

---
*Project developed for research purposes in public management, data transparency, and regional development.*
