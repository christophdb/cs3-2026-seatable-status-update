# SeaTable Status Update — Storyline

## Überblick

**Titel:** "SeaTable Status Update"
**Konferenz:** CS3 2026, University of Oslo
**Datum:** 18. März 2026
**Dauer:** ~15 Minuten
**Session:** Status Updates

**Roter Faden:** Seit CS3 2025 (v5.2) ist viel passiert — drei Releases, hunderte Features. Aber die eigentliche Geschichte ist nicht die Feature-Liste, sondern ein fundamentaler Fokus-Shift: SeaTable entwickelt sich von einer No-Code-Datenbank zu einer AI-nativen Applikationsplattform. Was das für die User konkret bedeutet, ist der Kern dieses Talks.

**Kernaussage:** "We shipped a thousand features. But the real story is a shift in what SeaTable is becoming."

---

## Akt 1: "SeaTable = Lego" (1-2 Min)

### Quick Recap für Neulinge und Reminder für Bekannte

**Slide 1 — Titel**
Titel-Slide mit Name, Konferenz, Datum.

**Slide 2 — Lego-Bild**
Das bekannte Lego-Bild (bereits vorhanden: `seatable-like-lego.jpg`), full-screen als Background.
Speaker sagt: "For those who are new: SeaTable is like Lego. Standard components — tables, forms, automations, views — that you combine to build whatever you need. No programming. Fully self-hostable. From the developers of Seafile."

**Slide 3 — One-Liner**
> "SeaTable is the world's leading self-hosted, no-code platform to build your own business processes and workflows."

Kurz, klar, weiter. Keine Feature-Liste, kein Sales-Pitch. Das Publikum kennt SeaTable größtenteils schon vom letzten Jahr.

---

## Akt 2: "A thousand cool things" (2-3 Min)

### Alle Features auf einer Slide — und dann bewusst weiterziehen

**Slide 4 — Section Divider**
"What happened since CS3 2025?" (Scoped-Slide)

**Slide 5 — Die Feature-Wand**
Eine einzige Slide mit ALLEN nennenswerten Features aus 5.3, 6.0 und 6.1 — bewusst dicht gepackt, fast überwältigend. Drei Spalten:

| 5.3 (Juni 2025) | 6.0 (Nov 2025) | 6.1 (coming) |
|---|---|---|
| Unified Comments | Plugins → Native Views | Timeline → Native View |
| Enhanced App Permissions | AI Automations (Beta) | AI Chat Plugin (Beta) |
| Report Design Plugin | Redesigned Automation Editor | MCP Server |
| Variable Row Heights | Phone Number Column | AI Usage Tracking |
| Cross-table Links in Forms | Big Data Export | iOS Client |
| Password-protected Apps | Complex AND/OR Filters | BSI Certification |
| Configurable Week Start | SAML SSO | ... |
| React 18 Upgrade | ... | ... |

Speaker sagt: "Three releases. Hundreds of changes. I could talk about each of these for ten minutes. Unified comments, a new plugin, native views, a completely redesigned automation editor, a new column type, AI automations... But I won't. Because there's something much more important than the individual features."

→ **Der Punkt ist:** Die Slide soll bewusst voll sein. Der Speaker lässt sie kurz wirken, rattert ein paar Features runter, und zieht dann weiter. Das schafft den Kontrast zum nächsten Akt.

---

## Akt 3: "The Focus Shift" (3-4 Min)

### Von No-Code Database zu AI-Native Platform

**Slide 6 — Section Divider**
"The Big Picture" (Scoped-Slide)

**Slide 7 — Der Shift**
Gegenüberstellung, zwei Spalten oder visuell als Vorher/Nachher:

**Before (v5.2):**
- Plugins for visualization (Calendar, Kanban, Gallery = installable add-ons)
- No AI capabilities
- App Builder: solid basics
- Platform = flexible database + forms + automations

**Now (v6.0+):**
- Native Views (Calendar, Kanban, Gallery = first-class citizens)
- AI Automations with self-hosted LLMs
- AI Chat Plugin with MCP
- App Builder: mature application platform
- Platform = AI-native application platform

Speaker sagt: "Look at the left column — that was SeaTable one year ago. A really good no-code database with plugins. Look at the right — that's SeaTable today. The plugins are gone — they're native views now. AI isn't an afterthought, it's built into the automation engine. And with MCP, the AI can actually talk to your data. This isn't an incremental upgrade. It's a platform shift."

**Slide 8 — Die drei großen Moves**
Drei große Blöcke, jeweils mit einem Bild/Screenshot:

1. **Plugins → Native Views** — Screenshot: View-Switcher in SeaTable mit Calendar/Kanban/Gallery als native Options
2. **AI Automations** — Screenshot: AI-Automation im Automation Editor
3. **AI Chat + MCP** — Screenshot: AI-Chat-Plugin in Aktion (Teaser für den nächsten Tag)

Speaker sagt: "These three changes define the shift. First: plugins became native views. That's not cosmetic — it means permissions, sharing, real-time collaboration, all built in. Second: AI automations. Summarize, OCR, extract, classify — running on your own server, no data leaves your network. Third: an AI chatbot that can actually chat with your data using MCP. I'll tell that full story tomorrow."

