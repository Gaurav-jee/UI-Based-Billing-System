# UI-Based Billing System

A Streamlit desktop app I built for my family's wholesale shop to replace manual, error-prone bill handling in Excel.

Every bill starts from a master Excel template. The app creates, finds and duplicates customer bills in one place, so staff never have to copy files by hand or search folders for an old bill.

## Features
- **Create a bill in one click.** Enter a customer name and the app copies the master template, names the file and opens it in Excel.
- **Duplicate detection.** If a customer already has bills, the app lists them first, so an existing bill gets reopened instead of a new one being created by mistake.
- **Daily view.** See all bills created today or yesterday and open any of them directly.
- **Duplicate a bill for a new customer.** Reuse an existing bill as the starting point for a similar order.
- **Open the bills folder** straight from the app.

## Tech stack
Python · Streamlit · Excel (openpyxl-compatible templates) · pathlib/os file handling

## Project structure
```
main.py              # Streamlit entry point
ui_components.py     # Sidebar, bill creation and daily-view UI
file_operations.py   # Create, duplicate and look up bill files
app_utils.py, utils.py
config.py            # Template and bills-folder paths
```

## Run it
```bash
pip install streamlit
# set MASTER_FILE_PATH and BILLS_FOLDER in config.py
streamlit run main.py
```

## Background
This is the latest version of a billing system I first built in Excel in eighth grade for the same shop. That version brought calculation errors close to zero; this one removes the manual file handling around it.
