---
marp: true
theme: seatable
paginate: false
header: "SeaTable Status Update"
footer: ""
---

<!-- _class: first -->
<!-- _footer: '' -->

# Status Update SeaTable

Christoph Dyllick-Brenzinger
CS3 2026 · University of Oslo · March 18th, 2026

![bg right auto](./img/image_434.png)

<!--
Welcome everyone. I'm Christoph, co-founder of SeaTable, which many of you probably know already. This is our status update: what happened in the past year, and more importantly, where we're headed.
-->

---

<!-- _class: scoped -->

# Quick Recap: What is SeaTable?

<!--
For those who are new — a quick recap.
-->

---

<cite>SeaTable is the world's leading self-hosted, no-code platform to build your own business processes and workflows.</cite>

<!--
That's our one-liner. Self-hosted, no-code, and you build your own processes. Most of you know this already, so let's move on to what's new.
-->

---

<!-- _header: "" -->

![bg](./img/seatable-like-lego.jpg)

<!--
A better description for SeaTable might be this: SeaTable is like Lego. Standard components — tables, forms, automations, views, apps — that you combine to build whatever you need. No programming. Fully self-hostable. From the developers of Seafile.
-->

---

<!-- _class: scoped -->

# What happened since CS3 2025?

<!--
Last year at CS3 in Munich we had version 5.2. Now we're on 6.0, and 6.1 is around the corner. That mean three releases, hundreds of changes. Let me give you the overview.
-->

---

# Three releases. Hundreds of features.

| 5.3 (June 2025) | 6.0 (November 2025) | 6.1 (coming soon) |
|---|---|---|
| Unified Comments | Plugins → Native Views | Timeline and Tree View |
| Enhanced App Permissions | AI Automations | AI Chat Plugin |
| Report Design Plugin | Redesigned Automation Editor | MCP Server |
| Variable Row Heights | Phone Number Column | Team Limit Tracking |
| React 18 Upgrade | Big Data Export | Sync with Google Calendar |
| New App Page Types | Complex AND/OR Filters | Airtable Import |
| First day of month selection | SSO for Teams | Dynamic record selection<br/> filtering in link columns |

<!--
Here's everything at a glance. Three releases. Unified comments, a report design plugin, enhanced permissions in 5.3. Native views, AI automations, a completely redesigned automation editor in 6.0. And 6.1 brings an AI chat plugin, an MCP server, and an iOS client. I could spend ten minutes on each of these — but I won't. Because there's something much more important than the individual features.
-->

---

<!-- _class: scoped -->

# The Big Picture

<!--
Let's zoom out and look at the big picture.
-->

---

# From No-Code Database to AI-Native Platform

<div class="grid fs120">
<div class="col-6 border">

#### CS3 2025 (v5.2)

- Plugins for visualization
- App Builder: solid basics
- No AI capabilities

</div>
<div class="col-6 border">

#### Today (v6.0+)

- **Native views** replace plugins
- App Builder: **mature platform**
- **AI automations** with self-hosted LLMs
- **AI Chat** with MCP

</div>
</div>

<!--
This is the real story. Look at the left — that was SeaTable one year ago. A really good no-code database with plugins. Look at the right — that's SeaTable today. The plugins are gone, they're native views now. The app builder has grown up. AI isn't an afterthought, it's built into the automation engine. And with MCP, the AI can actually talk to your data. This isn't an incremental upgrade. It's a platform shift.

Let me show you the three major shifts!
-->

---
<!-- _header: "" -->

![bg w:800px](./img/native-views-seatable.png)

<!-- Move 1: Native Views:
Calendar, Kanban, Gallery are now **first-class citizens** with permissions, sharing, and real-time collaboration. -->

---
<!-- _header: "" -->

![bg w:740px](./img/automation-wizard-seatable.png)

<!-- Move 2: AI Automations:
Summarize, OCR, Extract, Classify — running on **your own server**. No data leaves your network. -->

---
<!-- _header: "" -->

![bg w:800px](./img/claude-code-connected-to-mcp-seatable-com.png)

<!-- Move 3: AI Chat + MCP: 
Ask questions in natural language. The AI queries **your real data** via MCP.

-->

---

<!-- _class: scoped -->

