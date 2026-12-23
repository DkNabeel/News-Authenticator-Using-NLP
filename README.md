# News Authenticator Using NLP

A Streamlit-based fake news detection project. It checks news text using an ML model and compares the claim with recent articles from trusted sources.

## Tech Stack
- Python, Streamlit
- NLP: Text cleaning, TF-IDF (unigrams + bigrams)
- ML: Multinomial Naive Bayes
- Fact checking: SerpAPI Google News + DeBERTa NLI
- Similarity ranking: Sentence Transformers (all-MiniLM-L6-v2)
- Dataset: 6 Fake-news CSV files and 4 Real-news CSV files

## Architecture / Pipeline

```text
              USER INPUT
          Text / Link / Image
                  |
       +----------+-----------+
       |          |           |
     TEXT        LINK       IMAGE
       |          |           |
       |      Article       OCR text
       |     extraction    extraction
       |     (pending)      (pending)
       +----------+-----------+
                  |
             TEXT CLEANING
                  |
                TF-IDF
                  |
          MULTINOMIAL NAIVE BAYES
                  |
           Initial ML Prediction
                  |
        Google News Search (SerpAPI)
                  |
          Filter Trusted Sources
                  |
         Extract Relevant Evidence
                  |
           DeBERTa NLI Checking
          /          |          \
     Supports   Contradicts   Not verified
          \          |          /
           Sentence Similarity
                  |
          Rank Best Matching News
                  |
              STREAMLIT UI
```

**Current status:** Text input and the ML + source-verification pipeline are implemented. Link extraction and image OCR are shown in the planned pipeline but are not implemented yet.

## Current Progress
- **Text checking:** Implemented.
- **ML prediction:** TF-IDF + Multinomial Naive Bayes.
- **Source verification:** Searches recent Google News results, filters trusted domains, checks evidence using DeBERTa and ranks matching articles.
- **Link checking:** UI only; processing pending.
- **Image/OCR checking:** Upload UI only; processing pending.
- **Model evaluation:** Accuracy has not been measured yet. No train/test evaluation is included.
- **Stage:** Working prototype; testing and remaining input types are pending.

## Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the app:

```bash
streamlit run app.py
```

Keep the CSV files in the project folder. The model trains when the app starts and is cached during that Streamlit session. Internet access and a valid SerpAPI key are needed for source verification.

## Next Steps
1. Add link article extraction.
2. Add image text extraction using OCR.
3. Evaluate the model using accuracy, precision, recall and F1-score.
4. Move the SerpAPI key to environment variables.
