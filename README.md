# Sample collection check in ID reader Python

Matches the donor to the lab order when a sample is taken. This is the ID reader Python version, written in Python.

Capture at the collection desk, match against the order photo, then print the label.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

Not production code. Review the thresholds before you ship anything.
