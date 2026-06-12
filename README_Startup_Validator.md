# 🚀 Startup Validator — AI Multi-Agent Startup Evaluation System

An AI-powered multi-agent pipeline built with **LangGraph** and **Google Gemini** that evaluates a startup idea from four expert perspectives — business, market, risk, and financial — and delivers a scored final recommendation.

---

## 📋 Overview

This notebook implements a sequential 5-agent LangGraph workflow. Each agent specializes in a different dimension of startup evaluation, building on previous analyses to produce a comprehensive **Startup Score** and actionable verdict.

---

## 🏗️ Architecture

The pipeline consists of **5 specialized AI agents**:

```
business_analyst → market_research → risk_agent → financial_agent → final_recommendation
```

| Agent | Role |
|---|---|
| **Business Analyst** | Evaluates business model, target customers, value proposition, and revenue streams |
| **Market Research** | Assesses market demand, competitors, trends, and growth potential |
| **Risk Agent** | Identifies business, market, tech, competition, and legal risks |
| **Financial Analyst** | Estimates revenue potential, costs, break-even, and investment attractiveness |
| **Final Recommendation** | Synthesizes all analyses into a scored verdict and action plan |

---

## 📦 Requirements

```bash
pip install -U langchain
pip install -U langchain-google-genai
pip install langgraph
```

---

## 🔑 Setup (Google Colab)

Go to **Secrets** and add:

| Secret Name | Value |
|---|---|
| `GEMINI_API_KEY` | Your Google Gemini API key |

---

## 🚀 Usage

Run all cells. When prompted:

```
Enter your startup idea:
> [Describe your startup idea in detail]
```

The pipeline will run all 5 agents sequentially and print the **Final Startup Evaluation Report**.

---

## 📄 Output

The final report includes:

- 🏆 **Startup Score** (0–100)
- 💡 Key Opportunities
- ⚠️ Major Risks
- 🏁 **Final Verdict** — one of:
  - ✅ Strongly Recommend
  - 👍 Recommend
  - 🔧 Needs Improvement
  - ❌ Not Recommended
- 📋 Action Plan

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| [LangGraph](https://github.com/langchain-ai/langgraph) | Multi-agent state machine orchestration |
| [LangChain](https://github.com/langchain-ai/langchain) | LLM abstraction layer |
| [Google Gemini 2.5 Flash](https://ai.google.dev/) | Underlying language model for all agents |
| Google Colab | Runtime environment |

---

## 🔄 State Design

The `StartupState` TypedDict carries all intermediate outputs through the graph:

```python
class StartupState(TypedDict):
    messages: list
    startup_idea: str
    business_analysis: str
    market_research: str
    risk_analysis: str
    financial_analysis: str
    final_recommendation: str
```

Each agent reads relevant prior outputs and writes its result back to state, giving the final agent full context from all four experts.

---

## 📌 Notes

- Each subsequent agent receives the outputs of earlier agents as context, ensuring the final recommendation is grounded in all prior analysis.
- The pipeline runs fully sequentially — there is no parallelism or branching in the current implementation.
- For deeper analysis, you can extend the prompts in each node or add more specialized agents (e.g., a Legal Compliance Agent or a Technical Feasibility Agent).
