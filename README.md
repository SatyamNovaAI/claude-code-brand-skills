<div align="center">

# 🧩 Claude Code Brand Skills

### A complete, beginner-friendly blueprint for building brand-tailored Claude Code skills

**Write your brand voice, process, and format down once — reuse it forever with a single slash command.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Made for Claude Code](https://img.shields.io/badge/Made%20for-Claude%20Code-8A63D2.svg)](https://docs.anthropic.com/en/docs/claude-code)
[![Skills](https://img.shields.io/badge/Skills-7-2ea44f.svg)](#-the-skills)
[![Beginner Friendly](https://img.shields.io/badge/Beginner-Friendly-ff69b4.svg)](#-step-by-step-setup)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-orange.svg)](CONTRIBUTING.md)

</div>

---

## 📖 The idea in one paragraph

A **Skill** is a reusable instruction kit you save once and reuse forever. Instead of re-explaining *"here's our brand voice, here's how we write a proposal, here's our research process"* every single time, you write it down **once** inside a folder. From then on you type a short command (like `/proposal-decks`) and Claude Code instantly follows your saved process — in your brand's voice, your format, your niche. This repo is simply **how you organize those instruction kits so the tool can find and use them**, plus seven ready-to-edit starter skills. No prior coding knowledge required.

> **The single most important rule:** every skill is just **a folder with a file called `SKILL.md` inside it.** Everything else (`reference/`, `templates/`, `scripts/`) is optional support. If you only ever create the 7 folders + 7 `SKILL.md` files, you already have a working system.

---

## 📑 Table of contents

- [The skills](#-the-skills)
- [Folder structure](#-folder-structure-the-infographic)
- [Anatomy of a skill](#-anatomy-of-a-skill)
- [Quick start](#-quick-start)
- [Step-by-step setup](#-step-by-step-setup)
- [The `_brand` folder](#-the-_brand-folder-your-single-source-of-truth)
- [Glossary](#-glossary--every-term-explained)
- [Which tool does what](#-which-tool-does-what)
- [FAQ](#-faq)
- [Contributing](#-contributing)

---

## 🛠 The skills

Seven starter skills ship in this repo. Each is a self-contained folder you can edit, delete, or duplicate. Type the **command** to run one.

| # | Skill | Command | What it does | Optional support files |
|:-:|-------|---------|--------------|------------------------|
| 1 | **Content Creation** | `/content-creation` | Writes on-brand blog posts, newsletters, and social copy that follow your content pillars and SEO rules. | `reference/content-pillars.md`, `reference/seo-rules.md`, `templates/blog-template.md` |
| 2 | **Video Creation** | `/video-creation` | Drafts video scripts, hooks, and shot lists in your channel's style and pacing. | `reference/video-style-guide.md`, `templates/script-template.md` |
| 3 | **Marketing Presentations** | `/marketing-presentations` | Builds persuasive marketing decks with a consistent narrative arc and slide structure. | `templates/deck-outline.md` |
| 4 | **Proposal Decks** | `/proposal-decks` | Produces structured client proposals with scope, pricing, and a clear next step. | `templates/proposal-template.md` |
| 5 | **SOP Builder** | `/sop-builder` | Turns a messy process into a clean, step-by-step standard operating procedure. | `templates/sop-template.md` |
| 6 | **Lead Generation** | `/lead-generation` | Finds, qualifies, and enriches prospects against your ICP, then formats them for outreach. | `reference/icp-criteria.md`, `scripts/enrich.md` |
| 7 | **Research** | `/research` | Runs a repeatable, source-grounded research process and returns a cited brief. | `reference/trusted-sources.md` |

> 💡 Every skill reads the shared [`_brand/`](#-the-_brand-folder-your-single-source-of-truth) folder, so your voice, colors, customer profile, and offers stay consistent across all seven — update them in one place.

### 📂 Each skill in depth

<details>
<summary><strong>1 · Content Creation</strong> — <code>/content-creation</code></summary>

**Use when:** you need a blog post, newsletter, LinkedIn post, or any written marketing content.
**Reads:** `_brand/brand-voice.md`, `_brand/icp.md`, `reference/content-pillars.md`, `reference/seo-rules.md`.
**Produces:** a draft that matches your tone, targets one of your content pillars, and follows your SEO checklist.
**Edit first:** fill `reference/content-pillars.md` with your real themes and `reference/seo-rules.md` with your keyword and formatting rules.
</details>

<details>
<summary><strong>2 · Video Creation</strong> — <code>/video-creation</code></summary>

**Use when:** you need a script for a YouTube video, Reel, TikTok, or webinar.
**Reads:** `_brand/brand-voice.md`, `reference/video-style-guide.md`, `templates/script-template.md`.
**Produces:** a hook, beat-by-beat script, and shot/caption notes paced for the platform.
**Edit first:** set your pacing, hook style, and do/don'ts in `reference/video-style-guide.md`.
</details>

<details>
<summary><strong>3 · Marketing Presentations</strong> — <code>/marketing-presentations</code></summary>

**Use when:** you need a marketing or pitch deck (product launch, campaign readout, webinar slides).
**Reads:** `_brand/brand-voice.md`, `_brand/visual-identity.md`, `templates/deck-outline.md`.
**Produces:** a slide-by-slide outline with a clear narrative arc and on-brand visual direction.
</details>

<details>
<summary><strong>4 · Proposal Decks</strong> — <code>/proposal-decks</code></summary>

**Use when:** a prospect asks for a proposal and you want a polished, structured deck fast.
**Reads:** `_brand/brand-voice.md`, `_brand/offers.md`, `templates/proposal-template.md`.
**Produces:** a tailored proposal — problem, approach, scope, timeline, pricing, and next step.
</details>

<details>
<summary><strong>5 · SOP Builder</strong> — <code>/sop-builder</code></summary>

**Use when:** you want to document a repeatable process so anyone on the team can run it.
**Reads:** `templates/sop-template.md`.
**Produces:** a numbered SOP with owner, trigger, steps, tools, and a definition of done.
</details>

<details>
<summary><strong>6 · Lead Generation</strong> — <code>/lead-generation</code></summary>

**Use when:** you need a qualified, enriched prospect list ready for outreach.
**Reads:** `_brand/icp.md`, `reference/icp-criteria.md`, `scripts/enrich.md`.
**Produces:** a scored, enriched list with the data points your outreach needs.
**Edit first:** put your firmographic and persona filters in `reference/icp-criteria.md`.
</details>

<details>
<summary><strong>7 · Research</strong> — <code>/research</code></summary>

**Use when:** you need a fact-checked brief on a market, competitor, account, or topic.
**Reads:** `reference/trusted-sources.md`.
**Produces:** a source-grounded summary with citations and a confidence note.
**Edit first:** list the sources you actually trust in `reference/trusted-sources.md`.
</details>

---

## 🗺 Folder structure (the "infographic")

This is the entire map. 📁 = folder, 📄 = file. Indentation shows what lives inside what.

```text
📁 .claude/                         ← the home Claude Code looks in
│
└── 📁 skills/                      ← all your skills live here
    │
    ├── 📁 _brand/                  ← SHARED brand info (every skill reads this)
    │   ├── 📄 brand-voice.md          tone, words to use / avoid
    │   ├── 📄 visual-identity.md      colors, fonts, logo rules
    │   ├── 📄 icp.md                  who your customer is
    │   └── 📄 offers.md               your products / services / pricing
    │
    ├── 📁 content-creation/
    │   ├── 📄 SKILL.md             ★ the main instruction file
    │   ├── 📁 reference/              facts the skill can look up
    │   │   ├── 📄 content-pillars.md
    │   │   └── 📄 seo-rules.md
    │   └── 📁 templates/             reusable starting layouts
    │       └── 📄 blog-template.md
    │
    ├── 📁 video-creation/
    │   ├── 📄 SKILL.md
    │   ├── 📁 reference/
    │   │   └── 📄 video-style-guide.md
    │   └── 📁 templates/
    │       └── 📄 script-template.md
    │
    ├── 📁 marketing-presentations/
    │   ├── 📄 SKILL.md
    │   └── 📁 templates/
    │       └── 📄 deck-outline.md
    │
    ├── 📁 proposal-decks/
    │   ├── 📄 SKILL.md
    │   └── 📁 templates/
    │       └── 📄 proposal-template.md
    │
    ├── 📁 sop-builder/
    │   ├── 📄 SKILL.md
    │   └── 📁 templates/
    │       └── 📄 sop-template.md
    │
    ├── 📁 lead-generation/
    │   ├── 📄 SKILL.md
    │   ├── 📁 reference/
    │   │   └── 📄 icp-criteria.md
    │   └── 📁 scripts/                optional helper steps
    │       └── 📄 enrich.md
    │
    └── 📁 research/
        ├── 📄 SKILL.md
        └── 📁 reference/
            └── 📄 trusted-sources.md
```

---

## 🧬 Anatomy of a skill

Every `SKILL.md` has the same two parts: **frontmatter** (the labels Claude reads) and **instructions** (what to actually do).

```markdown
---
name: proposal-decks
description: Use when the user wants to create a client proposal deck.
  Builds an on-brand, structured proposal.
---

# Proposal Deck Skill

When asked to build a proposal:
1. Read ../_brand/brand-voice.md and ../_brand/offers.md.
2. Use templates/proposal-template.md as the structure.
3. Fill each section for the client's specific need.
4. Keep tone on-brand; end with clear pricing + next step.
```

| Part | What it is | Rule |
|------|-----------|------|
| `---` fences | Mark the **frontmatter** block | Three dashes above and below |
| `name` | The skill's short ID | lowercase-with-hyphens — becomes the `/command` |
| `description` | One sentence on **when** to use it | This is how Claude picks the right skill — be specific |
| Body | The actual instructions | Plain Markdown; point to `_brand/`, `reference/`, `templates/` |

---

## ⚡ Quick start

```bash
# 1. Clone this repo
git clone https://github.com/<your-username>/claude-code-brand-skills.git

# 2. Copy the skills into your user-level Claude config (works in EVERY project)
#    macOS / Linux
cp -r claude-code-brand-skills/.claude/skills ~/.claude/skills
#    Windows (PowerShell)
Copy-Item -Recurse claude-code-brand-skills\.claude\skills $HOME\.claude\skills

# 3. Edit the _brand/ files with your real voice, colors, ICP, and offers

# 4. Open Claude Code and run a skill
/proposal-decks
```

> Prefer the skills to live in **one project only**? Copy `.claude/skills` into that project's root instead of your home folder.

---

## 🪜 Step-by-step setup

Every step has an **easy way** (ask Claude Code to do it) and a **manual way** (do it yourself in a file explorer / editor).

| Step | Do this | Easy way | Manual way |
|:-:|---------|----------|------------|
| **1** | **Choose where skills live.** For brand-wide skills, use **user-level** `~/.claude/skills/` (Windows: `C:\Users\YourName\.claude\skills\`) so every project can use them. | — | Decide home folder vs. project folder |
| **2** | **Create the skills folder.** | *"Create a folder at `~/.claude/skills`"* | In your file explorer make `.claude`, open it, make `skills` |
| **3** | **Build the shared `_brand/` folder first.** Add `brand-voice.md`, `visual-identity.md`, `icp.md`, `offers.md` and fill them with real info. | *"Set up my `_brand` folder"* | Create 4 `.md` files and type your info |
| **4** | **Create your first skill folder** (e.g. `proposal-decks/`) with one required file: `SKILL.md`. | *"Create a skill called proposal-decks that builds client proposal decks in our brand voice"* | Make folder + empty `SKILL.md` |
| **5** | **Write the `SKILL.md`** using the [anatomy shape](#-anatomy-of-a-skill) above. | Let Claude draft it | Paste and edit the template |
| **6** | **Add optional support files** — `templates/` for format, `reference/` for look-up facts. | *"Add a proposal template"* | Create the folders + files |
| **7** | **Test it** — type `/proposal-decks` (or just describe the task). If it follows your instructions, it works. | — | Run the slash command |
| **8** | **Repeat for all 7 skills.** Same pattern every time: folder → `SKILL.md` → optional `templates`/`reference`. | — | — |
| **9** | **Maintain.** When brand, pricing, or process changes, edit the file in `_brand/` (or that skill). Every skill updates instantly. Keep `.claude/` in Git to track changes. | — | — |

📘 A longer narrated version lives in [`docs/SETUP.md`](docs/SETUP.md).

---

## 🎯 The `_brand/` folder — your single source of truth

The underscore keeps it at the top of the list. It holds everything every skill needs to stay on-brand, so you **update brand info once** and all seven skills follow.

| File | Holds | Used by |
|------|-------|---------|
| `brand-voice.md` | Tone, words to use, words to avoid, example sentences | All skills |
| `visual-identity.md` | Colors, fonts, logo rules, layout do/don'ts | Presentations, Proposals, Video |
| `icp.md` | Who your customer is — segments, pains, triggers | Content, Lead Gen, Research, Proposals |
| `offers.md` | Products, services, packages, pricing, guarantees | Proposals, Content, Presentations |

---

## 📚 Glossary — every term explained

| Term | Plain-English meaning |
|------|------------------------|
| **Claude Code** | The app/tool you're using. It reads and writes files and follows instructions — a teammate that lives in your folders. |
| **Skill (Agent Skill)** | A saved set of instructions for one repeatable job. Build once, reuse forever. It's literally just a folder. |
| **Folder (directory)** | A container that holds files or other folders. One folder per skill. |
| **File** | A single document. The most important one is `SKILL.md`. |
| **`.claude/`** | A special config folder (the leading dot makes it a system folder). Claude Code looks here automatically. Don't rename it. |
| **`skills/`** | The folder inside `.claude/` where all your skill folders go. Name must be exactly `skills`. |
| **`SKILL.md`** | The brain of each skill. Tells Claude what the skill is and how to do the job. Name must be exactly `SKILL.md`. |
| **Markdown (`.md`)** | A simple way to write formatted text with plain symbols (`# Heading`, `- bullet`). Any text editor works. |
| **Frontmatter** | The block at the very top of `SKILL.md`, fenced by `---` above and below. Holds `name` and `description`. |
| **`name` field** | The skill's short ID in lowercase-with-hyphens. Becomes the command you type (`/proposal-decks`). |
| **`description` field** | One sentence telling Claude *when* to use this skill. How Claude picks the right one — write it clearly. |
| **`reference/`** | Optional. Facts the skill looks up only when needed. Keeps `SKILL.md` short and fast. |
| **`templates/`** | Optional. Reusable starting layouts so output always follows your format. |
| **`scripts/`** | Optional. Step-by-step helper procedures for more technical tasks (e.g. lead enrichment). |
| **`_brand/`** | Shared folder for voice, colors, customer profile, and offers. Every skill points to it. |
| **Slash command** | How you run a skill: `/` + the name, e.g. `/research`. |
| **Project-level vs User-level** | Project-level = `.claude/skills/` inside one project (only that project uses it). User-level = `~/.claude/skills/` in your home folder (every project uses it). **For brand skills, use user-level.** |

---

## 🧰 Which tool does what

| Task | Tool to use | What it is |
|------|-------------|------------|
| Create folders & files | Claude Code (ask it) *or* File Explorer / Finder | Claude can write files for you; the explorer is the built-in folder browser |
| Write `SKILL.md` content | Any text editor (VS Code, Notepad) *or* Claude Code | A `.md` file is plain text — no special app required |
| Run a skill | Slash command in Claude Code | Type `/skill-name` to trigger it |
| Track changes (optional) | Git | A version-history system; saves snapshots of your folder over time |

---

## ❓ FAQ

**Do I need to know how to code?** No. Skills are plain text files. If you can write a Google Doc, you can write a skill.

**What's the minimum to have a working skill?** One folder + one `SKILL.md` with valid frontmatter. Everything else is optional.

**Where should brand skills live?** User-level (`~/.claude/skills/`) so they work in every project.

**Can I add my own 8th skill?** Yes — copy any skill folder, rename it, and rewrite its `SKILL.md`. See [CONTRIBUTING.md](CONTRIBUTING.md).

**Will updating `_brand/` change all skills?** Yes — that's the point. Skills read `_brand/` at run time, so one edit updates everything.

More in [`docs/FAQ.md`](docs/FAQ.md).

---

## 🤝 Contributing

PRs that add new starter skills, improve templates, or sharpen the docs are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 🧠 Remember the pattern

> **1 skill = 1 folder + 1 `SKILL.md`.** Put shared brand info in `_brand/`. Add `templates/` and `reference/` only when a skill needs them. Run with `/name`. That's the entire system — repeat it seven times and you have a full brand-tailored toolkit.

---

<div align="center">

**Built as a blueprint for brand-tailored Claude Code skills.** · [MIT License](LICENSE)

</div>
