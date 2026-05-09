# Agentic AI Project

An AI-powered autonomous coding agent built using LangChain, LangGraph, and Groq that can:
- plan projects,
- architect implementation steps,
- generate code,
- read/write files,
- and iteratively build applications from a single prompt.

Repository:
https://github.com/laksh1411/Agentic-Ai-Project

---

# Features

- AI Planner Agent
- Architect Agent for structured implementation planning
- Tool-using Coding Agent
- Recursive multi-step execution using LangGraph
- File system tools:
  - Read files
  - Write files
  - List files
  - Get current directory
- Structured outputs using Pydantic models
- Dynamic user prompts from terminal
- Modular agent architecture
- Groq LLM integration
- Debugging support with LangChain verbose mode

---

# Tech Stack

- Python
- LangChain
- LangGraph
- Groq API
- Pydantic
- dotenv

---

# Project Structure

```bash
Agentic-Ai-Project/
│
├── agent/
│   ├── graph.py
│   ├── prompts.py
│   ├── states.py
│   ├── tools.py
│
├── .env
├── .gitignore
├── requirements.txt
├── README.md
```

---

# Installation

## 1. Clone the repository

```bash
git clone https://github.com/laksh1411/Agentic-Ai-Project.git
cd Agentic-Ai-Project
```

---

## 2. Create virtual environment

### Windows

```bash
python -m venv .venv
```

Activate:

```bash
.venv\Scripts\activate
```

### Linux / Mac

```bash
python3 -m venv .venv
source .venv/bin/activate
```

---

## 3. Install dependencies

```bash
pip install langchain langgraph langchain-groq python-dotenv
```

---

# Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from:
https://console.groq.com/

---

# Running the Project

Run:

```bash
python agent/graph.py
```

You will see:

```text
Enter your project prompt:
```

Example:

```text
Create a modern coffee shop website
```

---

# Example Workflow

The agent performs:

1. Planner Agent
   - Converts user input into a structured project plan

2. Architect Agent
   - Breaks the project into implementation steps

3. Coder Agent
   - Reads/writes files
   - Generates code
   - Iteratively completes tasks

4. LangGraph Execution
   - Loops until all implementation steps are completed

---

# Example Models

Recommended Groq models:

```python
llm = ChatGroq(
    model="llama3-70b-8192",
    temperature=0
)
```

Other supported models:
- `llama3-8b-8192`
- `qwen/qwen3-32b`

---

# Current Capabilities

- HTML/CSS/JS project generation
- Multi-file code generation
- Recursive agent workflows
- Structured JSON outputs
- Autonomous file handling

---

# Known Issues

- Free Groq tier may hit:
  - rate limits (`429 Too Many Requests`)
  - structured output parsing failures on very large prompts

Recommended fixes:
- use smaller prompts
- reduce recursion limit
- use `temperature=0`
- prefer `llama3-70b-8192`

---

# Future Improvements

- Memory support
- Multi-agent collaboration
- Web browsing tools
- Code execution sandbox
- GitHub integration
- Streamlit/React frontend
- Vector database memory
- OpenRouter support

---

# Example Prompt

```text
Build a colourful modern todo app in html css and js
```

---

# Git Ignore

Recommended `.gitignore`:

```gitignore
.env
.env.*
.venv/
__pycache__/
*.pyc
.idea/
.vscode/
```

---

# Author

Laksh Saluja

GitHub:
https://github.com/laksh1411

---

# License

MIT License
