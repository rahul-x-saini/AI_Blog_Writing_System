# 📝 AI Blog Writing Agent

An intelligent multi-agent blog generation system built using **LangGraph** that automatically plans, researches, writes, and illustrates high-quality technical blogs.

The system dynamically decides whether web research is required, creates a structured writing plan, generates blog sections in parallel using specialized AI workers, produces technical diagrams with Gemini Image Generation, and exports publication-ready Markdown with embedded images.

---

## ✨ Features

- 🤖 Multi-Agent Architecture using LangGraph
- 🧠 Intelligent Router that decides if external research is required
- 🔍 Automatic Web Research using Tavily Search API
- 📋 AI-powered Blog Planning and Task Decomposition
- ⚡ Parallel Section Generation using LangGraph Fan-Out Workers
- 🔄 Reducer pipeline that merges all generated sections
- 🖼️ Automatic Technical Diagram Generation using Gemini Image API
- 📄 Markdown Export with Embedded Images
- 📦 Download Complete Blog Bundle (Markdown + Images)
- 📚 Built-in Blog History Viewer
- 🎯 Adaptive workflow supporting:
  - Closed-book generation
  - Hybrid generation
  - Open-book generation

---

# 🏗 Architecture

```
                    User Topic
                         │
                  ┌──────▼──────┐
                  │   Router     │
                  └──────┬──────┘
                         │
         ┌───────────────┴───────────────┐
         │                               │
 Closed Book                     Research Required
         │                               │
         │                     Tavily Web Search
         │                               │
         └───────────────┬───────────────┘
                         ▼
                  Orchestrator Agent
               (Creates Blog Plan)
                         │
              Fan-Out Parallel Workers
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
      Section 1      Section 2      Section N
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                  Merge Content
                         ▼
               Image Planning Agent
                         ▼
          Gemini Image Generation
                         ▼
              Final Markdown Blog
```

---

# 🛠 Tech Stack

### AI Framework

- LangGraph
- LangChain
- OpenAI GPT-4.1 Mini

### Research

- Tavily Search API

### Image Generation

- Gemini 2.5 Flash Image

### Frontend

- Streamlit

### Backend

- Python

### Data Models

- Pydantic

---

# 📂 Project Structure

```
.
├── backend.py              # LangGraph multi-agent workflow
├── frontend.py             # Streamlit interface             
├── .env
├── .gitignore
├── requirements.txt
└── README.md
├── images/                 # Generated diagrams
│   ├── diagram1.png
│   ├── diagram2.png
│   └── ...
├── ai_agents_explained.md
├── building_rag_systems.md
└── future_of_llms.md
```

---

# 🧠 Workflow

### 1. Router Agent

Analyzes the user's topic and decides whether:

- Closed-book generation
- Hybrid generation
- Open-book generation

is required.

---

### 2. Research Agent

If research is needed:

- Generates optimized search queries
- Retrieves relevant information using Tavily
- Filters and structures evidence

---

### 3. Orchestrator Agent

Creates a structured blog plan including:

- Blog title
- Audience
- Tone
- Writing tasks
- Word targets
- Research requirements

---

### 4. Parallel Worker Agents

Each worker independently writes one section of the blog.

Workers receive:

- Individual task
- Research evidence
- Blog constraints
- Style guidelines

Sections are generated simultaneously to improve speed.

---

### 5. Reducer

Collects every generated section and merges them into a single Markdown document.

---

### 6. Image Planner

Analyzes the complete blog and determines:

- Whether diagrams are necessary
- Best locations for diagrams
- Image prompts
- Captions
- Alt text

---

### 7. Image Generator

Uses Gemini Image Generation to create technical illustrations and automatically embeds them into the Markdown document.

---

### 8. Streamlit Interface

The frontend provides:

- Blog generation
- Progress tracking
- Plan visualization
- Evidence viewer
- Markdown preview
- Image preview
- Download buttons
- Previously generated blogs

---

# 🚀 Installation

```bash
git clone https://github.com/rahul-x-saini/AI_Blog_Writing_System.git

cd AI_Blog_Writing_System
```

Create virtual environment

```bash
python -m venv venv
```

Activate environment

Windows

```bash
venv\Scripts\activate
```

Linux/Mac

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file.

```
OPENAI_API_KEY=your_key

GOOGLE_API_KEY=your_key

TAVILY_API_KEY=your_key
```

---

# ▶️ Run

```bash
streamlit run frontend.py
```

---

# 📸 Example Output

The system generates:

- Structured technical blog
- Research-backed content
- Automatic diagrams
- Publication-ready Markdown
- Downloadable ZIP package containing Markdown and images

---

# 💡 Future Improvements

- Multi-language blog generation
- SEO optimization
- PDF export
- WordPress publishing
- Citation formatting
- Human feedback loop
- Multi-modal document research
- Agent memory
- Custom writing styles

---

# 📄 License

This project is intended for educational and research purposes.

---

# 👨‍💻 Author

**Rahul Saini**

GitHub: https://github.com/rahul-x-saini

LinkedIn: https://www.linkedin.com/in/rahul-saini-95b539359/
