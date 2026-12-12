# ID reader Python — Bidder verification

Checks registered bidders before they can place a bid. This repo is the ID reader Python version (Python).

Each bidder verifies once at registration; the paddle only goes live after a pass.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## Related

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

If the scores look strange, the SDK docs are the place to start.
