# ContentFlow AI

**AI-powered content management for bloggers, writers, and digital marketers.**  
Built with Python Flask + IBM watsonx.ai Granite foundation models.

---

## Features

| Module | What it does |
|---|---|
| 🤖 **AI Chatbot** | Conversational assistant for blogging & content questions |
| 📊 **Dashboard** | Content stats, productivity overview, quick actions |
| 📝 **Article Manager** | Full CRUD for published articles with AI analysis sidebar |
| ✏️ **Draft Manager** | Track writing progress with word-count goals |
| 🔍 **Content Analyzer** | Summarizer, readability, categorizer, duplicate checker, FAQ & CTA generator |
| 🎯 **SEO Assistant** | Keywords, headline generator, meta descriptions, trending topics, internal links |
| 📅 **Content Calendar** | Schedule and track planned content |
| 📈 **Analytics** | Category distribution, status charts, AI schedule advisor |
| 👤 **Profile** | Edit bio, change password |
| ⚙️ **Settings** | Customise AI personality, tone, style, SEO preference, safety level |

All AI features use **IBM Granite** models via the **ibm-watsonx-ai** Python SDK.

---

## Project Structure

```
contentflow/
├── app.py                  # Flask application factory
├── config.py               # Environment-based configuration
├── requirements.txt
├── .env.example            # Sample environment variables
├── README.md
│
├── agent/
│   ├── __init__.py
│   ├── granite_agent.py    # IBM Granite SDK wrapper (all AI features)
│   ├── prompts.py          # All prompt templates
│   └── instructions.py     # Editable AGENT_INSTRUCTIONS + system prompt builder
│
├── models/
│   └── __init__.py         # SQLAlchemy models (User, Article, Draft, etc.)
│
├── routes/
│   ├── auth.py             # Login, Register, Logout
│   ├── dashboard.py        # Main dashboard
│   ├── chatbot.py          # AI chat sessions
│   ├── articles.py         # Articles + Drafts CRUD + AI quick actions
│   ├── analyzer.py         # Content analysis tools
│   ├── seo.py              # SEO tools
│   ├── productivity.py     # Analytics + Content Calendar
│   ├── profile.py          # User profile
│   └── settings.py         # AI agent + app settings
│
├── templates/
│   ├── base.html           # Sidebar layout
│   ├── auth/               # login.html, register.html
│   ├── dashboard/          # index.html
│   ├── chatbot/            # index.html
│   ├── articles/           # index, view, form, drafts, draft_form
│   ├── analyzer/           # index.html (6 tabbed tools)
│   ├── seo/                # index.html (5 tabbed tools)
│   ├── productivity/       # index.html, calendar.html
│   ├── profile/            # index.html
│   ├── settings/           # index.html
│   └── errors/             # 404.html, 500.html
│
└── static/
    ├── css/style.css
    └── js/main.js
```

---

## Quick Start

### 1. Clone & navigate

```bash
cd contentflow
```

### 2. Create virtual environment

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and fill in your credentials:

```env
WATSONX_API_KEY=your_ibm_cloud_api_key
WATSONX_PROJECT_ID=your_watsonx_project_id
WATSONX_URL=https://us-south.ml.cloud.ibm.com
SECRET_KEY=generate-a-strong-random-key
```

#### Getting IBM watsonx.ai credentials

1. Sign in to [IBM Cloud](https://cloud.ibm.com)
2. Create a **watsonx.ai** service instance
3. Copy your **API Key** from IAM → API keys
4. Copy your **Project ID** from watsonx.ai Studio → project settings

### 5. Run the application

```bash
python app.py
```

Open **http://localhost:5000** in your browser, register an account, and start using ContentFlow AI.

---

## Environment Variables

| Variable | Description | Default |
|---|---|---|
| `WATSONX_API_KEY` | IBM Cloud API Key | *(required for AI)* |
| `WATSONX_PROJECT_ID` | watsonx.ai Project ID | *(required for AI)* |
| `WATSONX_URL` | watsonx.ai service URL | `https://us-south.ml.cloud.ibm.com` |
| `SECRET_KEY` | Flask session secret | *(required)* |
| `FLASK_ENV` | `development` / `production` | `development` |
| `DATABASE_URL` | SQLAlchemy connection string | `sqlite:///contentflow.db` |

---

## Database Migration (MySQL/PostgreSQL)

To switch from SQLite to MySQL or PostgreSQL, simply change `DATABASE_URL` in `.env`:

```env
# MySQL
DATABASE_URL=mysql+pymysql://user:password@localhost/contentflow

# PostgreSQL
DATABASE_URL=postgresql://user:password@localhost/contentflow
```

Then install the driver:

```bash
pip install pymysql       # MySQL
pip install psycopg2-binary  # PostgreSQL
```

---

## Customising the AI Agent

Navigate to **Settings → AI Agent Settings** in the app, or edit [`agent/instructions.py`](agent/instructions.py) directly.

| Parameter | Options |
|---|---|
| `personality` | professional, friendly, mentor, creative, analytical |
| `writing_style` | informative, conversational, persuasive, narrative, technical |
| `tone` | neutral, formal, casual, enthusiastic, empathetic |
| `creativity` | 0.0 (precise) → 1.0 (creative) |
| `seo_preference` | minimal, balanced, aggressive |
| `response_length` | short, medium, long, auto |
| `safety_level` | standard, strict, relaxed |

---

## AI-Powered Features

All features use **IBM Granite** via `agent/granite_agent.py`:

- `granite_agent.summarize()` — Article summarization
- `granite_agent.categorize()` — Content categorization + topic clustering
- `granite_agent.get_seo_keywords()` — SEO keyword extraction
- `granite_agent.analyze_readability()` — Readability analysis
- `granite_agent.generate_titles()` — Headline generator
- `granite_agent.generate_meta_description()` — Meta description
- `granite_agent.improve_grammar()` — Grammar & tone improvement
- `granite_agent.generate_outline()` — Blog outline generator
- `granite_agent.generate_faq()` — FAQ generator
- `granite_agent.suggest_cta()` — Call-to-action suggestions
- `granite_agent.detect_repetition()` — Duplicate content detection
- `granite_agent.recommend_schedule()` — Publishing schedule advice
- `granite_agent.trending_topics()` — Trending topic recommendations
- `granite_agent.rewrite_paragraph()` — Paragraph rewriter
- `granite_agent.suggest_internal_links()` — Internal linking opportunities
- `granite_agent.chat()` — Conversational AI chatbot

---

## Production Deployment

```bash
# Install production WSGI server
pip install gunicorn

# Run (Linux/macOS)
gunicorn -w 4 -b 0.0.0.0:5000 app:app

# Windows alternative
waitress-serve --port=5000 app:app
```

Set `FLASK_ENV=production` and `DEBUG=False` in `.env` for production.

---

## IBM AI Responsible Use

This application follows IBM AI ethics principles:

- **Transparency**: Users are informed when content is AI-generated
- **Safety**: AI responses are guided by configurable safety levels
- **Fairness**: Neutral tone by default, no biased content generation
- **Privacy**: Credentials stored securely in `.env`, never in code

---

## License

MIT License — free to use, modify, and distribute.

---

*Made with IBM watsonx.ai Granite + Python Flask*
