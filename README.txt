# FreshBites – Supplier Reliability & Raw Material Availability (Streamlit App)

## How to run locally
1. Install Python 3.10+
2. Open terminal and install deps:
   pip install streamlit pandas altair
3. Run the app:
   streamlit run app.py

## Data files
- Place CSVs in `data/` or upload via the sidebar.
- Sample files are already included:
  - data/suppliers.csv
  - data/inventory.csv

## Demo tips
- Use the sidebar to simulate a delay (Supplier B) or a demand spike (Flour).
- Walk judges through: KPIs → Reliability chart → Inventory health → Recommendations.