---

## Akt 4: "What this means for you" (4-5 Min)

### Konkrete Szenarien — was können User JETZT damit tun?

**Slide 9 — Section Divider**
"What this means in practice" (Scoped-Slide)

**Slide 10 — Szenario 1: Forschungsanträge**
Bild/Screenshot einer SeaTable-Base mit Forschungsanträgen.

> "1,000 incoming research proposals. SeaTable reads them via OCR, extracts applicant, amount and topic, classifies them by department — all running on your own server."

Speaker sagt: "Think about a university administration office. Before 6.0, you needed a developer, a cloud AI API, and weeks of work. Now, a non-technical staff member sets this up in minutes. And the data never leaves your infrastructure."

**Slide 11 — Punchline**
Cite-Slide, groß und zentral:
> "No code. No cloud. No data leaves your server."

Pause. Wirken lassen.

**Slide 12 — Szenario 2: Facilities Management**
Bild/Screenshot einer App mit Kanban-Board für Wartungsaufträge.

Speaker sagt: "A facilities team tracking maintenance requests. The Kanban view is now native — so every team member sees real-time updates, can comment, gets permissions per column. The department head sees a calendar view of the same data. Same base, different views, proper permissions. No plugin installation, no admin ticket."

**Slide 13 — Szenario 3: Chat with your data**
Screenshot des AI-Chat-Plugins.

Speaker sagt: "And here's where it gets really interesting. A project manager opens the chat and asks: 'Which projects are overdue? Group by owner.' The AI doesn't guess — it queries the actual data via MCP and returns the real answer. This is not a toy demo — this works today. But there's a story behind it, and that's my talk tomorrow."

---

## Akt 5: "What's coming" (2-3 Min)

### Outlook auf das kommende Jahr

**Slide 14 — Section Divider**
"What's next?" (Scoped-Slide)

**Slide 15 — Roadmap-Slide**
Wenige, große Punkte — kein Feature-Friedhof:

- **Timeline → Native View** (6.1) — letztes Plugin wird native
- **AI Assistant** — proaktive Unterstützung bei der Arbeit mit Daten
- **iOS Client** — ergänzt die Android-App
- **BSI Certification** — Sicherheitszertifizierung für den öffentlichen Sektor
- **MCP Server** — open source, AI-Agenten können direkt mit SeaTable arbeiten

Speaker sagt: "The trajectory is clear. Every plugin becomes a native view. AI becomes deeper integrated — not just automations, but an assistant that proactively helps you. Mobile gets proper iOS support. And for the public sector: BSI certification is in progress."

**Slide 16 — Teaser für den AI-Talk**
> "How to Run Your Own AI — Real-life experiences operating a self-hosted LLM"
> Tomorrow, March 19th, 12:10 PM

Speaker sagt: "If you want the full story about self-hosting AI, MCP, and where we hit the limits — come to my talk tomorrow."

**Slide 17 — Thank You / QR Code**
"Thank you! Questions?" + QR-Code zur Präsentation.

---

## Anmerkungen zur Umsetzung

### Zeitplanung (15 Minuten)

| Akt | Thema | Dauer |
|-----|-------|-------|
| 1 | SeaTable = Lego (Recap) | 1-2 Min |
| 2 | A thousand cool things (Feature-Wand) | 2-3 Min |
| 3 | The Focus Shift (Platform-Transformation) | 3-4 Min |
| 4 | What this means for you (Szenarien) | 4-5 Min |
| 5 | What's coming (Outlook + Teaser) | 2-3 Min |

**Gesamt:** 12-17 Minuten — passt gut in 15 Minuten.

### Slide-Count: ~17 Slides

Davon:
- 4 Section Divider (scoped)
- 3-4 Screenshot/Bild-Slides
- 2 Cite-Slides (Punchlines)
- 1 Feature-Wand (bewusst dicht)
- Rest: leichte Text-Slides mit wenig Inhalt

### Bildmaterial benötigt
- `seatable-like-lego.jpg` — vorhanden
- Screenshot: View-Switcher mit nativen Views (Calendar/Kanban/Gallery)
- Screenshot: AI-Automation im Editor
- Screenshot: AI-Chat-Plugin in Aktion
- Screenshot: SeaTable-Base mit Forschungsanträgen (oder ähnliches reales Szenario)
- Screenshot: App mit Kanban-Board
- QR-Code zur Präsentation

### Verbindung zum zweiten Talk
Akt 4, Szenario 3 (Chat with your data) und Slide 16 teasen den AI-Talk am nächsten Tag an. Der Status-Update erzählt das "Was", der AI-Talk erzählt das "Wie und Warum".

### Kernunterschied zum bisherigen Slides.md
Die bestehende Präsentation ist feature-orientiert: jedes Feature bekommt 1-2 Slides mit Bullet-Points. Die neue Storyline ist narrativ-orientiert: Features werden nur kurz gezeigt (Feature-Wand), der Fokus liegt auf dem Shift und den konkreten Auswirkungen für User. Weniger Text, mehr Bilder, mehr "so what?".
