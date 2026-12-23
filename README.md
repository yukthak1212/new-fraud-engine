# FraudNexa

Demo fraud-monitoring app with customer, bank employee and bank manager views.
Uses synthetic data. No real money moves.

## Run locally
    pip install -r requirements.txt
    streamlit run app6.py

## Deploy
On share.streamlit.io choose this repository, branch `main`, main file `app6.py`.

## Optional secret
Add `ANTHROPIC_API_KEY` in the app's Secrets settings to enable AI explanations.
Never commit secrets to GitHub.

## Demo flow
Customer sends a suspicious transfer, the employee reviews it, the manager approves or blocks it.
