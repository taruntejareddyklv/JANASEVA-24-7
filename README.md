# 🇮🇳 JANASEVA 24×7
### Citizen-First Public Services & Legal Guidance

**Your Problem. Our Guidance. A Better Tomorrow.**

JANASEVA 24×7 is a multilingual, AI-powered citizen assistance application designed to help people understand public services, navigate common legal issues, prepare grievance drafts, and discover relevant government offices.

🌐 **Live Demo:** https://janaseva-24-7.onrender.com

## ✨ Key Features

- **Multilingual Assistance:** Supports English and Indian regional languages.
- **AI-Powered Guidance:** Helps users understand public services and common legal concerns.
- **Legal Issue Triage:** Provides structured guidance based on the user's issue.
- **Grievance Drafting:** Helps prepare grievance application drafts.
- **Service Checklists:** Provides guidance on documents and service requirements.
- **Office Discovery:** Helps users discover nearby relevant offices.
- **Interactive Maps:** Uses map-based office discovery.
- **Case History:** Uses SQLite to maintain application case history.

## 🛠️ Technology Stack

- Python
- Gradio
- Google Gemini API (optional AI integration)
- SQLite
- Folium
- OpenStreetMap

## 🏗️ Project Architecture

1. User interacts with the Gradio interface.
2. The application processes the user's request.
3. Guidance and relevant information are generated.
4. Python-based application logic manages the workflow.
5. SQLite supports case-history storage.
6. Mapping tools help users discover relevant offices.

## 🚀 Live Application

Visit JANASEVA here:

https://janaseva-24-7.onrender.com

## 💻 Installation

Clone the repository:

```bash
git clone https://github.com/taruntejareddyklv/JANASEVA-24-7.git
```

Move into the project folder:

```bash
cd JANASEVA-24-7
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure your Gemini API key as an environment variable if using Gemini integration:

```bash
GEMINI_API_KEY=your_api_key
```

Run the application:

```bash
python app.py
```

## 🔐 Important Disclaimer

JANASEVA provides general information and guidance. It is not a substitute for professional legal advice and does not officially submit government applications or grievances on behalf of users. Always verify requirements with the relevant government department.

## 👨‍💻 Developer

**Tarun Teja Reddy**
## 📸 Application Screenshots

### Homepage
![JANASEVA Homepage](screenshots/homepage.png)

### AI Chatbot Response
![JANASEVA Chatbot](screenshots/chatbot-response.png)

GitHub: https://github.com/taruntejareddyklv

---

*Built with the goal of making public-service information more accessible to everyone.*
