# LinkedIn Growth Agent

A Python and Streamlit project by Sadia Asif (BS Computer Science, UMT).

It offers profile analysis, ideal client suggestions, ML lead scoring, and outreach and content drafts with Gemini. A person reviews every draft.

## Data
X Education lead scoring dataset from Kaggle (9,240 leads). It is **not** LinkedIn data.
The CSV is not included. Download it from Kaggle and save it as `app/Leads.csv`.

## Run the app
    cd app
    pip install -r requirements.txt
    streamlit run app.py

Add your own Gemini API key in the sidebar.

## Test set results
| Model | F1 | Accuracy |
|---|---|---|
| Gradient Boosting | 0.769 | 82.2% |
| Decision Tree | 0.767 | 81.7% |
| Logistic Regression | 0.733 | 80.1% |
| Random Forest | 0.730 | 79.2% |

Gradient Boosting is only in `experiment/` (10-fold cross-validation). The app uses Random Forest for scoring.
See `experiment/README.txt` to reproduce the results.
