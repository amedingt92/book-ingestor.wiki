# 📚 Edington Book Ingestor

An elite, modular Python platform to **automate the deep ingestion and analysis of classic books** (e.g., from Project Gutenberg) for educational, moral, and literary insight. Designed for long-term intellectual growth and family education.

---

## 📖 Overview

**Edington Book Ingestor** ingests `.txt` books and performs multi-layered analysis, including:

- Chapter breakdown and metadata extraction
- AI-powered summaries and moral takeaways
- Sentiment and theme tracking
- Character involvement and network analysis
- Quote extraction by theme or virtue
- Report generation (Markdown, HTML, JSON)

---

## 🎯 Goals & Success Criteria

- ✅ Automated book ingestion with minimal user input
- ✅ NLP-based analysis of structure, characters, and themes
- ✅ AI-generated chapter and full-book summaries
- ✅ Quotes extracted and tagged by theme/moral lesson
- ✅ Custom Markdown/HTML report generation
- ✅ Optional dashboard, Anki export, and GPT chatbot

---

## 🧱 Architecture Summary

| Layer         | Tooling / Approach                     |
|---------------|----------------------------------------|
| Input         | `.txt` files in `/books/`              |
| Processing    | Modular Python pipeline (spaCy, GPT)   |
| Output        | `.json`, `.md`, `.html`, optional `.pdf` |
| Interface     | CLI (initial), extensible to web       |
| Config        | `.env` + `config.yaml`                 |
| Testing       | `pytest`                              |

---

## 🧩 Epics & Features

### 📘 Epic 1: Book Ingestion
- Clean raw text from Gutenberg
- Extract metadata (title, author, word count)
- Chapter segmentation

### 🧠 Epic 2: NLP Core
- Tokenization, POS tagging
- Readability metrics
- Named Entity Recognition

### ✍️ Epic 3: Summarization
- Chapter summaries (GPT/local)
- Full-book insights
- Key quote and takeaway extraction

### 💡 Epic 4: Thematic & Character Analysis
- Topic modeling
- Sentiment/emotion tracking
- Character involvement + interaction graphs

### 📊 Epic 5: Output & Visualization
- Generate word clouds, sentiment charts
- Output Markdown, HTML, and JSON
- Optional PDF export

### ⚙️ Epic 6: Optimization & Automation
- Caching and parallelization
- Batch GPT calls and prompt versioning
- CLI interface with flexible flags

### 🧪 Epic 7: Testing & Validation
- Unit and integration tests
- Sample books and reproducibility checks

---

## 📁 Folder Structure

```
book-ingestor/
├── books/
├── outputs/
│   └── moby_dick/
│       ├── summary.md
│       ├── report.json
│       └── visualizations/
├── src/
│   ├── ingest.py
│   ├── structure.py
│   ├── summary.py
│   ├── themes.py
│   ├── sentiment.py
│   ├── characters.py
│   ├── report_builder.py
│   └── cli.py
├── config/
│   └── settings.yaml
├── templates/
├── tests/
├── README.md
└── requirements.txt
```

---

## 🧪 Testing

- All modules tested with `pytest`
- Sample `.txt` files in `/tests/resources/`
- Reproducibility validated with caching

---

## 🚀 Stretch Goals

- Streamlit dashboard
- GPT-powered Q&A chatbot per book
- Anki flashcard export
- Character journaling
- Personalized “Teacher” AI for reading guidance

---

## 🔧 GitHub Project Setup

- GitHub Projects kanban board: Backlog → In Progress → Testing → Done
- Labels: `epic:*`, `type:feature`, `priority:high`, `ai-powered`, etc.
- Milestones by Epic or Phase
- Issue Templates: User Story format

---

## 🛠️ Getting Started

```bash
git clone https://github.com/your-username/book-ingestor.git
cd book-ingestor
pip install -r requirements.txt
python src/cli.py --book books/moby_dick.txt --output html,json
```

---

## 🤝 Contributing

Pull requests welcome for improvements, additional analysis modules, or dashboard UX upgrades.

---

## ⚖️ License

MIT License