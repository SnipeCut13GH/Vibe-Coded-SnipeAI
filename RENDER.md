# 🚀 Deploying Snipe AI on Render

This project is fully configured and optimized for a seamless Python deployment on Render. Follow the simple steps below to get your app online:

## 🌐 Render Web Service Settings

When creating a new **Web Service** on Render, configure it with the following settings:

| Setting | Value |
| :--- | :--- |
| **Runtime** | `Python` |
| **Build Command** | `pip install -r requirements.txt` |
| **Start Command** | `gunicorn server:app` |

---

## 🔑 Environment Variables (Optional but Recommended)

Add these keys in the **Environment** tab of your Render service dashboard:

- `GEMINI_API_KEY`: Your Google Gemini Developer API key.
- `GROQ_API_KEY`: Your Groq platform access key.

---

## 📁 Architecture Details

- **Backend:** `server.py` is the lightweight Flask application serving state endpoints, session nodes, and model connection lines.
- **Frontend:** HTML templates are placed inside `/templates` (`templates/index.html`).
- **Dependencies:** Specified in `requirements.txt`.
- **Database:** Flat file JSON nodes inside `/storage_vault` with synchronous disk atomic persistence writes.
