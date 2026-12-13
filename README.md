# AI Connectors for Engineering Software (MCP)

> Case study. The source code is private; this repository describes the problem, the design and the main technical decisions.

Python-based [Model Context Protocol](https://modelcontextprotocol.io) servers and plugins that let AI assistants work directly inside the tools architects and structural engineers use every day:

- **Architecture and design:** Revit, AutoCAD, 3ds Max
- **Structural analysis:** SAP2000, ETABS, SAFE

## The problem

Engineers spend a large share of their time on repetitive work inside desktop applications: building and editing models, renaming and tagging elements, setting up load cases, exporting results and producing documentation. Each application has its own automation API, usually desktop-only and hard to script, so most of this work is still done by hand. AI assistants can plan this kind of work well, but they have no way to reach into the applications themselves.

## The solution

A family of MCP servers, one per application, that expose each application's capabilities to an AI assistant as well-defined tools. An engineer describes what they want in plain language ("add a 3 m grid on levels 2 to 5", "run the analysis and list the beams over 90% utilization"), and the assistant calls the right tools, reads back the results and reports what changed.

- One MCP server per application, written in Python.
- A bridge for each application that talks to the vendor's own automation API: a plugin or add-in running inside the host application where the API requires it, or the application's external API (for example CSI's OAPI for SAP2000, ETABS and SAFE).
- Tools for reading the model, making changes, running analyses and exporting results and documentation.

## Architecture

```mermaid
flowchart LR
    U[Engineer] -->|natural language| AI[AI assistant<br/>MCP client]
    AI <-->|MCP: tool calls & results| MCP

    subgraph MCP["MCP servers (Python)"]
        M1[Revit server]
        M2[AutoCAD server]
        M3[3ds Max server]
        M4[SAP2000 server]
        M5[ETABS server]
        M6[SAFE server]
    end

    subgraph Hosts["Desktop applications"]
        direction TB
        B1[Plugin / add-in] --> A1[Revit / AutoCAD / 3ds Max]
        B2[Vendor automation API] --> A2[SAP2000 / ETABS / SAFE]
    end

    M1 & M2 & M3 <--> B1
    M4 & M5 & M6 <--> B2
```

## Key technical decisions

1. **One server per application.** Each application has a very different API and object model. Separate servers keep each one small, let engineers install only what they use, and stop a problem in one integration from affecting the others.
2. **Task-level tools, not raw API calls.** Tools are shaped around what an engineer wants to do (create a grid, assign sections, run an analysis, export a schedule) rather than mirroring every API method. This gives the assistant fewer, clearer choices and makes results more reliable.
3. **Read before write.** Every server exposes tools to inspect the current model, so the assistant can check the state before it changes anything and confirm the result afterwards.
4. **Structured results.** Tools return structured data (element IDs, values, units) instead of free text, so the assistant can chain steps and report exact numbers back to the engineer.
5. **Python for the servers.** Python has mature MCP tooling and good access to the Windows automation interfaces these applications expose, which keeps the integration layer in one language.

## Demo

<!-- To add screenshots or a GIF: put the files in a docs/ folder and remove the comment markers below.
![Revit demo](docs/revit-demo.gif)
![ETABS demo](docs/etabs-demo.png)
-->

_Screenshots and demos coming soon._

---

Built by [Mahmood Awwad](https://github.com/ma7moodawwad).
