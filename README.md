# 🎓 ScholarAssist

**AI-powered scholarship matchmaker chatbot** that helps students discover scholarships they are eligible for, based on class/standard, field of study, state, income bracket, and gender.

# *Link*
https://scholarshipassistant.streamlit.app/

## ✨ Features

- **Personalized Matching:** recommends scholarships using multiple student attributes.
- **Two-Stage LLM Pipeline:** a zero-temperature intent classifier filters queries before routing valid ones to a context-aware matching agent, reducing irrelevant responses and improving recommendation precision.
- **Multi-Turn Memory:** conversation history is persisted via Streamlit session state, so the bot cross-references earlier answers and avoids repeat questions.
- **Consistent Responses:** structured system prompts enforce clean markdown formatting across all scholarship response types.
- **Secure Configuration:** API keys are managed through Streamlit Secrets.

## 🧠 How It Works

```
User Query → Intent Classifier (temp = 0) → Scholarship Matching Agent → Formatted Response
                     │
                     └── Irrelevant queries are filtered out
```

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Python |
| Frontend | Streamlit |
| LLM | LLaMA 3.3-70B |
| Inference | Groq API |

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Add your Groq API key** in `.streamlit/secrets.toml`
   ```toml
   GROQ_API_KEY = "your_groq_api_key"
   ```

4. **Run the app**
   ```bash
   streamlit run app.py
   ```

## ☁️ Deployment

Deploy on **Streamlit Community Cloud** and add `GROQ_API_KEY` under **Manage app → Settings → Secrets**.

## 🔐 Security

Never commit API keys. Keep `.env` and `.streamlit/secrets.toml` in `.gitignore`.

## 👩‍💻 Author

**Sonal**, B.E. AI & ML, BMS College of Engineering
