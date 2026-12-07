# ScholarLens AI
A one-page research paper summarizer using Streamlit, PyMuPDF and Google Gemini.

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
