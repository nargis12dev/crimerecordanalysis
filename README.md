# Crime Record Management System

A Flask-based web application for managing crime records (FIRs) and tracking investigations, using **SQL Server** for structured data and **MongoDB** for flexible, semi-structured investigation notes.

## Overview

This project demonstrates a polyglot persistence approach — combining a relational database for well-defined crime records with a NoSQL database for evolving investigation data — connected to a simple HTML/CSS frontend through Flask.

## Features

- **Dashboard** — overview of total FIRs filed and active investigations
- **Add FIR** — register a new First Information Report (crime type, area, date, officer)
- **Add Investigation** — log investigation notes and status linked to a specific FIR
- **Dual-database design** — relational data in SQL Server, unstructured notes in MongoDB

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Structured DB | SQL Server (via `pyodbc`) |
| Unstructured DB | MongoDB (via `pymongo`) |
| Frontend | HTML, CSS (Jinja2 templates) |

## Project Structure

```
crimemanagmentsystem/
├── app.py              # Flask app, routes, DB connections
├── sql.py               # SQL Server setup/queries
├── mongodbtest.py       # MongoDB connection test
├── templates/            # dashboard.html, add_fir.html, add_investigation.html
└── .github/workflows/    # CI configuration
```

## Database Design

**SQL Server (`CrimeRecordDB`)**
- `FIRs` — FIRID, CrimeTypeID, Area, FIRDate, OfficerID
- `CrimeTypes` — CrimeTypeID, CrimeName
- `Officers` — OfficerID, OfficerName

**MongoDB (`investigations` collection)**
- `fir_id`, `notes`, `status`, `lastUpdated`

## Routes

| Route | Method | Description |
|---|---|---|
| `/` | GET | Dashboard — shows total FIRs and active investigation count |
| `/add-fir` | GET / POST | Form to register a new FIR |
| `/add-investigation` | GET / POST | Form to log investigation notes |

## Setup & Run

1. **Clone the repo**
   ```bash
   git clone https://github.com/nargis12dev/crimemanagmentsystem.git
   cd crimemanagmentsystem
   ```

2. **Install dependencies**
   ```bash
   pip install flask pyodbc pymongo
   ```

3. **Set up SQL Server**
   - Install SQL Server Express + ODBC Driver 17
   - Create database `CrimeRecordDB` with tables `FIRs`, `CrimeTypes`, `Officers`

4. **Set up MongoDB**
   - Run MongoDB locally on the default port (`mongodb://localhost:27017/`)

5. **Run the app**
   ```bash
   python app.py
   ```
   Visit `http://localhost:5000`

## Note

This is an academic/learning project built to practice integrating relational and NoSQL databases with a Flask web application.
