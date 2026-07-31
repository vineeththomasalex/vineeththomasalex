<h1 align="center">Hi, I'm Vineeth Thomas Alex 👋</h1>

<p align="center">
  <strong>Senior Software Engineer @ Microsoft</strong><br>
  Windows Developer Ecosystem & Tools · Windows SDK Owner
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/vineeththomasalex/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://vineeththomasalex.github.io"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=github&logoColor=white" alt="Portfolio"/></a>
</p>

---

### 🧰 What I Do

I build developer tools, SDKs, and platform infrastructure at Microsoft. I currently own the **Windows SDK** on the Windows Developer Ecosystem & Tools team — making it easier for millions of developers to build on Windows.

My work spans the full stack: from low-level Windows debugging and C++ systems code to modern TypeScript/React developer experiences, browser extensions, and AI-powered tooling.

### 🔧 Tech Stack

```
Languages:       Python · C++ · C# · TypeScript
Frontend:        React · Vite · Material-UI
Backend/Cloud:   AWS · Azure · Microsoft Graph API
Dev Tools:       ADO Pipelines · MCP · GitHub Actions
Practices:       TDD · API Design · Security Reviews · Migrations
Specialties:     Windows SDK · Dev Tools · Distribution & Delivery · Windows Debugging
```

### ⭐ Featured — DLL Visualizer

<p align="center">
  <a href="https://vineeththomasalex.github.io/dll-visualizer/">
    <img src="https://raw.githubusercontent.com/vineeththomasalex/dll-visualizer/main/screenshot.png" alt="DLL Visualizer — the memory map of a Windows DLL" width="100%"/>
  </a>
</p>

<p align="center">
  <a href="https://vineeththomasalex.github.io/dll-visualizer/"><img src="https://img.shields.io/badge/Live%20demo-6ea8fe?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live demo"/></a>
  <a href="https://github.com/vineeththomasalex/dll-visualizer"><img src="https://img.shields.io/badge/Source-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source"/></a>
  <a href="https://github.com/vineeththomasalex/dll-visualizer/stargazers"><img src="https://img.shields.io/github/stars/vineeththomasalex/dll-visualizer?style=for-the-badge&color=57d9b4&labelColor=181717" alt="Stars"/></a>
</p>

**See inside a Windows binary — entirely in your browser.** Drop in a `.dll`, `.exe` or `.sys` and get the exact layout the Windows loader will build in memory. No upload, no server, no install.

- 🗺️ **Memory map** — the image as one proportional, colour-coded block, with data-directory tables painted on top and a virtual ↔ file layout toggle
- 📖 **Every header field explained** — DOS, Rich, COFF, optional header, all 16 data directories, load config, TLS and certificates, each with a plain-English note
- 🔗 **Imports & exports** — grouped by module *and* by what they actually do: file I/O, registry, crypto, networking, ETW, NT native API
- 🔣 **PDB symbols** — an MSF/PDB reader that runs in the browser and verifies the GUID + age against the image's debug record
- ⚙️ **Live disassembly** — Capstone compiled to WebAssembly, seeded from the entry point, exports and your symbols
- 🔀 **Compare two builds** — shared-scale layout ribbons, byte-level similarity, dependency and API churn, with breaking changes and mitigation regressions called out

> Written from scratch against the PE/COFF specification — no binary-parsing dependency.

---

### 🧭 More Projects

#### 🎤 AI-Powered Tools

| Project | Description | Tech |
|---------|-------------|------|
| [**System Design Interviewer**](https://github.com/vineeththomasalex/system-design-interviewer) | AI mock interviewer for system design practice — real-time voice via Gemini Live API, YAML-driven diagrams, canvas monitoring, 10 question templates, structured scoring & reports | React · TypeScript · Gemini Live API · Web Audio |

#### 🛠️ Developer Tools & Utilities

| Project | Description | Tech |
|---------|-------------|------|
| [**Architecture Diagrammer**](https://github.com/vineeththomasalex/architecture-diagrammer) | YAML-to-diagram tool with 20 node types, draggable nodes, pen/laser drawing, auto-layout, themes & SVG export | React · TypeScript · SVG · CodeMirror |
| [**Binary Explorer**](https://github.com/vineeththomasalex/binary-explorer) | Drop in a PE/ELF binary — inspect headers, imports, exports, sections, hex dump & strings. All client-side | React · TypeScript · DataView/ArrayBuffer |
| [**JSON Swiss Army Knife**](https://github.com/vineeththomasalex/json-swiss-army-knife) | Format, validate, diff, convert (JSON↔YAML↔CSV), and generate TypeScript interfaces from JSON | React · TypeScript · js-yaml |
| [**CRON Visualizer**](https://github.com/vineeththomasalex/cron-visualizer) | Parse cron expressions into plain English, see next runs, and visualize schedules on a calendar | React · TypeScript · Custom Parser |

#### 📊 Decision & Planning Tools

| Project | Description | Tech |
|---------|-------------|------|
| [**Decision Matrix**](https://github.com/vineeththomasalex/decision-matrix) | Weighted scoring tool for comparing options — shareable via URL, exportable as Markdown | React · TypeScript · URL State |
| [**Meeting Cost Calculator**](https://github.com/vineeththomasalex/meeting-cost-calculator) | Real-time meeting cost ticker with role-based rates, fun stats, and meeting history | React · TypeScript · localStorage |
| [**Incident Timeline Builder**](https://github.com/vineeththomasalex/incident-timeline-builder) | Build visual postmortem timelines with severity coding, drag-and-drop, templates & Markdown export | React · TypeScript · HTML5 DnD |

#### 🔌 Extensions & Integrations

| Project | Description | Tech |
|---------|-------------|------|
| [**ADOPagesExtension**](https://github.com/vineeththomasalex/ADOPagesExtension) | Chrome extension that renders HTML files in Azure DevOps repos as live webpages | Manifest V3 · AzDO REST API |
| [**DocxRedliner**](https://github.com/vineeththomasalex/DocxRedliner) | Offline browser-based DOCX diff tool with Git-style redlining & synchronized scrolling | TypeScript · Web Workers · diff-match-patch |
| [**SharePointCopyBot**](https://github.com/vineeththomasalex/SharePointCopyBot) | Zero-infrastructure SharePoint sync tool running entirely in the browser | React · MSAL.js · Graph API · IndexedDB |
| [**HubSpotProject**](https://github.com/vineeththomasalex/HubSpotProject) | AI-powered Gmail extension integrating HubSpot CRM data with OpenAI for smart email replies | Manifest V3 · React · OpenAI API |
| [**personal-whiteboard-app**](https://github.com/vineeththomasalex/personal-whiteboard-app) | Microsoft Teams whiteboard app with personal drawing & presenter sharing | JavaScript · Teams SDK |

### 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=vineeththomasalex&show_icons=true&theme=github_dark&hide_border=true&count_private=true" height="165" alt="GitHub Stats"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=vineeththomasalex&layout=compact&theme=github_dark&hide_border=true" height="165" alt="Top Languages"/>
</p>

---

<p align="center">
  <em>Building developer tools that scale. Always shipping.</em>
</p>

