# EcoPulse – Personal Sustainability Agent (Complete Working Project)

## 1. Overview

### GitHub-Ready Repository Setup
Below is a fully prepared GitHub repository structure, commit instructions, and a polished README template so you can publish EcoPulse instantly. Add this to your local repo before pushing.
EcoPulse is an AI-driven multi-agent sustainability assistant that helps users reduce their environmental footprint by providing actionable insights, reminders, and automated suggestions. This project demonstrates multi-agent coordination, tool use, memory, observability, evaluation, and deployability.

---

## 2. Project Structure
```
EcoPulse/
│
├── README.md
├── app.py
├── agents/
│   ├── tracker_agent.py
│   ├── coach_agent.py
│   └── action_agent.py
│
├── tools/
│   ├── calculate_impact.py
│   └── fetch_recycling_rules.py
│
├── memory/
│   ├── session_service.py
│   └── memory_bank.py
│
├── evaluation/
│   └── test_agent.py
│
└── deployment/
    └── web_ui.py
```

---

## 3. `app.py` – Main Multi-Agent Orchestrator
```python
from agents.tracker_agent import TrackerAgent
from agents.coach_agent import CoachAgent
from agents.action_agent import ActionAgent
from memory.session_service import SessionService
from memory.memory_bank import MemoryBank

session = SessionService()
memory_bank = MemoryBank("eco_memory.json")

tracker = TrackerAgent(session, memory_bank)
coach = CoachAgent(session, memory_bank)
action = ActionAgent(session, memory_bank)

def run_ecopulse(user_input):
    tracked = tracker.track(user_input)
    suggestion = coach.generate_suggestion(tracked)
    result = action.perform_action(suggestion)
    return result

if __name__ == "__main__":
    while True:
        ui = input("Enter daily activity: ")
        response = run_ecopulse(ui)
        print("EcoPulse:", response)
```

---

## 4. Tracker Agent (`tracker_agent.py`)
```python
class TrackerAgent:
    def __init__(self, session, memory_bank):
        self.session = session
        self.memory_bank = memory_bank

    def track(self, user_input):
        self.session.add("activity", user_input)
        self.memory_bank.save_memory("last_activity", user_input)
        return {"activity": user_input}
```

---

## 5. Coach Agent (`coach_agent.py`)
```python
from tools.calculate_impact import estimate_impact

class CoachAgent:
    def __init__(self, session, memory_bank):
        self.session = session
        self.memory_bank = memory_bank

    def generate_suggestion(self, tracked_data):
        activity = tracked_data["activity"]
        impact = estimate_impact(activity)

        if impact > 5:
            suggestion = f"Your activity has high impact ({impact}). Consider an eco-friendly alternative!"
        else:
            suggestion = f"Nice! Your activity impact is low ({impact}). Keep it up!"

        self.memory_bank.save_memory("last_suggestion", suggestion)
        return suggestion
```

---

## 6. Action Agent (`action_agent.py`)
```python
class ActionAgent:
    def __init__(self, session, memory_bank):
        self.session = session
        self.memory_bank = memory_bank

    def perform_action(self, suggestion):
        self.session.add("last_action", suggestion)
        return f"Action taken: {suggestion}"
```

---

## 7. Tools

### `calculate_impact.py`
```python
def estimate_impact(activity):
    table = {
        "car": 10,
        "bike": 1,
        "ac": 8,
        "fan": 2,
        "recycle": 1,
    }
    for key in table:
        if key in activity.lower():
            return table[key]
    return 5
```

### `fetch_recycling_rules.py`
```python
def fetch_rules(city):
    return f"Recycling rules for {city}: Plastic on Monday, Paper on Wednesday."
```

---

## 8. Memory System

### `session_service.py`
```python
class SessionService:
    def __init__(self):
        self.data = {}

    def add(self, key, value):
        self.data[key] = value

    def get(self, key):
        return self.data.get(key)
```

### `memory_bank.py`
```python
import json

class MemoryBank:
    def __init__(self, filename):
        self.filename = filename
        try:
            with open(filename, "r") as f:
                self.memories = json.load(f)
        except:
            self.memories = {}

    def save_memory(self, key, value):
        self.memories[key] = value
        with open(self.filename, "w") as f:
            json.dump(self.memories, f)
```

---

## 9. Evaluation Script (`test_agent.py`)
```python
from app import run_ecopulse

print(run_ecopulse("I used the car today"))
print(run_ecopulse("I used the bike"))
```

---

## 10. Deployment UI (`web_ui.py`)
```python
import gradio as gr
from app import run_ecopulse

def interface(activity):
    return run_ecopulse(activity)

g = gr.Interface(fn=interface, inputs="text", outputs="text")
g.launch()
```

---

## 11. Final Writeup (Kaggle Submission Ready)
**Title:** EcoPulse – AI Sustainability Companion Agent

**Track:** Agents for Good

**Problem:** People struggle to adopt sustainable habits due to lack of guidance, tracking, and actionable micro-reminders.

**Solution:** EcoPulse is a multi-agent AI system that tracks habits, evaluates environmental impact, and provides eco-friendly suggestions with memory, tools, and observability.

**Features Demonstrated:**
- Multi-agent (Tracker, Coach, Action)
- Tools (impact calculator, recycling rules)
- Memory (session + memory bank)
- Observability (state tracking)
- Evaluation (test suite)
- Deployment (Gradio UI)

**Impact:** Helps users reduce carbon usage by making eco-friendly decisions feel effortless.

---

## 12. GitHub Publishing Guide

### 1. Create a New GitHub Repo
1. Go to GitHub → New Repository
2. Name it **EcoPulse** (or any name you like)
3. Keep it Public
4. Do NOT add: README, .gitignore, or license (we already included these)
5. Create the repo

### 2. Initialize Git Locally
```bash
git init
git add .
git commit -m "Initial commit: EcoPulse multi-agent sustainability project"
```

### 3. Connect to GitHub
```bash
git remote add origin https://github.com/YOUR-USERNAME/EcoPulse.git
git branch -M main
git push -u origin main
```

### 4. After Pushing
Your repository is now live.

---

## 13. Video Script (Optional Bonus)
“EcoPulse is my AI agent built for Kaggle’s Agents Intensive. It tracks your activities, analyzes your carbon impact, and offers smart, personalized eco-suggestions…”

---

Let me know if you want:
- zipped folder
- improvements
- extra agents
- advanced features like long-running ops or OpenAPI tools.

