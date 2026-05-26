# 🧠 Emotion & Stress Analysis System

> Real-time multimodal emotion and stress detection using facial expressions and voice analysis — powered by DeepFace (CNN) + SVM voice classifier, served by Flask + Socket.IO with a React + Vite frontend.

---

## 📋 Requirements

| Tool | Version |
|------|---------|
| Python | 3.10+ |
| Node.js | 18+ |
| pip | latest |

> No external database required — uses SQLite (auto-created on first run).

---

## 🚀 Quick Start

### 1. Install Python dependencies
```bash
cd backend
pip install -r requirements.txt
```

### 2. Train the voice stress model (one-time)
```bash
cd ..
python scripts/train_voice_model.py
```
Output: `backend/models/voice_stress_model.pkl` + `voice_stress_scaler.pkl`

### 3. Install frontend dependencies
```bash
cd frontend
npm install
```

### 4. Launch both servers
```
Double-click: start.bat
```
Or manually:
```bash
# Terminal 1
cd backend
python app.py

# Terminal 2
cd frontend
node node_modules/vite/bin/vite.js --host
```

### 5. Open in browser
```
http://localhost:5173
```

---

## 🏗️ Architecture

```
Browser (React + Vite :5173)
  │
  ├─ WebSocket → Flask-SocketIO (:5000)
  │     ├── analyze_frame  → DeepFace CNN → emotion_result
  │     └── analyze_audio  → librosa+SVM  → stress_result (fused)
  │
  └─ REST API → /api/history | /api/summary | /api/status
                      ↓
                  SQLite (sessions.db)
```

### Fusion Logic
```
face_score  = emotion_stress_table[emotion]   # 0.0–1.0
voice_score = voice_label_table[voice_state]  # 0.0–1.0
final_score = 0.60 × face_score + 0.40 × voice_score

< 0.35 → Low Stress
< 0.65 → Medium Stress
≥ 0.65 → High Stress
```

---

## 📁 Project Structure

```
├── backend/
│   ├── app.py                  # Flask + Socket.IO server
│   ├── config.py               # Constants, paths, weights
│   ├── requirements.txt
│   ├── data/
│   │   └── sessions.db         # SQLite (auto-created)
│   ├── models/
│   │   ├── voice_stress_model.pkl
│   │   └── voice_stress_scaler.pkl
│   └── modules/
│       ├── face_emotion.py     # DeepFace wrapper
│       ├── voice_stress.py     # librosa + SVM
│       ├── fusion.py           # Weighted multimodal fusion
│       └── database.py         # SQLite CRUD
├── frontend/
│   └── src/
│       ├── context/SocketContext.jsx
│       ├── hooks/useCamera.js
│       ├── hooks/useMicrophone.js
│       └── components/
│           ├── Header.jsx
│           ├── CameraCard.jsx
│           ├── EmotionCard.jsx
│           ├── StressGauge.jsx
│           ├── HistoryChart.jsx
│           ├── SummaryCard.jsx
│           ├── EmotionPieChart.jsx
│           ├── ActivityLog.jsx
│           └── Toast.jsx
├── scripts/
│   └── train_voice_model.py
├── start.bat                   # ← Launch everything
└── build_frontend.bat          # ← Build React for production
```

---

## 🎛️ Configuration

Edit `backend/config.py` to adjust:

| Setting | Default | Description |
|---------|---------|-------------|
| `FACE_WEIGHT` | 0.60 | Weight of face pipeline in fusion |
| `VOICE_WEIGHT` | 0.40 | Weight of voice pipeline in fusion |
| `STRESS_LOW_MAX` | 0.35 | Threshold for Low stress |
| `STRESS_MEDIUM_MAX` | 0.65 | Threshold for Medium stress |
| `AUDIO_CHUNK_SECONDS` | 3 | Audio recording chunk length |

---

## 🎯 Output

| Output | Description |
|--------|-------------|
| **Emotion label** | happy · sad · angry · fear · disgust · surprise · neutral |
| **Confidence** | 0–100% confidence in that emotion |
| **Voice state** | calm · neutral · stressed · nervous |
| **Stress level** | Low · Medium · High |
| **Stress score** | 0–100% continuous score |
| **Session history** | Stored in SQLite, visualised in real-time chart |

---

## 🔧 Troubleshooting

| Issue | Fix |
|-------|-----|
| First analysis is slow | Normal — DeepFace downloads models. Wait for "Models Ready" banner. |
| Camera/mic not working | Check browser permissions (allow camera + microphone) |
| `soundfile` error on audio | Resolved — frontend converts WebM → WAV before sending |
| Port 5000 already in use | `set PORT=5001 && python app.py` |
| Vite `EBADENGINE` warnings | Non-blocking — app runs fine on Node 20.17 |
