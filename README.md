# Mohio Project

This workspace contains a small Python-based web stack with a Flask authentication API, static HTML pages for login and registration flows, and a separate local proxy utility.

## Project Layout

- `registerlogin/main.py` - Flask app that serves the login/register/panel pages and exposes the auth API.
- `mohoe.py` - standalone local HTTP proxy/service.
- `site/` - front-end pages and supporting JavaScript.
- `registerlogin/site/` - alternate static site copy used by the Flask app.
- `static/` - browser-side scripts and related assets.
- `certs/` - generated or stored certificate files used by the local proxy.
- `db.txt` - local database-related notes or reference data.

## Requirements

Install the Python dependencies listed in `requirements.txt.txt`.

The project uses:

- Flask
- PyMongo
- Flask-JWT-Extended
- pyOpenSSL
- requests

## Running the App

1. Install dependencies.

   ```bash
   pip install -r requirements.txt.txt
   ```

2. Start the Flask application.

   ```bash
   python registerlogin/main.py
   ```

3. If you need the local proxy utility, run it separately.

   ```bash
   python mohoe.py
   ```

## Notes

- Review the MongoDB connection settings and other hard-coded configuration values before running the project in a new environment.
- The app expects the front-end files in `site/` and `registerlogin/site/` to be present.
- If you change the static assets or HTML pages, restart the relevant Python process to pick up updates.

## Tutorial Video

The workspace includes a local video file named `how to use .mp4` in the project root.

For GitHub, this is the simplest README-friendly embed:

<video controls width="100%" src="how%20to%20use%20.mp4"></video>

If GitHub does not render the player in your repo view, use the file link instead:

- [Open the video](how%20to%20use%20.mp4)


