# RouteSafe

RouteSafe is a Django web application for traffic-route information, weather data, and accident-risk prediction.

## Project setup (Windows)

1. Install Python 3.10 or newer.
2. Open a terminal in the folder containing `manage.py`.
3. Create and activate a virtual environment:

   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

4. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

5. Copy `.env.example` to `.env` and add your own credentials/API keys. Do not commit `.env`.
6. Run database migrations and start Django:

   ```powershell
   py manage.py migrate
   py manage.py runserver
   ```

   Then open http://127.0.0.1:8000/ in your browser.

## Required configuration and model files

- Google Maps and OpenWeather API keys are read from environment variables.
- Email SMTP settings are read from environment variables.
- `trafficapp/scaler.pkl` is included. The original ZIP did **not** contain `trafficapp/accident_model.pkl`; the accident-risk prediction feature needs that trained model file. Add it to `trafficapp/` if you have it.
- The local SQLite database was intentionally excluded because it contained user/admin and feedback records. Run migrations to create a fresh local database.

## GitHub safety

Keep `.env`, local databases, passwords, API keys, and private user data out of Git. The `.gitignore` file in this project excludes the common local-only files.
