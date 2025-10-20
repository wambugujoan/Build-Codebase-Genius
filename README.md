 🧠 Build Codebase Genius
An Agentic AI-Powered Code Documentation System

Build Codebase Genius is an AI-powered multi-agent system that automatically generates clear, professional documentation for any software repository.
It’s inspired by the byLLM Task Manager project by Jaseci Labs and demonstrates how agentic systems can analyze, interpret, and document complex codebases intelligently.

🚀 Features

🤖 AI-Driven Documentation: Uses LLMs (like Gemini or OpenAI models) to describe code structure, functions, and dependencies.

🧩 Multi-Agent Architecture: Each agent handles a specific task — code parsing, summarization, and formatting.

🧱 Jac-Based Backend: Built using Jaseci’s Jac language for agent orchestration.

💬 Interactive Frontend: Streamlit interface for chatting with the documentation generator.

🔐 Environment-Based Config: Supports .env configuration for LLM API keys.

⚙️ Setup Guide
1️⃣ Clone the Repository
git clone https://github.com/wambugujoan/Build-Codebase-Genius.git

cd Build-Codebase-Genius

2️⃣ Create a Virtual Environment
python -m venv venv
venv\Scripts\activate  # On Windows
# or
source venv/bin/activate  # On macOS/Linux

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Set Up Environment Variables

Create a .env file in the project root with your Gemini or OpenAI API key:

GEMINI_API_KEY=your_gemini_key_here
# or if using OpenAI
OPENAI_API_KEY=your_openai_key_here

5️⃣ Run the Backend (Jac Server)
cd BE/v1
jac serve main.jac


The backend runs at:
🌐 http://localhost:8000

6️⃣ Run the Frontend (Streamlit)
cd ../../FE
streamlit run app.py


Open your browser to interact with the AI documentation system.

🧩 Tech Stack
Component	Technology
Backend	Jaseci / Jac
Frontend	Streamlit
Language Models	Gemini / OpenAI
Environment	Python 3.10+
💡 Example Use Case

Upload a Python, Dart, or JavaScript project, and Codebase Genius will:

Parse the files.

Identify functions, classes, and dependencies.

Generate clear explanations and structured documentation.

📁 Project Structure
Build-Codebase-Genius/
│
├── BE/                  # Backend (Jac)
│   ├── v1/              # Version 1 - Recommended
│   └── v2/              # Version 2 - Alternate build
│
├── FE/                  # Frontend (Streamlit app)
│
├── venv/                # Virtual environment
│
├── .env                 # API keys
├── requirements.txt
└── README.md

🧠 Future Improvements

Add automated API documentation generation

Integrate with GitHub Actions for continuous updates

Enable multi-language support (Python, Dart, Kotlin)

👩‍💻 Author

Joan Wambugu
📍 Nairobi, Kenya
💼 ICT & Software Development Enthusiast
🔗 GitHub Profile
