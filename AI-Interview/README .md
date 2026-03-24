# Result Review Interface
### AI Interview & Assessment System — Integration Phase
**Module:** Result Review Interface Integration  
**Developer:** Pearl Mahajan  
**Team:** Integration Team 4 – Frontend, Reporting & Data Systems  
**Deadline:** 20/03/2026

---

## 📌 What This Module Does

This is the **frontend result review interface** for the AI Interview & Assessment System. After a candidate completes an interview session, this interface displays:

- ✅ Candidate's answers (fetched live from backend)
- ✅ AI-generated evaluation feedback per answer
- ✅ Score per question (0–10 scale)
- ✅ Final cumulative score
- ✅ Session summary (status, questions attempted)

---

## 🗂️ Project Structure

```
result-review/
└── index.html        ← Main frontend file (this module)

LIFECYCLE/            ← Backend (by Kota OmSrikar, Integration Team 1)
├── main.py           ← FastAPI server — runs on port 8001
├── session_manager.py
├── evaluation_system.py
├── models.py
├── db_models.py
├── db_repository.py
└── requirements.txt
```

---

## ⚙️ Prerequisites

- Python 3.10+
- VS Code with **Live Server** extension installed
- Git installed

---

## 🚀 How to Run

### Step 1 — Install backend dependencies

```bash
cd LIFECYCLE
pip install fastapi uvicorn sqlalchemy pydantic
```

### Step 2 — Start the backend

```bash
python main.py
```

You should see:
```
Uvicorn running on http://0.0.0.0:8001
```

### Step 3 — Get a Session ID

Open your browser and go to:
```
http://localhost:8001/docs
```
- Click **POST /api/sessions/start**
- Click **Try it out** → **Execute**
- Copy the `sessionId` from the response

### Step 4 — Open the frontend

In VS Code, right-click `index.html` → **Open with Live Server**

Your browser opens at:
```
http://127.0.0.1:5500/index.html
```

### Step 5 — Load Results

- **Backend URL:** `http://localhost:8001`
- **Session ID:** paste the UUID from Step 3
- Click **Load Results →**

---

## 🔌 API Endpoints Used

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/sessions/{id}/results` | Fetches session summary + final score |
| GET | `/api/sessions/{id}/answers` | Fetches all answers + AI feedback |

### Sample Response — `/results`
```json
{
  "sessionId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "candidateId": "42",
  "status": "completed",
  "finalScore": 34.76,
  "questionsAttempted": 5
}
```

### Sample Response — `/answers`
```json
{
  "answers": [
    {
      "questionId": "uuid-...",
      "text": "Candidate's answer here",
      "score": 8.5,
      "feedback": "Good attempt. Could elaborate on..."
    }
  ]
}
```

---

## 🎨 UI Features

- Live connection status bar (green = connected to backend)
- Per-answer score chip with color coding:
  - 🟢 Green = score ≥ 7.5 (strong answer)
  - 🟡 Yellow = score 5.0–7.4 (average answer)
  - 🔴 Red = score < 5.0 (weak answer)
- AI feedback progress bar per answer
- Session summary cards (attempted, avg score, status)

---

## ⚠️ Common Issues

| Problem | Fix |
|---------|-----|
| `Failed to fetch` error | Make sure `python main.py` is running in the LIFECYCLE folder |
| Session not found | Sessions reset when backend restarts — create a new session from `/docs` |
| Open as `file://` instead of `127.0.0.1` | Use Live Server (right-click → Open with Live Server) |
| Port 8001 already in use | Run: `netstat -ano | findstr :8001` then `taskkill /PID <number> /F` |

---

## 🔗 Related Modules

| Module | Developer | Role |
|--------|-----------|------|
| Assessment Session Management | Kota OmSrikar | Provides the backend API this module connects to |
| LLM Evaluation Pipeline | Dhwanil Patel | Generates the AI scores and feedback |
| Final Scoring Engine | Shreeya M | Computes the final score displayed |
| Assessment Interface Backend | Harsh Lagwal | Frontend ↔ backend connection layer |

---

## 📄 License

Internal project — AI Interview & Assessment System, Integration Phase 2026.
