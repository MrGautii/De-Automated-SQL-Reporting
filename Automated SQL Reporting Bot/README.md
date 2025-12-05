# Automated SQL Reporting Bot

## Overview
This project automates the weekly sales reporting process. It connects to a SQL database, executes analytical queries using CTEs (Common Table Expressions) to aggregate sales data, and emails a formatted Excel report to stakeholders.

## Features
- **Automated Data Extraction:** Fetches data from SQLite/SQL Database.
- **Complex Querying:** Uses CTEs for efficient data aggregation.
- **Email Automation:** Sends reports via SMTP without manual intervention.

## Tech Stack
- Python (Pandas, SMTPLib)
- SQL (SQLite)

## How to Run
1. Install dependencies: `pip install -r requirements.txt`
2. Run the script: `python main.py`