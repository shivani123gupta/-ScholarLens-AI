![ScholarLens project banner](assets/thumbnail.svg)

# ScholarLens — Research Workspace

![Python](https://img.shields.io/badge/Python-3.11-blue) ![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-red) ![License](https://img.shields.io/badge/Status-Prototype-teal)

ScholarLens transforms academic PDF documents into structured research briefs through a clean, single-page interface.

**Developer:** [Shivani Gupta](https://github.com/shivani123gupta)

## Features
- PDF upload and text extraction
- Six structured sections: overview, objectives, methodology, findings, gaps and future scope
- Downloadable Markdown summary
- Automatic retry for temporary service failures
- Secure API key configuration

## Live demo
[![Launch ScholarLens](https://img.shields.io/badge/Live%20Demo-Launch%20ScholarLens-176b65?style=for-the-badge)](https://qxapp2vcuiitl5ewywavrl8.streamlit.app/)

[Open the research workspace](https://qxapp2vcuiitl5ewywavrl8.streamlit.app/)

Deployment reported working by the developer. Actual interface screenshots are pending addition.

## Workflow
Upload PDF → Extract text → Generate structured brief → Review and download.

## Technology
Python, Streamlit, PyMuPDF, Google Gemini API.

## Validation
See [testing checklist](TESTING.md). Initial successful use reported; broader document-level accuracy testing is pending.

## Run locally
Python 3.11 recommended.

```bash
pip install -r requirements.txt
streamlit run app.py
```
Enter your Gemini API key in the sidebar, or set GEMINI_API_KEY in `.streamlit/secrets.toml`.

## Deploy
1. Push these files to a GitHub repository.
2. Visit https://share.streamlit.io/ and create an app from the repository, selecting app.py.
3. Optionally configure a Gemini key in Advanced settings > Secrets: `GEMINI_API_KEY = "your-key"`. A shared key consumes your quota; for public demos consider leaving it unset so visitors provide their own key.
4. Deploy and share the generated URL.

Get a key at https://aistudio.google.com/apikey . Default model is gemini-2.5-flash; change GEMINI_MODEL environment variable if needed. API availability and quotas vary. Never commit secrets.

## Limitations
Text-based PDFs only; no OCR or image/table interpretation. AI output can be inaccurate. Uploaded text is transmitted to Gemini. No database or persistent storage is implemented. API integration requires live testing with a valid key.