# What this means in practice

<!--
These three changes define the shift. First: plugins became native views. That's not cosmetic — it means permissions, sharing, real-time collaboration, all built in. No more plugin installation, no admin ticket. Second: AI automations. Summarize, OCR, extract, classify — running on our own server in Germany, no data leaves your network. And third: an AI chatbot that can actually chat with your data using MCP — the Model Context Protocol. I'll tell that full story tomorrow.

Let me show you what this actually looks like for real users.
-->

---

# Scenario: Research Proposals

<cite>

> "1,000 incoming research proposals." 
> 
> SeaTable reads them via OCR, extracts applicant, amount and topic, classifies them by department.

</cite>

<!--
Think about a university administration office that receives hundreds of funding applications. Before SeaTable 6.0, you needed a developer, a cloud AI API, and weeks of work. Now, a non-technical staff member sets this up in minutes. The automation runs in the background — one row in, one result out. And the data never leaves your infrastructure.
-->

---

# Scenario: Facilities Management

<div class="grid">
<div class="col-8">

![w:600px](./img/kanban.png)

![w:600px](./img/calendar.png)

</div>
<div class="col-4">

Native Kanban view with **real-time updates**, per-column permissions, and comments — no plugin needed.

<br/><br/>

The department head sees a **calendar view** of the same data. Same base, different views, proper access control.

</div>
</div>

<!--
A facilities team tracking maintenance requests. The Kanban view is now native — every team member sees real-time updates, can comment, gets permissions per column. The department head sees a calendar view of the same data. Same base, different views, proper permissions. No plugin installation, no admin ticket needed.
-->

---

<!-- _header: "" -->

![bg contain](./img/ai-chat.png)

<!--
And here's where it gets really interesting. A project manager opens the chat and asks: "Which projects are overdue? Group by owner." The AI doesn't guess — it queries the actual data via MCP and returns the real answer. This is not a toy demo — this works today. But there's a whole story behind how we built this, how we hit the limits of self-hosting, and why we ended up with a hybrid architecture. That's my talk tomorrow.
-->

---

<!-- _header: ""-->

<div class="grid sf120">
<div class="border col-12">

<cite>No code.<br>Fully-Self Hosted.<br>Full AI capabilities.<br>Accessible to everyone.</cite>

</div></div>

<!--
Let that sink in. Full AI capabilities, fully self-hosted, accessible to everyone — not just developers. That's what differentiates SeaTable from every other AI integration out there.
-->

---

<!-- _class: scoped -->

# Want to know more how we run our own AI?


---

# Don't miss tomorrow's talk!


<div class="fs120 poppins bold">

> How to Run Your Own AI?
>
> Real-life experiences operating a self-hosted LLM

</div>

Tomorrow, March 19th, 12:10 PM — Session: AI and Storage

<!--
If you want the full story about self-hosting AI, MCP, and where we hit the limits — come to my talk tomorrow. I'll share our practical experiences deploying Gemma 3 on GPU infrastructure, the two-stage architecture we built for token optimization, and why the answer is a hybrid approach.
-->

---

<!-- speaker notes
Thank you very much. This was the presentation:

Status Update of the no-code platform SeaTable

SeaTable is the world’s leading self-hosted no-code platform. It empowers teams to design, build, and automate business processes in record time — all without writing a single line of code. Users can easily model their data, manage permissions for internal and external collaborators, and visualize information through a variety of chart types. Built-in automations help streamline workflows and accelerate digital transformation across organizations of any size.

With version 6.0, SeaTable introduced AI-powered automations that combine the flexibility of its no‑code environment with the rapidly advancing capabilities of artificial intelligence. SeaTable integrates seamlessly with providers such as OpenAI and also supports self‑hosted large language models.

In this presentation, I will highlight the major innovations introduced in SeaTable over the past year and demonstrate how they unlock new levels of efficiency and customization for data-driven teams.

qr-code generated with https://qr.io.
More Info about the releases at https://seatable.com/blog
-->

# Interested in this presentation?

![w:300px](./img/qrcode.png)

- online: https://christophdb.github.io/cs3-2026-status-update-seatable/.
- pdf: https://github.com/christophdb/cs3-2026-status-update-seatable/blob/main/Slides.pdf