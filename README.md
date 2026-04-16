# FactoryShield AI

**Real-time Industrial Equipment Monitoring and Predictive Maintenance Platform**

A comprehensive system for monitoring factory equipment health through sensor data, machine learning predictions, and interactive dashboards. Combines phone accelerometer telemetry, ML-based fault detection, and real-time WebSocket communication.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [API & WebSocket](#api--websocket)
- [Development](#development)
- [Contributing](#contributing)

---

## Overview

FactoryShield AI is a predictive maintenance platform that:
- Collects real-time accelerometer data from mobile devices
- Processes telemetry using machine learning models
- Predicts equipment failures before they occur
- Provides interactive dashboards for monitoring
- Communicates via WebSocket for real-time updates

**Tech Stack:**
- **Backend:** Python (ML, data processing, telemetry)
- **Frontend:** React + Vite + Three.js + Recharts
- **Communication:** WebSocket (Node.js relay server)
- **ML Models:** Supervised and unsupervised learning pipelines

---

## Features

✅ **Real-Time Monitoring**
- Live accelerometer data streaming from mobile devices
- WebSocket-based communication for instantaneous updates

✅ **Predictive Maintenance**
- Multiple ML models (supervised & unsupervised learning)
- Anomaly detection and fault prediction
- Equipment health scoring

✅ **Interactive Dashboard**
- 3D visualization of equipment status
- Real-time metrics and charts
- Model performance comparisons
- Historical trend analysis

✅ **Data Processing**
- Feature extraction from raw telemetry
- Multi-dataset support (CWRU, NASA datasets)
- Scalable data pipeline

---

## Project Structure

```
TEAM-API/
├── server.js                      # WebSocket relay server
├── vite.config.js                 # Vite configuration
├── package.json                   # Node.js dependencies
├── src/                           # React frontend
│   ├── App.jsx                   # Main app component
│   ├── main.jsx                  # Entry point
│   ├── index.css                 # Global styles
│   ├── components/               # React components
│   │   ├── Dashboard.jsx         # Main dashboard
│   │   └── ModelComparison.jsx   # ML model comparison view
│   ├── hooks/                    # Custom React hooks
│   │   ├── useAccelerometer.js   # Phone sensor hook
│   │   └── useMetricsSocket.js   # WebSocket metrics hook
│   └── store/                    # State management
│       └── useStore.js           # Zustand store
├── python_dashboard/             # Python backend services
│   ├── main.py                   # Core engine entry point
│   ├── ml_pipeline.py            # ML model pipeline
│   ├── models.py                 # Model definitions
│   ├── train_models.py           # Model training script
│   ├── supervised_models.py      # Supervised learning models
│   ├── unsupervised_models.py    # Unsupervised learning models
│   ├── telemetry_processor.py    # Raw data processing
│   └── simulate_telemetry.py     # Test data generation
├── datasets/                     # Training & test data
│   ├── cwru_unsupervised_features.csv
│   ├── nasa_test4_features.csv
│   └── feature_time_48k_2048_load_1.csv
├── research/                     # Research notes & documentation
└── index.html                    # HTML entry point

```

---

## Prerequisites

### System Requirements
- **Node.js:** v16+ (for frontend & WebSocket server)
- **Python:** 3.8+ (for ML backend)
- **pip:** Package manager for Python

### Required Knowledge
- JavaScript/React (frontend)
- Python (backend/ML)
- WebSocket protocols
- Machine learning basics

---

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/TEAM-API.git
cd TEAM-API
```

### 2. Frontend Setup

```bash
# Install Node.js dependencies
npm install
```

### 3. Backend Setup

```bash
# Create Python virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt
```

---

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
# Frontend
VITE_WEBSOCKET_URL=ws://localhost:8765
VITE_API_URL=http://localhost:5000

# Backend
FLASK_ENV=development
PYTHON_ENV=development
MODEL_PATH=./models/
DATA_PATH=./datasets/
```

### Port Configuration

- **Frontend (Vite):** `http://localhost:5173`
- **WebSocket Server:** `ws://localhost:8765`
- **Python Backend:** `http://localhost:5000` (if Flask enabled)

---

## Running the Application

### Option 1: Development Mode (All Services)

**Terminal 1 - WebSocket Server:**
```bash
node server.js
# Server running on ws://localhost:8765
```

**Terminal 2 - Frontend:**
```bash
npm run dev
# Vite dev server running on http://localhost:5173
```

**Terminal 3 - Python Backend:**
```bash
# Activate venv first
venv\Scripts\activate  # Windows
source venv/bin/activate  # macOS/Linux

# Run main engine
python python_dashboard/main.py
```

### Option 2: Production Build

```bash
# Build frontend
npm run build

# Preview production build
npm run preview

# Backend runs same as development
python python_dashboard/main.py
```

---

## API & WebSocket

### WebSocket Events

**Phone → Server → Dashboard**
```javascript
// Accelerometer data
{
  type: 'sensor_data',
  deviceId: 'phone-1',
  timestamp: 1634567890,
  acceleration: { x, y, z },
  vibration: number,
  temperature: number
}

// Health prediction
{
  type: 'prediction',
  equipmentId: 'pump-1',
  failureRisk: 0.85,
  ttf: '24h',  // Time to failure estimate
  anomalyScore: 0.92
}
```

### HTTP Endpoints (WebSocket Server)

- `GET /status` - Server status & connected clients
- `GET /` - Service info

### Python ML Pipeline

Key modules:
- `train_models.py` - Train all models
- `models.py` - Model architecture definitions
- `telemetry_processor.py` - Data preprocessing
- `ml_pipeline.py` - Complete inference pipeline

---

## Development

### Frontend Development

```bash
# Run dev server with hot reload
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

### Backend Development

```bash
# Train models
python python_dashboard/train_models.py

# Test telemetry processing
python python_dashboard/simulate_telemetry.py

# Run ML pipeline
python python_dashboard/main.py
```

### Code Structure

- **React Components:** Functional components with hooks
- **State Management:** Zustand for lightweight state
- **Data Flow:** WebSocket → Component → Store → UI
- **Python:** Modular pipeline with separate concerns

---

## Troubleshooting

### WebSocket Connection Issues
- Ensure `server.js` is running on port 8765
- Check firewall settings
- Verify `VITE_WEBSOCKET_URL` matches server address

### Python Import Errors
- Activate virtual environment: `venv\Scripts\activate`
- Reinstall dependencies: `pip install -r requirements.txt`
- Check Python version: `python --version` (must be 3.8+)

### Frontend Build Errors
- Clear node_modules: `rm -rf node_modules && npm install`
- Clear Vite cache: `rm -rf .vite`
- Check Node version: `node --version` (must be v16+)

---

## Performance Metrics

The system tracks:
- **Equipment Health Score:** 0-100 (higher = healthier)
- **Failure Risk:** 0-1 probability (higher = higher risk)
- **Time to Failure (TTF):** Estimated hours until failure
- **Anomaly Score:** Detection confidence 0-1

---

## Data Flow

```
Phone Accelerometer
    ↓
WebSocket → server.js
    ↓
Python Telemetry Processor
    ↓
ML Pipeline (Models)
    ↓
Predictions & Metrics
    ↓
WebSocket → React Dashboard
    ↓
User Interface & Visualization
```

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/your-feature`
5. Submit a pull request

---

## License

This project is proprietary. All rights reserved.

---

## Support & Contact

For issues, questions, or suggestions:
- Open an issue on GitHub
- Contact the development team

---

## Changelog

### v1.0.0
- ✅ Complete ML pipeline implementation
- ✅ Real-time WebSocket communication
- ✅ Interactive React dashboard
- ✅ Predictive maintenance models
- ✅ Multi-dataset support
- ✅ 3D equipment visualization

---

**Last Updated:** April 2026  
**Status:** Active Development
