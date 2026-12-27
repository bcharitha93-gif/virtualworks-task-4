# 💬 Quote Generator with History

A lightweight Flask web application that fetches random quotes, displays them instantly and keeps a history in SQLite.

*Built as Task 4 of the VirtualWorks Full Stack Development Internship.*

![App screenshot](screenshot.png)

## ✨ Features

- Fetches random quotes from the [DummyJSON API](https://dummyjson.com/quotes/random) through the backend
- Displays the latest quote and the last 10 from history
- Prevents duplicate entries with a database `UNIQUE` constraint
- Shows a friendly message when the API is unavailable
- Keeps history across restarts

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, Requests |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |

## 🚀 Getting Started (Windows)

```bash
cd starter
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```

Open **http://127.0.0.1:5000** in your browser.

## 🔌 API Endpoints

| Method | Route | Description |
|---|---|---|
| GET | `/` | Home page |
| GET | `/api/quote` | Fetches and saves a new quote |
| GET | `/api/history` | Returns the last 10 quotes |

## 📁 Project Structure

```
starter/
├── app.py
├── requirements.txt
└── static/
    ├── index.html
    ├── app.js
    └── style.css
```