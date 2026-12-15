# ✍️ Blog Writing Agent

An AI-powered, multi-agent blog generation system that transforms a simple topic into a structured, research-backed technical blog with automatically generated visuals.

Built using **LangGraph, Groq, Tavily Search, Gemini Image Generation, and Streamlit**, this application automates the entire blog-writing workflow — from topic analysis and research to content planning, parallel writing, and final Markdown generation.

---

## 🌟 Project Overview

Writing a detailed technical blog involves research, organizing ideas, writing individual sections, and creating relevant visuals.

The **Blog Writing Agent** simplifies this process using a multi-agent architecture. Instead of relying on a single LLM prompt, it uses specialized agents that collaborate through a LangGraph workflow.

Simply provide a topic and an as-of date. The system intelligently determines whether external research is required, generates a structured writing plan, delegates sections to parallel workers, and combines everything into a complete blog post.

![AI Blog Writing](https://img.shields.io/badge/AI-Blog%20Generation-orange?style=for-the-badge&logo=openai)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python)
![LangGraph](https://img.shields.io/badge/Workflow-LangGraph-green?style=for-the-badge)

---

## ✨ Key Features

- 🤖 **Multi-Agent Architecture:** Specialized agents collaborate to generate complete blog posts.
- 🧠 **Intelligent Routing:** Automatically classifies topics into `closed_book`, `hybrid`, or `open_book` research modes.
- 🔍 **Automated Web Research:** Uses Tavily Search API to gather relevant external information when required.
- 📋 **Structured Blog Planning:** Creates detailed outlines with section goals, bullet points, tags, and target word counts.
- ⚡ **Parallel Section Writing:** Generates individual blog sections concurrently using LangGraph's fan-out mechanism.
- 🖼️ **AI Image Generation:** Uses Google's Gemini image generation model to create relevant technical visuals and diagrams.
- 📝 **Markdown Generation:** Combines generated sections and images into a structured Markdown document.
- 📦 **Download Options:** Export blogs as Markdown files or ZIP bundles containing the blog and generated images.
- 📚 **Past Blogs:** Browse and reload previously generated blogs.
- 📊 **Live Workflow Tracking:** Monitor agent execution, research evidence, planning details, and workflow logs through the Streamlit interface.

---

## 🏗️ System Architecture

The application follows a graph-based multi-agent workflow orchestrated using LangGraph.

```mermaid
flowchart TD
    A([Start: Enter Blog Topic]) --> B[Router Agent]

    B --> C{Research Required?}

    C -->|Yes| D[Tavily Research]
    C -->|No| E[Orchestrator]

    D --> E

    E --> F[Generate Structured Blog Plan]

    F --> G[Parallel Worker Agents]

    G --> H[Reducer: Merge Sections]

    H --> I[Decide Image Requirements]

    I --> J[Gemini Image Generation]

    J --> K[Insert Images into Markdown]

    K --> L([Final Blog Output])
```

### 🔄 Workflow Components

**1. Router Agent 🧠**

Analyzes the given topic and determines the research requirements.

It supports three modes:

- `closed_book` – Generates content using the LLM's existing knowledge without external research.
- `hybrid` – Combines existing knowledge with recent external information.
- `open_book` – Focuses on recent information and time-sensitive topics.

**2. Research Agent 🔍**

When research is required, the system uses Tavily Search to collect relevant information.

The research results are filtered, structured, and organized into evidence items containing source URLs, titles, and publication dates where available.

**3. Orchestrator Agent 📋**

Creates a structured blog plan consisting of 5–9 sections.

Each section contains:
- Section title and objective.
- Key points to cover.
- Target word count.
- Relevant tags.
- Research, citation, and code requirements.

**4. Parallel Worker Agents ⚡**

Each worker independently generates one section of the blog using the structured plan.

LangGraph's `Send` API enables parallel execution, allowing multiple sections to be written concurrently.

**5. Reducer with Image Generation 🖼️**

The reducer combines the generated sections in their original order and prepares the final Markdown document.

It then:
- Determines where technical diagrams or visuals would improve understanding.
- Generates image specifications and prompts.
- Uses Gemini 2.5 Flash Image to generate visuals.
- Embeds the generated images into the Markdown document.

If image generation fails, the application preserves the blog content and provides an image-generation fallback block.

**6. Final Output 📝**

The completed blog is saved as a Markdown file with embedded image references, ready for preview and download.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangGraph | Multi-agent workflow orchestration |
| LangChain | LLM integration |
| Groq | LLM-powered planning and content generation |
| GPT-OSS-20B | Language model |
| Tavily Search | External web research |
| Google Gemini 2.5 Flash Image | AI image generation |
| Streamlit | Interactive frontend |
| Pydantic | Structured output validation |
| Pandas | Planning data presentation |
| Python-dotenv | Environment variable management |

---

## 📁 Project Structure

```text
Blog-Writing-Agent/
│
├── backend.py          # LangGraph multi-agent workflow
│
├── frontend.py         # Streamlit application interface
│
├── requirements.txt    # Python dependencies
│
├── .env                # API keys and environment variables
│
├── images/             # Generated images and diagrams
│
├── *.md                # Generated blog posts
│
└── README.md           # Project documentation
```

---

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/TharunKrishna1/Blog-Writing-Agent.git

cd Blog-Writing-Agent
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

Install all the required Python packages:

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables 🔑

Create a `.env` file in the project's root directory.

Add the following API keys:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
GOOGLE_API_KEY=your_google_api_key
```

**API Key Requirements:**

| API | Purpose | Requirement |
|---|---|---|
| Groq API | LLM-based blog generation | Required |
| Tavily API | External web research | Optional |
| Google API | Gemini image generation | Required for image generation |

Get your API keys:

- Groq: https://console.groq.com/keys
- Tavily: https://app.tavily.com/
- Google AI Studio: https://aistudio.google.com/apikey

**Note:** Without a Tavily API key, the application can still generate blogs using the LLM's existing knowledge. Without a Google API key, image generation will not work, but the blog content can still be generated.

Keep your `.env` file private and never commit API keys to GitHub.

### 5. Run the Application 🎯

Start the Streamlit application using:

```bash
streamlit run frontend.py
```

Once the application starts, open the local URL displayed in your terminal:

```text
http://localhost:8501
```

---

## 🎮 How to Use the Application

### Step 1: Enter a Topic

Open the application and navigate to the sidebar.

Enter the technical topic you want to write about in the **Topic** field.

For example:

```text
Understanding Retrieval-Augmented Generation (RAG)
```

Select the required as-of date.

### Step 2: Generate Your Blog 🚀

Click the **Generate Blog** button.

The system automatically starts the LangGraph workflow and executes the required agents.

### Step 3: Monitor the Workflow 📊

Explore the different tabs available in the interface:

| Tab | Functionality |
|---|---|
| 🧩 Plan | View the generated blog outline and section details |
| 🔎 Evidence | Explore research sources and supporting URLs |
| 📝 Markdown Preview | Read the complete generated blog |
| 🖼️ Images | View generated visuals and download images |
| 🧾 Logs | Monitor agent execution and workflow information |

### Step 4: Download Your Blog 📥

After generation, navigate to the Markdown Preview tab.

You can download:

- **Markdown File:** The complete blog post in `.md` format.
- **ZIP Bundle:** A package containing the Markdown file and generated images.

### Step 5: Access Previous Blogs 📚

Use the **Past Blogs** section in the sidebar to browse previously generated Markdown files.

Select a blog and click **Load selected blog** to view it again.

---

## 📤 Output

The application generates a structured technical blog containing:

- A descriptive blog title.
- Organized sections and subsections.
- Detailed explanations and relevant examples.
- Research-backed information and source links when applicable.
- AI-generated diagrams and visuals when required.
- Markdown formatting for easy reuse and publishing.

Generated Markdown files are saved in the project directory, while generated images are stored in the `images/` directory.

---

## 🔐 Environment & Security

- Store API keys in the local `.env` file.
- Never upload `.env` or expose API credentials in public repositories.
- Ensure the required API services have sufficient quota.
- Generated research-backed content should be reviewed and its sources verified before publication.

---

## 🎉 Start Writing with AI!

From a simple topic to a structured, research-backed technical blog — let AI agents handle the research, planning, writing, and visual generation.

**Explore the power of multi-agent AI workflows with LangGraph!** 🤖✍️
