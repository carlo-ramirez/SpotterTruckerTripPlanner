# Spotter - HOS Driver Trip Planner Documentation

Spotter is a professional-grade full-stack application designed for property-carrying truck drivers to plan trips while ensuring full compliance with Hours of Service (HOS) regulations.

## 🚀 Tech Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS, Framer Motion, Leaflet, Lucide-React.
- **Backend**: Django 6, Django REST Framework, Geopy, Requests.
- **Services**: OSRM (Open Source Routing Machine), Nominatim (OpenStreetMap).

---

## 🏗️ Architecture

### **1. Backend: The Compliance Engine**
The backend handles the heavy lifting of calculating routes and simulating driver logs based on complex HOS rules.

- **Geocoding**: Uses `geopy` and `Nominatim` with custom rate limiting and increased timeouts to ensure reliable location lookup.
- **Routing**: Integrates with `OSRM` to get precise driving distances and durations between the current location, pickup, and drop-off.
- **Simulation Engine**: The core logic in `trip_planner/views.py` processes the trip sequentially, injecting compliance events:
  - **11-Hour Driving Limit**: Automatically stops driving and triggers a rest period when reached.
  - **14-Hour Duty Window**: Ensures total on-duty time doesn't exceed 14 hours in a single day.
  - **30-Minute Rest Break**: Injects a mandatory break after 8 hours of continuous driving.
  - **1,000-Mile Fueling**: Automatically adds fueling stops at regular intervals.
  - **10-Hour Mandatory Rest**: Forces a sleeper berth period between duty cycles.
  - **24-Hour Timeline**: Splits events across midnight to create separate, accurate daily log sheets.

### **2. Frontend: The Dashboard**
The frontend provides a modern, interactive interface for drivers to visualize their journey.

- **Component-Based Structure**: Optimized with `React.memo` and `useCallback` for high performance.
- **Interactive Map**: A `MapView` component that displays the route to pickup (gray dashed line) and the route to drop-off (blue solid line), with automatic camera framing.
- **Dynamic ELD Logs**: A custom SVG-based grid that draws the driver's duty status across a 24-hour timeline. It includes a "Total Hours" column that dynamically sums each status duration per day.
- **Framer Motion**: Smooth animations and transitions for a premium "app-like" experience.

---

## 🚦 How It Works (Step-by-Step)

1.  **Input**: The driver enters their current location, pickup/drop-off points, and their current 70-hour cycle usage.
2.  **API Call**: The frontend sends a POST request to `/api/plan-trip/`.
3.  **Route Calculation**: The backend finds the fastest route using OSRM.
4.  **HOS Simulation**:
    - The engine "drives" the virtual truck along the route.
    - Every 8 hours, it adds a 30m break.
    - Every 1,000 miles, it adds a 30m fuel stop.
    - If the 11h/14h daily limits are hit, it adds a 10h sleeper berth period.
    - It maps these events into 24-hour daily segments (Daily Logs).
5.  **Visualization**:
    - The frontend receives the route geometry and the array of daily logs.
    - The map updates to show the full path.
    - Each day is rendered as a separate "Log Sheet" with its own SVG grid and status table.

---

## ⚙️ HOS Rules Implemented

- **Property-carrying driver**: Standard rules for freight transportation.
- **70hrs / 8 days**: Tracks the overall cycle usage.
- **11-Hour Driving Limit**: Maximum driving time allowed after 10 consecutive hours off duty.
- **14-Hour Duty Limit**: Total on-duty window (including non-driving tasks).
- **30-Minute Rest Break**: Mandatory break after 8 hours of driving.
- **10-Hour Off Duty**: Minimum consecutive rest required between duty periods.

---

## 🛠️ How to Run

### **Prerequisites**
- Python 3.10+
- Node.js 20+

### **Backend Setup**
```bash
cd backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt # or install manually: django djangorestframework django-cors-headers requests geopy
python manage.py migrate
python manage.py runserver 8000
```

### **Frontend Setup**
```bash
cd frontend
npm install
npm run dev -- --port 3000
```

Access the app at `http://localhost:3000`.
