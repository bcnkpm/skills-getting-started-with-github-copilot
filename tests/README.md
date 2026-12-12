# Backend tests

The tests in `test_app.py` use `pytest` and FastAPI's `TestClient` to verify the
current API behavior:

- The home route redirects to the static index page.
- The activities endpoint returns the activity data.
- A new signup succeeds and adds the participant.
- Unknown activities return `404`.
- Repeating a signup with the same email returns `400` and adds the email only
  once.

Each test uses isolated in-memory activity data.

## Run locally

From the repository root, create and activate a virtual environment, then
install the project dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Run the full test suite:

```bash
python -m pytest
```

The settings in `pytest.ini` apply automatically:

- `-v` lists each test and whether it passed or failed.
- `-ra` summarizes failures and other non-passing results.
- `--durations=0 --durations-min=0` reports setup, call, and teardown times for
  every test. Very short durations can display as `0.00s`.

On failure, pytest prints the failing assertion and traceback. The final line
reports the number of passed, failed, or skipped tests and the total runtime.
The duration report helps identify slower tests or setup/teardown phases.

To run only the API tests:

```bash
python -m pytest tests/test_app.py
```
