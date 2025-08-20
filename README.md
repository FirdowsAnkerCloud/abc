# Unosecur Security Layer for MCP

This project provides a **security layer** for AI agents using the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/).  
It introduces a **Unosecur Gateway** that acts as a centralized security checkpoint between MCP Clients (e.g., Cursor IDE) and MCP Servers (tools).

---

## ✨ Features
- **JWT Authentication** – Agents authenticate via `/token` before accessing tools.  
- **RBAC Enforcement** – Each client only has access to the tools assigned in their scopes.  
- **Central Tool Registry** – Tools are dynamically registered via `mcp_servers.json`.  
- **Audit Logging** – Every request is logged in structured JSON (`gateway.log`).  
- **Cursor IDE Integration** – All Cursor AI Chat requests flow securely through the Gateway.  

---

## 🏗 Architecture
```
Cursor IDE (MCP Client)
        ↓
Unosecur MCP Wrapper (wrapper.py)
        ↓
Unosecur Gateway (gateway.py)
        ↓
Backend MCP Servers (from mcp_servers.json)
```

---

## 📂 Project Structure
```
unosecur-mcp/
│
├── gateway/                  # 🚀 Core product
│   ├── gateway.py            # Unosecur Gateway (JWT, RBAC, Audit Logs, Routing)
│   ├── mcp_servers.json      # Registry of available tools and their URLs
│   ├── requirements.txt      # Dependencies
│   └── README.md             # You are here
│
├── mcp_clients/              # 👩‍💻 Example MCP clients
│   └── cursor/
│       ├── wrapper.py        # MCP wrapper that forwards Cursor requests through the Gateway
│       ├── .cursor/mcp.json  # Config for Cursor IDE
│       └── call_mcp_tool.py  # Example test script
│
└── tools/                    # 🔧 Mock backend MCP servers (for demo)
    ├── codereview_server.py
    ├── docker_server.py
    └── slack_server.py
```

---

## ⚙️ Setup Instructions

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd unosecur-mcp/gateway
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Start the Gateway
```bash
python gateway.py
```
Runs the **Unosecur Gateway** at `http://127.0.0.1:8000`.

### 4. Start the Wrapper (Cursor integration)
```bash
cd ../mcp_clients/cursor
python wrapper.py
```

### 5. Test with Example Client
```bash
python call_mcp_tool.py
```
You should see a JWT issued, request forwarded, RBAC decision applied, and tool response returned.

---

## 🔌 Cursor IDE Integration
To use inside Cursor IDE, add `.cursor/mcp.json` inside your `cursor/` folder:

```json
{
  "mcpServers": {
    "unosecur-wrapper": {
      "command": "python",
      "args": ["wrapper.py"]
    }
  }
}
```

### Developer Flow in Cursor
1. Developer writes code in Cursor.  
2. They open AI Chat and type something like:
   ```
   Review this code:

   def greet():
       print("Hello World")
   ```
3. Cursor sends the request to **wrapper.py**.  
4. Wrapper forwards it to the **Gateway**.  
5. Gateway authenticates, applies RBAC, logs the request, and routes to the correct backend MCP tool.  
6. The result flows back into Cursor Chat.  

---

## 📝 Logging & Auditing
Logs are written to `gateway.log` in structured JSON format.  
Each entry includes:
- Client ID  
- Tool used  
- Access decision (allowed/denied)  
- Timestamp  
- Request hash & trace ID  

---

## 🔒 Security Roadmap
- Add admin dashboard for policy management  
- Integrate with enterprise SSO / OAuth providers  
- Extend Tool & Provider Registry to a centralized database  

---

## 📌 Proof of Concept Demo
- Wrapped `CodeReviewTool`, `DockerTool`, and `SlackTool` via the Gateway.  
- Verified JWT authentication & RBAC (allowed/denied).  
- Logs provide full audit trail for compliance.  
