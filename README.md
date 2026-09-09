# 💰 ExpenseTracker MCP Server

An **MCP (Model Context Protocol) based expense management server** built with **FastMCP, Python, and SQLite**.

The server exposes expense-management capabilities as MCP tools, allowing AI assistants and agentic applications such as **LangGraph** to interact with financial data through natural-language requests.

---

## ✨ Features

* 🔌 **Model Context Protocol (MCP)** integration
* 🤖 Designed for integration with **AI agents and LLMs**
* ➕ Add and store expenses
* 📋 Retrieve expenses within a date range
* 📊 Summarize expenses by category
* 🔎 Filter expense summaries by category
* 💾 Persistent SQLite database
* ⚡ Asynchronous database operations using `aiosqlite`
* 📚 MCP resource for available expense categories
* 🌐 HTTP-based MCP server
* 🛡️ Graceful database and file error handling
* 📦 Automatic database initialization

---

# 🏗️ Architecture

```text
                         ┌─────────────────────┐
                         │     User / LLM      │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   LangGraph Agent   │
                         │   / AI Assistant    │
                         └──────────┬──────────┘
                                    │
                                    │ MCP
                                    ▼
                    ┌─────────────────────────────┐
                    │     ExpenseTracker MCP      │
                    │          Server             │
                    │                             │
                    │  ┌───────────────────────┐  │
                    │  │ add_expense           │  │
                    │  │ list_expenses         │  │
                    │  │ summarize             │  │
                    │  │ categories resource   │  │
                    │  └───────────────────────┘  │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                         ┌─────────────────────┐
                         │   SQLite Database   │
                         │     expenses.db     │
                         └─────────────────────┘
```

---

# 🛠️ Tech Stack

| Technology    | Purpose                         |
| ------------- | ------------------------------- |
| **Python**    | Backend development             |
| **FastMCP**   | MCP server implementation       |
| **MCP**       | AI-agent tool communication     |
| **SQLite**    | Expense data persistence        |
| **aiosqlite** | Asynchronous SQLite operations  |
| **JSON**      | Category resource configuration |
| **LangGraph** | AI-agent integration            |

---

# 📁 Project Structure

```text
ExpenseTracker/
│
├── main.py
├── categories.json
├── requirements.txt
├── expenses.db
└── README.md
```

### `main.py`

Contains the complete MCP server implementation, including:

* Database initialization
* Expense-management tools
* Category resource
* MCP server configuration
* HTTP transport

### `categories.json`

Optional configuration file containing supported expense categories.

If the file is unavailable, the server automatically falls back to a default category list.

---

# 🚀 Getting Started

## 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ExpenseTracker.git

cd ExpenseTracker
```

Replace `YOUR_USERNAME` with your GitHub username.

---

## 2. Create a Virtual Environment

### macOS / Linux

```bash
python3 -m venv .venv

source .venv/bin/activate
```

### Windows

```bash
python -m venv .venv

.venv\Scripts\activate
```

---

## 3. Install Dependencies

Create a `requirements.txt` file:

```text
fastmcp
aiosqlite
```

Then install the dependencies:

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the MCP Server

Start the server using:

```bash
python main.py
```

The server is configured to run using HTTP transport:

```python
mcp.run(
    transport="http",
    host="0.0.0.0",
    port=8000
)
```

The MCP server will listen on:

```text
http://localhost:8000
```

The exact MCP endpoint depends on the FastMCP version and server configuration.

---

# 🔧 Available MCP Tools

The server currently exposes three primary tools.

---

## 1. `add_expense`

Adds a new expense to the database.

### Parameters

| Parameter     | Type   | Required | Description          |
| ------------- | ------ | -------- | -------------------- |
| `date`        | string | ✅        | Expense date         |
| `amount`      | number | ✅        | Expense amount       |
| `category`    | string | ✅        | Expense category     |
| `subcategory` | string | ❌        | Optional subcategory |
| `note`        | string | ❌        | Optional note        |

### Example

```text
Add an expense of ₹500 for Food & Dining on 2026-09-01.
```

The AI agent can translate the natural-language request into an MCP tool call similar to:

```json
{
  "date": "2026-09-01",
  "amount": 500,
  "category": "Food & Dining"
}
```

---

# 📋 2. `list_expenses`

Retrieves expenses within an inclusive date range.

### Parameters

```text
start_date
end_date
```

### Example

```text
Show me all my expenses between September 1 and September 7.
```

The server executes a database query similar to:

```sql
SELECT id, date, amount, category, subcategory, note
FROM expenses
WHERE date BETWEEN ? AND ?
ORDER BY date DESC, id DESC;
```

---

# 📊 3. `summarize`

Generates a category-wise expense summary.

### Parameters

```text
start_date
end_date
category
```

The `category` parameter is optional.

### Example

```text
How much did I spend on Food & Dining this month?
```

or:

```text
Give me a summary of all my expenses this month.
```

The server aggregates expenses using:

```sql
SELECT category,
       SUM(amount) AS total_amount,
       COUNT(*) AS count
