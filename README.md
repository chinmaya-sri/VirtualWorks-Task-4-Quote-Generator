# Quote Generator with History

A simple web application that fetches random inspirational quotes from an API and saves them in a local SQLite database. Users can view new quotes and browse their latest 10 saved quotes.

![Quote Generator Screenshot](screenshot.png)

## Built with

- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript (Fetch API)
- DummyJSON Quotes API

## Run it on your computer

**Requirements:** Python 3.10 or newer.

### Windows (PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r starter\requirements.txt
.venv\Scripts\python starter\app.py
```

### macOS / Linux

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r starter/requirements.txt
.venv/bin/python starter/app.py
```

Open your browser and visit:

`http://127.0.0.1:5000`

## API

| Method | Path | Description |
|---|---|---|
| GET | `/api/quote` | Fetches a new quote, saves it and returns the latest 10 quotes. |
| GET | `/api/history` | Returns the latest 10 saved quotes. |

## Features

- Fetches random quotes from an external API.
- Displays the quote and author.
- Saves quotes using SQLite.
- Prevents duplicate quotes.
- Displays the latest 10 quotes.
- Handles API failures and timeouts.
- Handles invalid JSON responses.
- Preserves history after restarting the application.

## How I tested it

| Test | Result |
|---|---|
| Fetching new quotes | Passed |
| History after refreshing the page | Passed |
| Maximum 10 quotes | Passed |
| Duplicate quote prevention | Passed |
| API failure handling (`--fail 1`) | Passed |
| API timeout handling (`--slow 8`) | Passed |
| Invalid JSON handling (`--bad-json`) | Passed |
| History after restarting Flask | Passed |

All tests passed successfully using the practice API and the real Quotes API.

## Project structure

```text
virtualworks-full-stack-development-task-4/
│
├── starter/
│   ├── app.py
│   ├── requirements.txt
│   └── static/
│       ├── index.html
│       ├── app.js
│       └── style.css
│
├── mock_quotes_api.py
├── api_notes.md
├── no_duplicates.md
├── test_plan.md
├── timeouts_and_errors.md
└── README.md
```

## What I learned

- How to build a Flask web application.
- How to connect a frontend with a backend using JavaScript Fetch.
- How to work with external APIs.
- How to store data using SQLite.
- How to prevent duplicate records.
- How to handle API errors and timeouts.
- How to test application functionality.

## Credits

- Quotes API: [DummyJSON](https://dummyjson.com/docs/quotes)
- Practice API and starter project: VirtualWorks Lab.

