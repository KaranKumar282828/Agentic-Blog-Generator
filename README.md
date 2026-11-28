# ✍️ Agentic Blog Generator

An AI-powered blog generation application built using **LangGraph, LangChain, FastAPI, and Groq LLMs**. It generates structured blog titles and detailed Markdown-formatted content from user-provided topics through a state-driven graph workflow.

The application separates blog generation into independent processing nodes, orchestrated sequentially using LangGraph, with Groq-powered LLM inference.

## 📌 Overview

Traditional LLM-based content generation often handles the entire task through a single prompt. This project explores a modular approach by breaking blog generation into two distinct stages:

1. **Title Creation:** Generates a creative, SEO-friendly title based on the input topic.
2. **Content Generation:** Uses the same topic to generate detailed Markdown-formatted blog content and combines it with the generated title.

The workflow is managed through LangGraph's `StateGraph`, with shared state maintained across the execution pipeline.

## ✨ Features

- **Topic-Based Blog Generation:** Generate blog posts from user-provided topics.
- **Sequential Graph Workflow:** Uses LangGraph to orchestrate title creation and content generation.
- **Modular LLM Processing:** Separates title generation and content generation into independent nodes.
- **State Management:** Maintains structured workflow data using a typed `BlogState`.
- **Structured Output:** Uses a Pydantic model to represent generated blog titles and content.
- **Groq LLM Integration:** Uses Groq-powered inference through LangChain's `ChatGroq` integration.
- **FastAPI Backend:** Exposes blog generation through a REST API.
- **LangSmith Integration:** Supports workflow observability and execution tracing through LangSmith configuration.

## 🏗️ System Architecture

The application follows a sequential, state-driven workflow using LangGraph.

### Workflow Diagram

```mermaid
flowchart TD
    A([User Request]) --> B[FastAPI Endpoint]
    B --> C[Extract Topic]
    C --> D[Initialize Groq LLM]
    D --> E[Build LangGraph Workflow]
    E --> F[Initialize BlogState]
    F --> G[Title Creation Node]
    G --> H[Content Generation Node]
    H --> I[Final Blog State]
    I --> J[API Response]
    J --> K([Generated Blog])
```

### LangGraph Workflow

The graph is constructed using LangGraph's `StateGraph` and consists of two processing nodes.

```mermaid
flowchart LR
    A([START]) --> B[title_creation]
    B --> C[content_generation]
    C --> D([END])
```

**1. Title Creation Node (`title_creation`)**

- Receives the input topic through the shared graph state.
- Constructs a prompt requesting a creative and SEO-friendly blog title.
- Invokes the configured Groq LLM.
- Stores the generated title inside the blog state.

**2. Content Generation Node (`content_generation`)**

- Receives the original topic and previously generated title.
- Constructs a prompt requesting detailed Markdown-formatted blog content.
- Invokes the Groq LLM to generate the article.
- Updates the blog state with both the title and generated content.

**State Flow**

The workflow maintains the following information:

| State Field | Description |
|---|---|
| `topic` | User-provided blog topic |
| `blog` | Structured blog containing title and content |
| `current_language` | Language-related state field defined in the schema |

The two graph nodes execute sequentially, with the output of title creation available to the content generation node.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Language | Python |
| LLM Framework | LangChain |
| Workflow Orchestration | LangGraph |
| LLM Provider | Groq |
| LLM Integration | ChatGroq |
| Backend | FastAPI |
| ASGI Server | Uvicorn |
| Data Modeling | Pydantic |
| Environment Configuration | python-dotenv |
| Observability | LangSmith |

## 📂 Project Structure

```text
Agentic-Blog-Generator/
│
├── src/
│   ├── graphs/
│   │   └── graph_builder.py
│   │
│   ├── nodes/
│   │   └── blog_node.py
│   │
│   ├── states/
│   │   └── blogstate.py
│   │
│   └── llms/
│       └── groqllm.py
│
├── app.py
├── requirements.txt
├── pyproject.toml
├── uv.lock
├── .python-version
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

- Python 3.13 or later (as specified in `pyproject.toml`).
- A Groq API key.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/KaranKumar282828/Agentic-Blog-Generator.git

cd Agentic-Blog-Generator
```

### 2. Create a Virtual Environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
GROQ_API_KEY=your_groq_api_key
```

Keep your API keys private. Never commit your `.env` file to GitHub.

### 5. Start the Application

```bash
uvicorn app:app --reload
```

The application will be available at:

```text
http://127.0.0.1:8000
```

FastAPI interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

## 🔌 API Documentation

### Generate Blog

**Endpoint:** `POST /blogs`

Accepts a topic and invokes the LangGraph workflow to generate a blog title and its content.

**Request Body**

```json
{
  "topic": "Understanding Agentic AI and LangGraph"
}
```

**Response Structure**

```json
{
  "data": {
    "blog": {
      "title": "Generated Blog Title",
      "content": "Generated Markdown Blog Content"
    }
  }
}
```

The title and content are dynamically generated by the configured LLM. The values above illustrate the response structure.

### Testing with cURL

```bash
curl -X POST "http://127.0.0.1:8000/blogs" \
-H "Content-Type: application/json" \
-d '{"topic": "Understanding Agentic AI"}'
```

You can also test the endpoint using FastAPI Swagger UI or Postman.

## 📊 Workflow Observability

The project includes LangSmith configuration in the FastAPI application for inspecting LLM workflow execution.

LangSmith can help inspect:

- Individual LLM execution runs.
- Prompt and response details.
- Execution flow across graph nodes.
- Latency and token usage where available.
- Errors during workflow execution.

### LangSmith Execution Screenshots

*Screenshots from actual project executions will be added here.*

<!-- Add screenshots inside the assets/ directory and uncomment the sections below.

![LangSmith Workflow Trace](assets/langsmith-workflow.png)

![Title Creation Trace](assets/langsmith-title-node.png)

![Content Generation Trace](assets/langsmith-content-node.png)

![Generated Blog Output](assets/generated-blog.png)

-->

## 🧠 Key Engineering Concepts

This project explores several important concepts in modern AI application development:

**1. Graph-Based Workflow Orchestration**

Using LangGraph to represent LLM tasks as connected processing nodes rather than implementing the complete workflow inside a single function.

**2. Modular LLM Architecture**

Separating title generation and content generation makes individual stages easier to understand, maintain, and extend.

**3. Shared State Management**

Using a typed state schema to pass information between graph nodes and maintain generated blog data throughout execution.

**4. Backend Integration**

Connecting an LLM-powered workflow to a FastAPI endpoint to make the generation pipeline accessible through HTTP requests.

**5. LLM Observability**

Using LangSmith integration to inspect and understand LLM execution behavior.

## 🔮 Future Improvements

- Add multilingual blog generation through language-specific workflow routing.
- Support video transcript-based blog generation.
- Introduce conditional graph edges for more dynamic workflows.
- Add structured output validation and error handling.
- Implement streaming responses for improved user experience.
- Add persistent storage for previously generated blogs.
- Introduce a frontend for interactive blog creation and preview.

## 👨‍💻 Author

**Karan Kumar**

B.Tech, Electronics and Communication Engineering  
Indian Institute of Information Technology, Kalyani

- GitHub: [KaranKumar282828](https://github.com/KaranKumar282828)
- LinkedIn: [Karan Kumar](https://linkedin.com/in/karankumar75055)

---

If you find this project interesting, feel free to explore the repository and share your feedback!
