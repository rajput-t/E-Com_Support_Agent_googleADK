# E-Com Support Agent

### An AI Assistant for Product and Order Inquiries

---

## Problem Statement

In e-commerce, customers expect **instant, accurate answers** to their questions — from product availability and delivery timelines to return policies. Traditional chatbots often fail to meet these expectations. They rely on **predefined scripts**, cannot handle unstructured queries, and lack contextual memory.

For example, when a user asks, *“Is the Dell XPS 15 in stock?”* or *“What’s the status of order ORD123?”*, rule-based bots often fail to retrieve accurate, real-time data. This leads to frustration, long wait times, and lost trust.

Meanwhile, generic large language model (LLM) chatbots, though conversational, tend to **hallucinate** — making up data or giving inconsistent factual responses.

This highlights a core challenge:

> How can we build a conversational system that combines **LLM intelligence** with **factual accuracy and structured action**?

That’s where **agents** come in.

---

## Why Agents?

Agents are intelligent systems that **think, act, and remember**. Unlike simple chatbots, agents can decide what to do next, execute functions, and integrate with tools or APIs.

Using **Google’s Agent Development Kit (ADK)**, the E-Com Support Agent leverages the power of Gemini models with structured logic, enabling it to:

* **Understand intent** using an LLM
* **Invoke custom tools** (functions) for real-time tasks
* **Keep conversation context** within a session
* **Return accurate, dynamic responses** instead of static templates

Agents provide the flexibility to scale across multiple workflows — making them perfect for domains like e-commerce, where queries involve structured information, reasoning, and integration with other systems (inventory, shipping, returns).

---

## What I Created

### Overview

The **E-Com Support Agent** is a conversational AI assistant that handles product questions, order inquiries, and return policies for an online electronics retailer.

It uses **Gemini 2.5 Flash Lite** (for speed and cost-efficiency) and the **Google ADK framework** to integrate multiple tools, session context, and logging into one system. Products, orders, and policies are **mock data** held in `agent.py`, so the demo runs without a store backend.

### Architecture

```
+------------------------------------------------------+
|                  E-Com Support Agent                 |
|------------------------------------------------------|
| Model: Gemini 2.5 Flash Lite                         |
| Tools:                                                |
|   • get_product_info()                                |
|   • get_order_status()                                |
|   • get_return_policy()                               |
|   • load_memory()                                     |
|------------------------------------------------------|
| Memory: InMemoryMemoryService                         |
| Session: InMemorySessionService                       |
| Observability: LoggingPlugin                          |
+------------------------------------------------------+
```

### Key Tools

* **get_product_info(product_name):** Looks up price, stock, and specs in a three-product mock catalogue.
* **get_order_status(order_id):** Simulates order tracking for three mock orders.
* **get_return_policy(country):** Provides localized return information.
* **load_memory():** ADK's memory search tool. It is wired in, but nothing saves past sessions to memory yet, so it does not recall anything across sessions.

When a customer asks a question, the agent uses Gemini to understand intent, selects the right tool, executes it, and formulates a natural reply.

---

## Demo

**Example Conversation:**

```
User > Hi, what’s your return policy for India?
Agent > For India: You can return most items within 10 days of delivery. Pickup is arranged for eligible locations.

User > Tell me about the MacBook Pro 14.
Agent > The MacBook Pro 14 costs $1,999 and has an M3 Pro chip, 18GB RAM, and 512GB SSD. It’s in stock (22 units).

User > What’s the status of my order ORD123?
Agent > Your order ORD123 has been shipped with DHL and will arrive in 3–5 business days.
```

Each response involves structured reasoning — not static replies. The agent invokes tools for product or order data and combines that with conversational output.

---

## The Build

### 1. **Setup and Running It**

ADK loads an agent as a Python package, so clone the repo into a folder named `ecom_support_agent` and run it from the parent folder:

```bash
git clone https://github.com/rajput-t/E-Com_Support_Agent_googleADK ecom_support_agent
pip install -r ecom_support_agent/requirements.txt
# set GOOGLE_API_KEY in your environment first
python -m ecom_support_agent.run_local
```

### 2. **Agent Definition**

Built a Python agent using ADK’s `LlmAgent` class, defining tools and system instructions.

```python
root_agent = LlmAgent(
    model="gemini-2.5-flash-lite",
    instruction="You are a helpful support assistant.",
    tools=[get_product_info, get_order_status, get_return_policy]
)
```

### 3. **Memory and Session Management**

`InMemorySessionService` keeps the conversation context while the program runs. `InMemoryMemoryService` is attached for long-term recall, but sessions are not saved to it yet.

### 4. **Observability**

Integrated ADK’s `LoggingPlugin` to trace every function call and model interaction, allowing debugging and performance monitoring.

### 5. **Testing and Evaluation**

`integration.evalset.json` holds **2 evaluation cases**: one product question and one order-status question. `test_config.json` sets the pass thresholds:

| Metric | Threshold to pass |
| --- | --- |
| Tool trajectory (right tool, right arguments) | 1.0 |
| Response match against the reference answer | 0.8 |

Run it from the parent folder with a `GOOGLE_API_KEY` set:

```bash
pip install "google-adk[eval]"
adk eval ecom_support_agent ecom_support_agent/integration.evalset.json --config_file_path ecom_support_agent/test_config.json
```

This is a small smoke test, not a benchmark. It does not cover return policies, unknown products or orders, or multi-turn conversations, and no scored run is saved in the repo.

---

## Technologies Used

* **Google ADK (Agent Development Kit)** – Agent creation framework
* **Gemini 2.5 Flash Lite** – Low-latency, cost-efficient LLM
* **Python** – Tool implementation and orchestration
* **ADK Evaluation Suite** – Agent testing framework
* **ADK LoggingPlugin** – Logs of model and tool calls

---

## Architecture Flow

```
User Query  →  LLM (Gemini 2.5)  →  Tool Selection  
            →  Tool Execution (Python)  
            →  Final Response Generation  
```

Example:
“Is the Dell XPS 15 in stock?” → Gemini interprets → `get_product_info("Dell XPS 15")` → returns structured data → human-readable answer.

---

## If I Had More Time

If expanded, the next steps would include:

1. **API Integration:** Connect tools to live systems like Shopify or FedEx APIs for real-time data.
2. **Persistent Memory:** Save sessions to memory, for example with Vertex AI Memory Bank, to remember user preferences (currency, language).
3. **Wider Evaluation:** Add cases for return policies, unknown items, and multi-turn conversations.
4. **Deployment:** Package the agent for Vertex AI Agent Engine.
5. **Multi-Agent System:** Add specialized sub-agents (e.g., Shipping Agent, Payment Agent) using the A2A protocol.
6. **Web Interface:** Build a chat UI using Streamlit or Flask for interactive demos.
7. **Advanced Observability:** Add tracing dashboards via Vertex Monitoring to track user engagement and latency.

---

## Conclusion

The **E-Com Support Agent** is a small, working example of **tool-calling agents** using Google's ADK and Gemini: the model decides which tool to call, the tools return structured data, and the answer is built from that data instead of the model's guess. Connecting the tools to real systems and widening the evaluation are the main steps between this demo and production use.

## License

MIT, see [LICENSE](LICENSE).
