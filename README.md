# ScamGuard

ScamGuard is a Streamlit app that uses Gemini and LangChain to classify emails or messages as spam, not spam, or uncertain. It supports both single-message analysis and batch classification from a CSV file.

## Features

- Classify one email or message at a time
- Upload a CSV and classify the first column
- View labels, risk scores, reasons, red flags, and suggested actions
- Inspect the raw structured JSON response

## Requirements

- Python 3.10 or newer
- A Google Gemini API key

## Setup

1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Create a `.env` file in the project directory and add your API key:

```env
GEMINI_API_KEY=your_api_key_here
```

## Run the App

```powershell
streamlit run app.py
```

Open the local URL shown in the terminal.

## CSV Format

The uploaded CSV should contain the messages in its **first column**. The remaining columns, if any, are ignored.
