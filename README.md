# 🚑 Madadgar — Karachi Emergency Ambulance Dispatch System

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-000000?logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-with%20SQLite%20fallback-4169E1?logo=postgresql&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-OpenStreetMap-199900?logo=leaflet&logoColor=white)

**Madadgar** is a unified, GPS-driven ambulance dispatch platform for Karachi, Pakistan. It brings the city's independent welfare ambulance fleets (**Edhi, Chhipa, JDC, Aman and Rescue 1122**) onto a single system and automatically dispatches the **nearest available ambulance** to a patient with one tap.

> ⚠️ This is an academic / demonstration project. In a real emergency, always call the official helplines (Edhi **115**, Chhipa **1020**, Aman **1021**, Rescue **1122**).

---

## 📌 The Problem

In Karachi, most pre-hospital emergency transport is handled by independent non-profit welfare organizations rather than a single city-wide service. A caller has to guess which hotline to dial and has no way of knowing which organization actually has a vehicle closest to the scene. Manual call routing costs minutes that matter during the "Golden Hour".

## 💡 The Solution

Madadgar treats every welfare ambulance as part of one pool:

1. The citizen shares their GPS location and (optionally) the type of emergency.
2. The backend filters all **currently free** ambulances, regardless of organization.
3. It computes the great-circle distance to each one using the **Haversine formula** and picks the closest.
4. The ambulance is locked (marked busy), an ETA is calculated, and a real road route is drawn on the map.
5. While waiting, the patient receives instant **bilingual first-aid guidance**.

---

## ✨ Features

### 👤 Citizen SOS Portal (public)
- Live GPS detection (with a default central Karachi fallback if permission is denied)
- One-tap **"Request Nearest Ambulance"** dispatch
- Driving route drawn on the map via **OSRM** over **OpenStreetMap** tiles
- Dispatch card showing driver name, organization, vehicle number, contact, distance and ETA
- **First-aid assistant** with 14 preset situations (bleeding, accident, chest pain, asthma, burns, choking, snake bite, poisoning, fits, etc.) plus free-text input

### 🚑 Driver Terminal (login required)
- Driver registration (name, organization, vehicle plate, contact, credentials)
- View the assigned mission and update its status: `Dispatched → En Route → … → Completed`
- One-tap availability toggle (**FREE** / **BUSY**); the ambulance is released automatically when a mission is completed or cancelled

### 🏛️ Admin Command Center (login required)
- Fleet overview with organization, base area, contact and live availability
- Incident log of recent dispatches (patient, vehicle, distance, ETA, status)
- Demo reset button to make the whole fleet available again

### 🔊 Extras
- Synthetic siren / arrival alert generated with the **Web Audio API** (no audio files needed)
- Role-based access (`admin` / `driver`) using Flask sessions

---

## 🧠 How the Dispatch Algorithm Works

```text
distance = Haversine(patient_lat, patient_lng, ambulance_lat, ambulance_lng)   # Earth radius = 6371 km
nearest  = argmin(distance) over all ambulances where is_available = TRUE
ETA      = max(2, round(distance / 25 km/h × 60))                              # 25 km/h ≈ Karachi city traffic
```

The chosen ambulance is immediately set to `is_available = FALSE` so it cannot be assigned to a second patient. It becomes available again when its mission status is set to `Completed` or `Cancelled`.

The ETA returned by the backend is an estimate. Once the frontend receives the OSRM road route, it shows the route-based distance and time.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3, Flask, Flask-CORS |
| Database | PostgreSQL (`psycopg2`) with automatic **SQLite fallback** if PostgreSQL is unreachable |
| Frontend | Pre-built React 18 + TypeScript + Vite + Tailwind CSS bundle, served by Flask |
| Maps & Routing | Leaflet, OpenStreetMap tiles, OSRM |
| First-aid AI | Rule-based bilingual triage, with optional Google Gemini fallback (`google-genai`) |
| Audio | Web Audio API |

---

## 📁 Project Structure

```text
Madadgar/
├── app.py                 # Flask backend: API, dispatch engine, DB layer, legacy HTML templates
├── database.sql           # Optional PostgreSQL schema + seed data
├── requirements.txt       # Python dependencies
├── run.bat                # One-click launcher for Windows
├── .env.example           # Template for environment variables
├── templates/
│   └── index.html         # SPA entry point (served for /, /driver, /admin)
└── static/
    └── assets/
        ├── index-BVB63u2t.js    # Compiled frontend bundle
        └── index-DN5gnlJ_.css   # Compiled styles
```

> **Note:** `app.py` looks for the frontend in `templates/index.html` and `static/assets/` (or `dist/` as an alternative). If the files are kept in the project root, the page will not load. Place them as shown above.

---

## 🚀 Getting Started

### Prerequisites
- Python **3.10+**
- *(Optional)* PostgreSQL + pgAdmin. If not available, the app runs on SQLite automatically.

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/madadgar-ambulance-dispatch.git
cd madadgar-ambulance-dispatch
```

### 2. Create a virtual environment and install dependencies
```bash
python -m venv venv

# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure environment variables
```bash
# Windows
copy .env.example .env
# macOS / Linux
cp .env.example .env
```
Open `.env` and fill in your values (see the Configuration section below). If you skip PostgreSQL entirely, you can leave the database values empty and the app will fall back to SQLite.

### 4. *(Optional)* Set up PostgreSQL
1. Create a database named `emergency_db` in pgAdmin.
2. Open the Query Tool and run `database.sql` (the app also creates missing tables on startup).

### 5. Run the server
```bash
python app.py
```
Then open **http://127.0.0.1:5000**.

**Windows shortcut:** double-click `run.bat` to install dependencies and start the server.

---

## ⚙️ Configuration

| Variable | Default | Description |
|---|---|---|
| `PGDATABASE` | `emergency_db` | PostgreSQL database name |
| `PGUSER` | `postgres` | PostgreSQL user |
| `PGPASSWORD` | *(empty)* | PostgreSQL password |
| `PGHOST` | `localhost` | PostgreSQL host |
| `PGPORT` | `5432` | PostgreSQL port |
| `GEMINI_API_KEY` | *(none)* | Optional. Enables the Gemini fallback for first-aid questions the rule-based triage doesn't cover |
| `SECRET_KEY` | dev value | Flask session secret. Set a long random string |
| `FLASK_PORT` | `5000` | Port the server listens on |

---

## 🔑 Demo Credentials

These accounts are seeded for demonstration only.

| Role | PostgreSQL | SQLite fallback |
|---|---|---|
| Admin | `admin` / `admin123` | `admin` / `password` |
| Driver (Edhi) | `edhi101` / `password` | `edhi101` / `password` |

When the `users` table is empty at first start, `app.py` also seeds the drivers `chhipa201`, `jdc301`, `rescue501` and `aman401` (password: `password`).

---

## 🔌 API Reference

All endpoints exchange JSON.

| Method | Endpoint | Description | Body |
|---|---|---|---|
| `GET` | `/api/health` | Service health check | none |
| `POST` | `/api/login` | Authenticate admin / driver | `{ username, password }` |
| `POST` | `/api/register` | Register a new driver and vehicle | `{ name, contact, organization, vehicle_number, username, password }` |
| `GET` | `/api/fleet` | List all ambulances with location and availability | none |
| `GET` | `/api/requests` | Latest 25 emergency requests | none |
| `POST` | `/api/request/create` | Dispatch the nearest free ambulance | `{ name, contact, lat, lng, emergency_type, address }` |
| `POST` | `/api/request/update_status` | Update a mission's status | `{ request_id, status }` |
| `POST` | `/api/driver/toggle_status` | Set a driver FREE / BUSY | `{ vehicle_number, is_available }` |
| `POST` | `/api/demo/reset` | Mark the whole fleet as available | none |
| `POST` | `/api/chatbot` | First-aid guidance | `{ message }` |

**Example: request an ambulance**
```bash
curl -X POST http://127.0.0.1:5000/api/request/create \
  -H "Content-Type: application/json" \
  -d '{"name":"Ali","contact":"0300-1234567","lat":24.8607,"lng":67.0011,"emergency_type":"Road Accident"}'
```

---

## 🗄️ Database Schema

| Table | Purpose |
|---|---|
| `drivers` | Ambulance fleet: vehicle number (PK), driver, organization, contact, coordinates, availability, base area |
| `emergency_requests` | Dispatch log: patient details, location, assigned vehicle, status, distance, ETA, timestamp |
| `users` | Login accounts: username, password, role (`admin` / `driver`), linked vehicle |

The seed data contains 8 ambulances spread across Saddar, PECHS, Gulshan-e-Iqbal, Clifton, North Nazimabad, Malir, Korangi and Lyari.

---

## ⚠️ Known Limitations & Roadmap

This is a prototype. Before any real-world use, the following should be addressed:

- [ ] **Password hashing**: demo passwords are currently stored in plain text
- [ ] **API authorization**: admin/driver API routes are not yet protected server-side with tokens or role checks
- [ ] **Live driver tracking**: ambulance positions are fixed base coordinates, not real-time GPS from drivers
- [ ] **Dispatch concurrency**: add row locking so two simultaneous requests can never claim the same ambulance
- [ ] **Per-driver base locations**: newly registered drivers currently start at a default central Karachi position
- [ ] Hospital selection, SMS/WhatsApp notifications and a fully localized UI

---

## 👥 Team

- **Muhammad Anus**
- **Sufyan Akhter**
- **Rana Faraz Ahmed**

---

## 🙏 Acknowledgements

Maps © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors · Routing by [OSRM](https://project-osrm.org/) · Mapping library [Leaflet](https://leafletjs.com/) · Inspired by the work of Karachi's welfare ambulance services.
