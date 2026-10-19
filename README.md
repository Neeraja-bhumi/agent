# Placement Preparation Agent 🤖

An AI-powered placement preparation tool designed to help students prepare for job opportunities by generating personalized preparation plans based on their profile, target role, and target company.

The application combines a Large Language Model (LLM), web search, and PDF generation to provide students with structured placement preparation guidance through a simple user interface.

## ✨ Features

- **Personalized Preparation Plans:** Generate preparation guidance based on student details, target job role, and target company.
- **AI-Powered Assistance:** Uses the Llama 3 model through Ollama to generate relevant placement preparation content.
- **Company Research:** Integrates Tavily Search to retrieve relevant web information for company and interview preparation.
- **Resume Improvement Guidance:** Provides suggestions for improving a resume and aligning skills with the target role.
- **Skills Gap Analysis:** Helps identify skills that may need improvement for the selected role.
- **Interview Preparation:** Generates technical and HR interview preparation questions and guidance.
- **PDF Export:** Generates downloadable preparation plans using ReportLab.
- **User Interface:** Uses NiceGUI to provide an interactive interface for entering details and viewing results.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| LangChain | LLM integration and orchestration |
| Ollama | Running the Llama 3 language model locally |
| Llama 3 | AI-powered content generation |
| Tavily Search | Web search and company research |
| NiceGUI | Interactive web interface |
| ReportLab | PDF document generation |

## ⚙️ How It Works

1. The student enters their profile details and target job role or company.
2. The application uses LangChain to connect the workflow with the Llama 3 model running through Ollama.
3. Tavily Search retrieves relevant web information to support company and interview preparation.
4. The application generates a personalized placement preparation plan.
5. The student can view the results and download the generated plan as a PDF.

## 🚀 Getting Started

### Prerequisites

Install the following before running the application:

- Python
- Ollama
- A compatible Llama 3 model downloaded through Ollama
- A Tavily API key

### 1. Clone the Repository

```bash
git clone https://github.com/Neeraja-bhumi/agent.git
cd agent
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

Install the Python packages required by the application:

```bash
pip install langchain langchain-ollama langchain-community nicegui reportlab tavily-python
```

If your project has a `requirements.txt` file, prefer installing the pinned dependencies with:

```bash
pip install -r requirements.txt
```

### 4. Configure Ollama

Install Ollama from [ollama.com](https://ollama.com/) and download the model:

```bash
ollama pull llama3
```

Ensure Ollama is running before launching the application.

### 5. Configure Tavily

Create an API key through [Tavily](https://tavily.com/).

Set the API key in your local environment. For PowerShell:

```powershell
$env:TAVILY_API_KEY="your_tavily_api_key"
```

Replace the example value with your own key. Never commit API keys or other secrets to GitHub.

### 6. Run the Application

Run the Python file that contains your NiceGUI application:

```bash
python your_main_file.py
```

Replace `your_main_file.py` with the actual entry-point filename in your repository.

Open the local URL displayed in the terminal to use the application.

> **Note:** The exact entry-point filename, package versions, and configuration requirements should be verified against the current project files.

## 📂 Project Structure

```text
agent/
├── codetest.py
├── sample1.py
├── sample2.py
├── sample3.py
└── README.md
```

The Python files above are the files currently represented in the repository. Update this structure if you add or rename files.

## 🎯 Project Objective

The goal of this project is to make placement preparation more structured and accessible by combining AI-generated guidance, web-based company research, and downloadable preparation materials in one application.

## 🔮 Future Improvements

- Add user accounts and save preparation history.
- Support multiple job roles and companies.
- Improve the accuracy and relevance of generated interview questions.
- Add resume upload and automated resume feedback.
- Include progress tracking and topic-wise preparation recommendations.
- Add automated tests and clearer error handling.

## 👩‍💻 Author

**Neeraja Ameenapalli**

- GitHub: [Neeraja-bhumi](https://github.com/Neeraja-bhumi)
- LinkedIn: [Neeraja Ameenapalli](https://www.linkedin.com/in/neeraja-a-6387a1348/)

---

*Built as an AI-assisted project to explore LLM integration, web search, and automated document generation for student placement preparation.*
