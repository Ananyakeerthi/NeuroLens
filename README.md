# NeuroLens 🧠
### Real-Time Neuro-Cognitive Fatigue & Burnout Detection via Webcam

---
## 🔍 What is NeuroLens?
**NeuroLens** is a real-time cognitive fatigue and burnout detection system that uses only your laptop webcam — no wearables, no sensors, no special hardware.
It analyzes facial micro-signals every frame using **MediaPipe FaceMesh** (478 landmarks) and computes clinical-grade cognitive load scores in real time, displayed on a sleek dark-mode medical dashboard.
---
## ✨ Features
- 📷 **Live webcam feed** with facial landmark mesh overlay
- 👁 **Blink rate & asymmetry detection** using Eye Aspect Ratio (EAR)
- 🧠 **4 AI-computed cognitive indices** updated every 800ms
- 📊 **Animated burnout risk meter** (0–100 score)
- 📈 **Real-time trend sparkline** chart
- 🏥 **Hospital locator** (auto-triggers at Critical risk via OpenStreetMap — no API key needed)
- 🌑 **Dark mode medical-futuristic UI**
---
## 🎯 Detected Signals
| Signal | Method |
|---|---|
| Blink Rate | EAR threshold crossing count / elapsed time |
| Blink Asymmetry | Left vs right EAR difference |
| Pupil Movement | Iris landmark variance (refined landmarks 468–477) |
| Brow Tension | Eye-top to brow-midpoint distance |
| Jaw Clenching | Upper/lower lip landmark gap vs jaw width |
| Lip Compression | Lip corner span vs jaw width ratio |
| Forward Head Tilt | Nose-to-eye-midpoint angular offset |
| Micro Nods | Head tilt temporal variance |
---
## 📐 Scoring Formulas

### Eye Aspect Ratio (EAR)
```
EAR = vertical_eye_distance / horizontal_eye_distance
Blink detected when EAR < 0.15
```

### Ocular Strain Index (OSI)
```
OSI = ( 0.35 × (20 - blink_rate) / 20
+ 0.25 × (0.25 - EAR_mean) / 0.25
+ 0.20 × (1 - EAR_std × 20)
+ 0.20 × asymmetry × 5 ) × 100
```

### Facial Tension Score (FTS)
```
FTS = ( 0.40 × (1 - brow_distance_norm)
+ 0.35 × jaw_openness_norm
+ 0.25 × (1 - lip_compression_norm) ) × 100
```

### Attention Stability Index (ASI)
```
ASI = (1 - 0.60 × pupil_variance × 50 - 0.40 × head_tilt_variance / 10) × 100
```

### Burnout Risk Score (BRS)
```
BRS = 0.35 × OSI + 0.25 × FTS + 0.25 × (100 - ASI) + 0.15 × head_tilt_mean / 15 × 100
```

### Risk Levels
| Score | Level |
|---|---|
| 0 – 24 | 🟢 Low |
| 25 – 49 | 🟡 Moderate |
| 50 – 74 | 🟠 High |
| 75 – 100 | 🔴 Critical |

---

## 🗂 Project Structure

```
neuroLens/
├── app.py              # Flask backend + MediaPipe processing
├── requirements.txt    # Python dependencies
├── templates/
│   └── index.html      # Dashboard UI
└── static/
    ├── style.css        # Dark futuristic theme
    └── script.js         # Live polling, chart, hospital locator
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Python 3.9+
- Webcam
- pip

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/neuroLens.git
cd neuroLens
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run
```bash
python app.py
```

### 4. Open in browser
```
http://localhost:5000
```

Allow webcam access when prompted. Analysis begins immediately.

---



---

## 🖥 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JS, Canvas API |
| Backend | Python, Flask |
| AI / CV | MediaPipe FaceMesh, OpenCV |
| Maps | OpenStreetMap Overpass API |
| Fonts | Google Fonts (Orbitron, Inter) |

---

## 📸 Dashboard Overview

| Panel | Content |
|---|---|
| Left | Live webcam with mesh overlay, blink/head/jaw stats |
| Center | Animated arc burnout meter, index bars, AI explanation |
| Right | Metric cards, risk trend chart, hospital locator |

---

## ⚠️ Disclaimer

NeuroLens is a **research and hackathon demo project**. It is not a certified medical device and should not be used for clinical diagnosis. Always consult a qualified healthcare professional for medical concerns.

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 🙌 Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you'd like to change.

---
