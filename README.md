# NovaAgent

An Android voice assistant app with a Python/FastAPI backend.

## Structure

```
android/          # Android (Kotlin/Jetpack Compose) source
backend/
  speech/         # Speech-to-text processing
  intent/         # Intent recognition
  modules/        # Feature modules
  database/       # Database models and migrations
nova_env/         # Python virtual environment (not committed)
```

## Backend Setup

```bash
python -m venv nova_env
nova_env\Scripts\activate
pip install fastapi uvicorn python-dotenv
uvicorn backend.main:app --reload
```

## Android Setup

Open `android/` in Android Studio.
