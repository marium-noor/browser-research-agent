# AI Browser Agent (Built with n8n)

This project is an **AI-powered browser automation agent** that can search and interact with web pages on its own.  
It takes a natural language input (like a chat message), then plans and executes browser actions step-by-step using Airtop tools.

---

## 🧠 How It Works

1. **Input**  
   The user sends a message through chat (e.g., “find new phones under $300”).

2. **Reasoning**  
   The **Google Gemini Chat model** processes the request and decides what steps to take.

3. **Actions via Tools**

   - **Create Browser** → Starts a browsing session
   - **Load URL** → Opens the website
   - **Typing Tool** → Types in the search box
   - **Clicking Tool** → Interacts with elements
   - **Query Tool** → Extracts data or summaries
   - **Terminate Session** → Closes the browser session safely

4. **Memory**  
   A short-term memory node keeps track of context during the workflow.

---

## ⚙️ Stack Used

- **n8n** (workflow orchestration)
- **Airtop API** (browser control)
- **Google Gemini Chat Model** (AI reasoning)
- **LangChain Nodes** (for memory, tools, and agent logic)

---

## 🚀 Setup

1. Import the JSON file into your n8n instance.
2. Add your own **Airtop API** and **Gemini API** credentials.
3. Activate the workflow and open the chat.
4. Type your request and watch the agent browse for you.

---
