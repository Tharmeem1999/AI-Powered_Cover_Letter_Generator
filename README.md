# ✉️ AI-Powered Cover Letter Generator

A Streamlit application that generates hyper-personalized cover letters by analyzing job descriptions from career page URLs and matching them with your specific portfolio projects.

**🔴 [Live Demo](https://ai-poweredcoldemailgenerator-cjk4teged3gcdmvkbj3p4h.streamlit.app/)** (Hosted on Streamlit Community Cloud)

**🔴 [Live Demo](https://ai-powered-cover-letter-generator.onrender.com)** (Hosted on Render)

> **Note:** The live demo is currently tailored to my specific background (Data Science/AI). To use this for your own profile, please follow the **How to Customize** section below.

---

## How It Works

1. **Input:** User provides a URL to a job posting (e.g., from a company career page).
2. **Extraction & Cleaning:** The app scrapes the webpage content using `LangChain`'s `WebBaseLoader` and cleans it with regex (`utils.py`) to remove HTML tags, URLs, special characters, and extra whitespace.
3. **Analysis:** It utilizes **`openai/gpt-oss-120b` (via Groq)** and `JsonOutputParser` to extract structured job details (`Company name`, `role`, `experience`, `skills`, and `description`).
4. **Matching:** It loads your portfolio CSV into an in-memory vector database (`ChromaDB` `EphemeralClient`) and queries it for the top 2 projects matching the job's required skills.
5. **Generation:** The LLM generates a personalized cover letter highlighting your qualifications and linking to your most relevant portfolio projects, displayed in a copy-ready Markdown code block.

---

## Tech Stack

- **Python 3.12+** *(recommended for compatibility with ChromaDB & LangChain)*
- **Streamlit:** Frontend UI with `@st.cache_resource` for fast reruns.
- **LangChain:** LLM orchestration & web scraping (`langchain-groq`, `langchain-community`, `langchain-core`).
- **Groq API:** Fast inference running `openai/gpt-oss-120b`.
- **ChromaDB:** In-memory (`EphemeralClient`) vector store for semantic portfolio matching.
- **Pandas & python-dotenv:** Portfolio data loading and environment variable management.
- **pysqlite3-binary:** Linux SQLite compatibility shim for cloud deployments (Streamlit Community Cloud / Render).

---

## Project Structure

```text
AI-Powered_Cover_Letter_Generator/
├── app/
│   ├── resource/
│   │   └── my_portfolio.csv  # Your portfolio projects, GitHub links, and skills
│   ├── chains.py             # LLM chains (job extraction & cover letter generation)
│   ├── main.py               # Streamlit app entry point (includes Linux sqlite3 shim & caching)
│   ├── portfolio.py          # ChromaDB EphemeralClient vector store management
│   └── utils.py              # Text cleaning utilities
├── .env                      # Local environment variables (not committed)
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

---

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Tharmeem1999/AI-Powered_Cover_Letter_Generator.git
   cd AI-Powered_Cover_Letter_Generator
   ```

2. **Create and activate a virtual environment (recommended)**
   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up Environment Variables**
   Create a `.env` file in the project root directory and add your Groq API key:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

5. **Run the App**
   ```bash
   streamlit run app/main.py
   ```

---

## How to Customize (Make it Yours)

This project is currently set up with my personal portfolio and biographical details. If you want to clone this project to generate cover letters for **yourself**, update the following two files:

### 1. Update Your Portfolio (`app/resource/my_portfolio.csv`)

The `Portfolio` class in `app/portfolio.py` reads from `app/resource/my_portfolio.csv` to index and match your projects. Replace the existing rows with your own projects and ensure the CSV includes these exact column names:

- `Project` — Name or short description of your project (used for semantic search).
- `GitHub Link` — URL to your repository or live demo.
- `Skills` — Comma-separated skills/technologies used in the project.

### 2. Update Your Bio (`app/chains.py`)

The AI needs to know who you are to write the letter.

- Open `app/chains.py`.
- Locate the `write_CoverLetter` method.
- Find the `prompt_coverletter` variable.
- Rewrite the background text to reflect your name, degree, university, experience, and career goals.

**Example Change:**

*Current:*
```python
"You are Tharmeem Puthra, a recent BSc graduate from the University of Colombo..."
```

*Change to:*
```python
"You are [Your Name], a software engineer with 5 years of experience in..."
```

---

## Deployment

### Streamlit Community Cloud

1. Push your code to GitHub (make sure `requirements.txt` is in the repository root and includes `tokenizers<1` and `pysqlite3-binary; sys_platform == "linux"`).
2. Go to [share.streamlit.io](https://share.streamlit.io/) and click **Create app**.
3. Select your repository, branch (`main`), and set **Main file path** to `app/main.py`.
4. Open **Advanced settings**:
   - Select **Python 3.12**.
   - Under **Secrets**, add:
     ```toml
     GROQ_API_KEY = "your_groq_api_key_here"
     ```
5. Click **Save** and **Deploy**.

### Render

1. Create a **Web Service** connected to your GitHub repository.
2. **Build Command:** `pip install -r requirements.txt`
3. **Start Command:**
   ```bash
   streamlit run app/main.py --server.port=$PORT --server.address=0.0.0.0
   ```
4. **Environment Variables:** Add `GROQ_API_KEY` in the Render dashboard.

---

## Screenshot

<img width="1887" height="451" alt="App Screenshot" src="https://github.com/user-attachments/assets/78cb70f1-3b2a-4c0f-8f00-d6298672006f" />