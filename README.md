# TrackMyPain 🩺🌩️

TrackMyPain is a functional, full-stack MVP engineered to solve data fragmentation and patient form-fatigue in chronic pain care. By transitioning the logging model from **active manual reporting** to **passive ambient computing**, the system seamlessly pairs patient context with environmental and biometric metrics.

## 🚀 Core Features

- **Ambient Telemetry Ingestion:** Automatically streams localized atmospheric data (barometric pressure, humidity) via weather API structures alongside continuous biometric data matrices (Sleep, HRV).
- **Conversational Voice-First NLP:** A zero-friction natural language input field that parses raw conversational strings into structured, timestamped database entries.
- **Dual-Axis Synchronization Chart:** Uses a responsive React + Recharts interface to cleanly overlay subjective pain levels directly over atmospheric pressure trends.
- **Clinician Export Module:** Compiles computed correlation data insights into a clean layout prepared for direct provider review.

---

## 🛠️ Tech Stack

- **Backend:** Python 3.11, FastAPI, Uvicorn, SQLAlchemy
- **Frontend:** React 18, Vite, Tailwind CSS, Recharts, Lucide Icons
- **Database:** SQLite (Local time-series ledger instance)

---

## 💻 Local Setup & Deployment

Ensure you have separate terminal split layouts running to launch both nodes simultaneously.

### 1. Backend Setup
```bash
cd backend
# Create a virtual environment and activate it
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate

# Install dependencies and launch server
pip install -r requirements.txt
uvicorn main:app --reload --port 8000