# News Authenticator Using NLP

A Streamlit-based fake news detection project. It checks entered news text using an ML model and compares the claim with recent articles from trusted news sources.

## Tech Stack
- Python, Streamlit
- NLP: text cleaning and TF-IDF (unigrams + bigrams)
- Machine Learning: Multinomial Naive Bayes
- Fact checking: SerpAPI Google News, DeBERTa NLI model
- Similarity ranking: Sentence Transformers (all-MiniLM-L6-v2)
- Data: 6 Fake-news CSV files and 4 Real-news CSV files

## Current Progress
- **Text checking:** Implemented. Shows the ML prediction and source-verification results.
- **Source verification:** Searches recent news, filters trusted domains, checks supporting/contradicting evidence and shows up to 3 matching articles.
- **Link checking:** UI is present, but processing is not implemented yet.
- **Image/OCR checking:** Upload UI is present, but processing is not implemented yet.
- **Model evaluation:** No train/test split or accuracy report is included yet, so accuracy has not been measured.
- **Stage:** Working prototype; not fully tested or production-ready.

## Run Locally
Install the dependencies:

```bash
pip install -r requirements.txt
```

Start the app from the project folder:

```bash
streamlit run app.py
```

Keep all CSV files in the project folder. The ML model is trained when the app starts and cached during that Streamlit session. Internet access and a working SerpAPI key are needed for online source verification.

## Next Steps
1. Add URL article extraction.
2. Add image text extraction using OCR.
3. Add train/test evaluation and report accuracy, precision, recall and F1-score.
4. Move the SerpAPI key to environment variables before further public use.
