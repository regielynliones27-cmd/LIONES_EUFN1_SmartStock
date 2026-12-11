# SmartStock: Predictive Inventory Analytics

Final laboratory project for Business Intelligence and Analytics.
Analytics type: **Predictive Analytics**.

SmartStock forecasts product demand with a 7-day Weighted Moving Average, measures accuracy (MAE, RMSE) and suggests reorder quantities.

## How to run
1. Download or clone this repository.
2. Open `SmartStock.html` in Google Chrome or Microsoft Edge. No installation or server is needed.
3. Log in:

| Role | Username | Password |
|---|---|---|
| Admin | admin | admin123 |
| Staff | staff | staff123 |

## Database setup
Data is stored in the browser (IndexedDB, with localStorage as fallback). The demo data loads automatically.
To load the dataset file, log in as Admin, open **Dataset Manager** and choose `database/smartstock_dataset.csv`. This replaces the current data.

The dataset is simulated demo data, not actual store records.

## Contents
- `SmartStock.html`: complete source code (HTML, CSS, JavaScript)
- `database/`: dataset (CSV)
- `documentation/`: project documentation (PDF and Word)
