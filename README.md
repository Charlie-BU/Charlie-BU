<div align="center">

# 🤵 Hi, I’m Charlie

**Full-stack engineer at [AirJelly](https://www.airjelly.ai/) · Software Engineering at [Tongji University](https://cs.tongji.edu.cn/)**

[Website](https://charliebu.cn) · [GitHub](https://github.com/Charlie-BU) · [Email](mailto:15947513567charlie@gmail.com) · [CV ↗](https://charlie-assets.oss-rg-china-mainland.aliyuncs.com/CV-2026.05.pdf)

</div>

## 👨‍💻 About Me

- 🪼 **Engineer at [AirJelly / Low Entropy AI](https://www.airjelly.ai/)** in Beijing, working on how desktop agents see, remember, and share context.
- 🏢 **Former engineering intern at ByteDance** across Data-AML, ByteDance Cloud, and Meego AI.
- 🎓 **Software Engineering student** at [Tongji University](https://cs.tongji.edu.cn/) in Shanghai.
- 🌱 **Open-source contributor** to [Robyn](https://github.com/sansyrox/robyn), an async Python web framework powered by a Rust runtime.
- 🏓 **Table tennis player since age six.** At Tongji, that interest turned into [TJTT](https://github.com/Charlie-BU/TJTT-Studio), a campus rating website and mini program that sparked an interest in full-stack development.
- 🌍 **Applied ML collaborator** with Jeron (NUS) and Justin (Germany) on [chronic disease prediction](https://github.com/Charlie-BU/Diabetes-prediction).

## 🪼 Engineering at AirJelly

> **Recent work · October–November 2026**  
> Native desktop capture, editable agent memory, and reliable sync for a cross-platform desktop agent.

- **Desktop perception.** Added direct window capture with ScreenCaptureKit on macOS and Windows Graphics Capture on Windows. Built Windows UI Automation tree capture to give the agent structured context alongside pixels. Added timeouts and explicit failure handling for unavailable windows and protected input.
- **Agent memory.** Helped move the personal profile from vector-backed storage to editable files. Built audited fact corrections and deletions through both the UI and agent tools, with version checks to prevent stale edits. Improved profile compaction so it retains the evidence behind existing facts.
- **Daily reports.** Added incremental refresh as new activity arrives. Preserved earlier cited events across refreshes so a changing report can still point back to its evidence.
- **Team sync.** Built a live update path alongside historical backfill, with batched privacy review before sharing. Refined change detection to track individual rows so live sync can pick up targeted updates and recover missed changes.
- **Website agent.** Helped bring the website agent from its initial framework and knowledge base to a live MVP, then connected product analytics and agent tracing.

## 🏢 Previously at ByteDance

**Engineering internship · August 2025–August 2026**

- **Data-AML.** Worked on frontend implementation and contributed to the team’s FORCE conference preparation.
- **ByteDance Cloud.** Built an automated anomaly inspection tool for AI components from scratch, covering technical design, implementation, and QA iterations.
- **Meego AI.** Worked on an agent product built with Go and Eino. Resolved 40+ interaction, UI, and usability bugs during a month of beta testing.

[Read the internship retrospective on Douyin (Chinese) ↗](https://www.douyin.com/article/7671023135059201290)

## 🔓 Open-source work

| Project | What I built |
| :--- | :--- |
| 🧭 **[Personal Atlas ↗](https://github.com/Charlie-BU/Personal-Atlas)** | A Git-backed knowledge base for agents. Markdown records and source references feed a JSON relationship graph that can be explored offline. The November update added multi-select and date-range filters. |
| 🏫 **[TongjiStudentAgent ↗](https://github.com/Charlie-BU/TongjiStudentAgent)** | A campus agent built in Go with Hertz and Eino. It streams conversations over SSE, persists sessions, and connects to a remote MCP server through a tool allowlist. Campus deployment is an ongoing exploration. |
| ⚙️ **[CAM Server ↗](https://github.com/Charlie-BU/CAM-Server)** | A versioned API management backend built with Robyn and PostgreSQL. It snapshots API drafts per iteration, publishes service versions, and powers a companion CLI that generates typed TypeScript clients. |

## 🛠️ Tech Stack

| Area | Tools and patterns |
| :--- | :--- |
| **Languages & runtimes** | TypeScript, JavaScript, Go, Python, Swift, C++, Node.js, Bun |
| **Desktop & native** | Electron, React, Vite, ScreenCaptureKit, Windows Graphics Capture, Windows UI Automation |
| **Agents & model integration** | Eino, LangChain, LangGraph, MCP, OpenRouter and Ark Responses APIs, knowledge retrieval, tracing |
| **Backend & data** | Hertz, Robyn, PostgreSQL, Redis, LanceDB, SQLAlchemy, Alembic, JWT, SSE |
| **Web & mini programs** | React, Vue 3, uni-app, typed TypeScript client generation |
| **Testing & workflows** | Vitest, integration tests, GitHub Actions, GitLab CI, Electron Builder |

Interests include agent infrastructure, IoT, and functional programming with first-class functions.

## 📈 GitHub Stats

<div align="center">
  <img alt="Charlie's GitHub activity stats" src="https://github-readme-stats-five-beta-43.vercel.app/api?username=Charlie-BU&amp;show_icons=true&amp;count_private=true&amp;hide=issues&amp;bg_color=30,e96443,904e95&amp;title_color=fff&amp;text_color=fff&amp;line_height=24" height="190" />
  <img alt="Charlie's top GitHub languages" src="https://github-readme-stats-five-beta-43.vercel.app/api/top-langs/?username=Charlie-BU&amp;layout=compact&amp;bg_color=30,e96443,904e95&amp;title_color=fff&amp;text_color=fff&amp;hide=Jupyter%20Notebook,HTML" height="190" />
</div>

<div align="center">
  <img alt="Charlie's GitHub contribution streak" src="https://github-readme-streak-stats.herokuapp.com/?user=Charlie-BU&amp;theme=radical" height="190" />
</div>

---

> **“Laziness is the primary productive force!”**