FROM expenses
WHERE date BETWEEN ? AND ?
GROUP BY category
ORDER BY total_amount DESC;
```

Example output:

```json
[
    {
        "category": "Food & Dining",
        "total_amount": 8500,
        "count": 18
    },
    {
        "category": "Transportation",
        "total_amount": 3200,
        "count": 12
    }
]
```

---

# 📚 MCP Resource

The server also exposes an MCP resource:

```text
expense:///categories
```

The resource provides the supported expense categories in JSON format.

Example:

```json
{
    "categories": [
        "Food & Dining",
        "Transportation",
        "Shopping",
        "Entertainment",
        "Bills & Utilities",
        "Healthcare",
        "Travel",
        "Education",
        "Business",
        "Other"
    ]
}
```

If `categories.json` is unavailable, the server automatically provides a default category list.

---

# 💾 Database

The application uses SQLite for persistent storage.

The database contains an `expenses` table:

```sql
CREATE TABLE expenses(
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date TEXT NOT NULL,
    amount REAL NOT NULL,
    category TEXT NOT NULL,
    subcategory TEXT DEFAULT '',
    note TEXT DEFAULT ''
);
```

### Database Schema

| Column        | Type    | Description               |
| ------------- | ------- | ------------------------- |
| `id`          | INTEGER | Unique expense identifier |
| `date`        | TEXT    | Expense date              |
| `amount`      | REAL    | Expense amount            |
| `category`    | TEXT    | Main expense category     |
| `subcategory` | TEXT    | Optional subcategory      |
| `note`        | TEXT    | Optional description      |

---

# ⚡ Asynchronous Database Operations

The MCP tools use `aiosqlite` to perform database operations asynchronously.

Example:

```python
async with aiosqlite.connect(DB_PATH) as c:
    cur = await c.execute(
        "INSERT INTO expenses(...) VALUES (...)",
        values
    )

    await c.commit()
```

This allows the MCP server to handle database operations without blocking the asynchronous execution flow.

---

# 🔌 Connecting to an AI Agent

The main purpose of this project is to make expense-management functionality available to an AI agent through MCP.

For example, a LangGraph application can connect to the server and retrieve its tools:

```python
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient({
    "expense": {
        "transport": "streamable_http",
        "url": "https://your-mcp-server.example/mcp",
    }
})

tools = await client.get_tools()
```

The tools can then be passed to an LLM:

```python
llm_with_tools = llm.bind_tools(tools)
```

This allows the AI assistant to determine when it needs to interact with the expense database.

---

# 🤖 Example AI Workflow

A user might ask:

```text
I spent ₹750 on dinner today.
```

The workflow becomes:

```text
User
  │
  ▼
LLM
  │
  │ Detects expense creation
  ▼
MCP Tool
  │
  │ add_expense(...)
  ▼
SQLite
  │
  │ Expense stored
  ▼
MCP Result
  │
  ▼
LLM
  │
  ▼
User
```

The user doesn't need to know SQL or the underlying database implementation.

---

# 🌐 HTTP Deployment

The server can be configured to listen on all interfaces:

```python
mcp.run(
    transport="http",
    host="0.0.0.0",
    port=8000
)
```

This makes it possible to deploy the MCP server remotely and connect to it from an AI application.

For production deployment, consider using:

* Docker
* Cloud Run
* Railway
* Render
* Fly.io
* AWS
* Azure
* Google Cloud

---

# 🧪 Example Use Cases

### Add an expense

```text
I spent ₹1200 on groceries today.
```

### List expenses

```text
Show me all my expenses from August 1 to August 31.
```

### Category summary

```text
How much did I spend on transportation this month?
```

### Complete summary

```text
Give me a breakdown of my spending for this month.
```

### AI-powered interaction

```text
I spent ₹500 on dinner yesterday and ₹200 on a cab today.
Add both expenses and tell me how much I've spent this week.
```

An AI agent can potentially perform multiple MCP tool calls to complete the request.

---

# 🔐 Security Considerations

For production use, additional security should be implemented.

Recommended improvements:

* 🔐 Add authentication to the MCP endpoint
* 🔑 Protect database access
* 👤 Separate data by user
* 🔒 Validate expense amounts and dates
* 🛡️ Restrict database operations
* 📋 Add audit logging
* 🚫 Never expose database credentials
* 🌐 Use HTTPS in production

The current project is intended primarily as a learning and portfolio implementation.

---

# 🗺️ Future Improvements

* [ ] Add user authentication
* [ ] Support multiple users
* [ ] Add expense deletion
* [ ] Add expense editing
* [ ] Add monthly budget tracking
* [ ] Add budget alerts
* [ ] Add recurring expenses
* [ ] Add CSV import/export
* [ ] Add financial analytics
* [ ] Add charts and reports
* [ ] Add authentication to MCP
* [ ] Add Docker support
* [ ] Add automated tests
* [ ] Add production deployment
* [ ] Add PostgreSQL support
* [ ] Add currency conversion
* [ ] Add AI-generated spending insights

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch:

```bash
git checkout -b feature/my-feature
```

3. Make your changes
4. Commit:

```bash
git commit -m "Add new expense feature"
```

5. Push:

```bash
git push origin feature/my-feature
```

6. Open a Pull Request

---

# 📄 License

This project is available under the **MIT License**.

---

# 👨‍💻 Author

**Shivam Tiwari**

Built as an exploration of **Model Context Protocol, AI agents, asynchronous Python, and database-backed tools**.

If you found the project useful, consider giving the repository a ⭐.
