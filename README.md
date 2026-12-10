TO GO LIVE:https://onsbenameur23-dotcom.github.io/crimonea/

# crimonea
# 🧠 CRIMONÉA
### AI-Powered Crime Prevention Platform

**Comprendre pour prévenir. Sensibiliser pour protéger.**

CRIMONÉA is an AI-powered web platform designed to contribute to crime prevention through behavioral awareness, psychological education, and intelligent assistance.

The project aims to promote a better understanding of human behavior, encourage emotional self-awareness, and raise awareness about factors associated with violence and criminal behavior.

> Our mission is not to label individuals as criminals, but to encourage prevention, awareness, and access to appropriate support.

---

## 🎯 Project Objectives

- Contribute to crime and violence prevention.
- Promote mental health awareness.
- Encourage emotional self-awareness and anger management.
- Explore psychosocial factors associated with violent behavior.
- Raise awareness about the influence of alcohol and drug use.
- Provide access to preventive resources and psychological support.

## ✨ Main Features

### 1. Behavioral Questionnaires
Interactive questionnaires exploring:
- Emotional regulation.
- Anger management.
- Impulsivity and self-control.
- Empathy and social relationships.
- Conflict management.
- Stress and psychosocial factors.

Questionnaires are designed for self-reflection and prevention, not criminal profiling or psychological diagnosis.

### 2. AI-Powered Chatbot
Integration with **Google Gemini** to provide:
- Natural conversational interactions.
- Emotional support and self-reflection.
- Personalized prevention recommendations.
- Information about violence and conflict management.
- Guidance toward professional resources.

### 3. Crime Prevention & Awareness
An educational space dedicated to:
- Understanding violence and criminal behavior.
- Learning about risk and protective factors.
- Understanding addiction-related risks.
- Discovering non-violent conflict resolution strategies.
- Promoting mental health awareness.

### 4. Statistics & Insights
A dashboard designed to present:
- Crime-related statistics.
- Behavioral and psychosocial information.
- Prevention indicators.
- Educational resources based on reliable sources.

### 5. Psychological Support
Future integration of qualified psychologists and specialized professionals to facilitate access to human support.

---

## 🤖 Artificial Intelligence

CRIMONÉA plans to use **Google Gemini** as its conversational AI model.

A future Retrieval-Augmented Generation (RAG) architecture will allow the assistant to retrieve information from reliable scientific and institutional resources.

The AI will support awareness and prevention. It will not diagnose mental disorders, predict criminality, or classify individuals as dangerous.

## 🛠️ Technologies

| Technology | Purpose |
|---|---|
| React.js | Frontend interface |
| CSS | User interface and design |
| Python | Backend development |
| Flask | REST API |
| SQLite | Database |
| Google Gemini | AI assistant |
| RAG | Document-based information retrieval |

## 📁 Project Structure

```text
CRIMONEA/
│
├── web/
│   ├── src/
│   │   ├── main.jsx
│   │   └── style.css
│   ├── index.html
│   └── package.json
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   └── .env
│
├── extension/
│   ├── manifest.json
│   ├── background.js
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
│
├── README.md
└── .gitignore
```

The main product is a web platform. Browser extension functionality is considered complementary.

## ⚙️ Installation & Setup

### Prerequisites

- Python 3
- Node.js and npm
- Git
- Google Gemini API key

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd CRIMONEA
```

### 2. Configure the backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file inside the backend directory:

```env
GEMINI_API_KEY=YOUR_API_KEY
```

### 3. Start the backend

```bash
python3 app.py
```

### 4. Start the frontend

Open another terminal:

```bash
cd web
npm install
npm run dev
```

Open the local URL displayed by Vite, usually:

```text
http://localhost:5173/
```

## 🔐 Privacy & Ethical Principles

CRIMONÉA is designed around responsible AI principles:

- Explicit user consent.
- Privacy and personal data protection.
- No automated criminality predictions.
- No automated psychological diagnoses.
- No automatic police reporting or individual surveillance.
- Human professional support when appropriate.
- Transparent use of AI-generated recommendations.

Behavioral responses, internet searches, emotions, and mental health difficulties are not evidence of criminal intent.

## 🚀 Future Improvements

- Full Google Gemini integration.
- Advanced interactive behavioral questionnaires.
- Reliable scientific document database.
- RAG-based AI responses.
- Updated crime statistics from official sources.
- Professional psychological support integration.
- Multilingual interface.
- Improved analytics and reporting.
- Browser extension integration.

## 🌍 Vision

CRIMONÉA aims to demonstrate how artificial intelligence can be used responsibly to support crime prevention, behavioral awareness, and mental health education.

**Understand behavior. Encourage prevention. Build a safer society.**

---

### 📌 Project Status

Academic project — Development and prototyping phase.

*CRIMONÉA — AI for Prevention, Awareness & Human Understanding.*
