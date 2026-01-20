# MuleSoft MCP (Model Context Protocol) – Employee Management POC

## 📌 Overview

This repository contains a **Proof of Concept (POC)** demonstrating the integration of **MuleSoft** with the **Model Context Protocol (MCP)** to enable **AI-driven tool invocation** using **Cursor** as the AI client.

Instead of building traditional REST APIs, this project exposes **Mule flows as callable MCP tools**, allowing an AI agent to **create and retrieve employee records conversationally**.

This POC showcases how MuleSoft can act as an **AI-ready backend**, where business logic is triggered directly by AI tool calls.

---

## 🎯 Objectives

- Understand MCP (Model Context Protocol) integration with MuleSoft
- Expose Mule flows as MCP Tools
- Accept structured parameters using JSON Schema
- Perform DataWeave transformations for request/response mapping
- Persist data using Mule Object Store
- Invoke Mule logic directly from Cursor (AI client)

---

## 🏗️ Architecture
🤖 Cursor (AI Client)
│
│ MCP Tool Call
▼
🧩 MuleSoft MCP Server (Streamable HTTP)
│
├── 🛠️ Tool Listener : create_employee
├── 🛠️ Tool Listener : get_all_employees
│
▼
🗄️ Object Store (In-memory Persistence)
│
▼
🔄 DataWeave Transformations

## ⚙️ Technology Stack

| Component | Purpose |
|------------|---------|
| MuleSoft Anypoint Studio | Integration development environment |
| Mule Runtime 4.x | Application runtime |
| MCP Module for MuleSoft | Exposes Mule flows as MCP tools |
| DataWeave 2.0 | Request & response transformations |
| Object Store Connector | In-memory data persistence |
| JSON Schema Draft-07 | Input parameter validation |
| Cursor | AI client invoking MCP tools |

---

## 🔧 Tools Implemented

### 1️⃣ create_employee

Creates a new employee record and stores it in Mule Object Store.

**Required Parameters**
- name (String)
- contact (String)
- designation (String)
- age (Number)

**Optional Parameters**
- address (String)
- salary (Number)
- department (String)

**JSON Schema Validation**

Ensures required fields are present before processing.

**Data Stored Structure Example**

```json
{
  "name": "RAMESH",
  "contact": "9998887777",
  "designation": "Developer",
  "age": 26,
  "address": "Jaipur",
  "salary": 45000,
  "department": "IT",
  "employeeId": 1767856444,
  "status": "CREATED",
  "createdAt": "2026-01-08T12:44:04.634+05:30"
}
```
2️⃣ get_all_employees

Retrieves all employee records stored in Object Store.

Returns a JSON array of employee objects.

🧪 Sample Cursor Commands
```
▶️ Create Employee
Use the MCP tool create_employee with:
name RAMESH,
contact 9998887777,
designation Developer,
age 26,
address Jaipur,
salary 45000,
department IT
```


---


```
## PROJECT STRUCTURE :- 
mcp-project
│
├── src/main/mule/
│   ├── mcp-flows.xml        # MCP Server, Tool Listeners, Object Store logic
│
├── src/main/resources/
│   └── mule-artifact.json
│
├── pom.xml
└── README.md
```


---



```
## 🚀 How to Run
Prerequisites :-
1)Anypoint Studio 7.x
2)Mule Runtime 4.x
3)MCP Module installed in Studio
4)Cursor installed and configured for MCP
```



---



```
Steps:-
1)Import project into Anypoint Studio
2)Ensure MCP module is added to project dependencies
3)Run the Mule application
4)Verify MCP Server is running on configured port (default: 8081)
5)Open Cursor → Tools & MCP → Add MCP Server
6)Connect to http://localhost:8081
7)Invoke tools using natural language commands
```


