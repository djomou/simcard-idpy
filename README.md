# SIM activation check (ID reader Python, Python)

Verifies the buyer during SIM activation. This repo is the ID reader Python version (Python).

The customer takes a selfie that is matched to the ID scan before the number goes live.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## Going further

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Lift whatever's useful here into your own project.
