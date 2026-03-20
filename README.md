# 📐 ClaudeSkill-Design-Doc

> 🤖 A Claude Code skill that generates professional Architecture Design Documents (ADDs) for any repository.

📖 Derived from [Google Technical Writing — Documents](https://developers.google.com/tech-writing/one/documents)

## ✨ What It Does

This skill analyzes your codebase and produces a comprehensive **Architecture Design Document (ADD)** following Google's technical writing standards. Just run the `/design-doc` command in Claude Code and get a polished `DESIGN_DOC.md` covering architecture, trade-offs, cross-cutting concerns, and more.

🔄 **Auto-updates the `Last Updated` date** every time the document is created or modified — no manual date tracking needed.

## 📦 Contents

| File | Description |
|------|-------------|
| `design-doc.md` | 🧠 The Claude Code skill definition / prompt template |
| `LICENSE` | 📄 MIT License |

## 🚀 Installation

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and configured

### Option 1: Global install (available in all projects)

```bash
# Create the commands directory if it doesn't exist
mkdir -p ~/.claude/commands

# Copy the skill file
cp design-doc.md ~/.claude/commands/design-doc.md
```

### Option 2: Per-project install (available only in a specific repo)

```bash
# From your project root
mkdir -p .claude/commands

# Copy the skill file
cp /path/to/ClaudeSkill-Design-Doc/design-doc.md .claude/commands/design-doc.md
```

### Option 3: Clone and install

```bash
git clone https://github.com/your-username/ClaudeSkill-Design-Doc.git
mkdir -p ~/.claude/commands
cp ClaudeSkill-Design-Doc/design-doc.md ~/.claude/commands/design-doc.md
```

Once installed, restart Claude Code and the `/design-doc` slash command becomes available.

## 🛠️ Usage

Inside any repository with Claude Code running:

```
/design-doc
```

### Optional Arguments

```
/design-doc docs/DESIGN.md          # custom output path
/design-doc focus on the API layer   # focus on a specific area
```

## 📝 What Gets Generated

The skill produces a design document with **10 required sections**:

1. 🔍 **Overview** — what the system does and why
2. 🧭 **Context & Motivation** — problem statement and prior art
3. 🎯 **Scope** — what's in and out of scope
4. 👥 **Target Audience & Prerequisites** — who should read this
5. 🏗️ **Architecture & High-Level Design** — components, data flow, diagrams
6. 🔧 **Detailed Design** — deep dive into each module
7. ⚖️ **Trade-offs & Alternatives** — decisions and rationale
8. 🔀 **Cross-Cutting Concerns** — errors, security, performance, testing
9. 🚧 **Known Limitations & Future Work** — gaps and roadmap
10. 📚 **References** — related docs and specs

## ✍️ Writing Style

The generated docs follow **[Google Technical Writing](https://developers.google.com/tech-writing/one/documents)** principles:

- ✅ Active voice
- ✅ State scope early
- ✅ Write for scanning
- ✅ Lists and tables for structured info
- ✅ Precise, unambiguous language
- ✅ Short, focused paragraphs
- ✅ Mermaid diagrams for all visual architecture representations

## 📄 License

MIT — see [LICENSE](LICENSE) for details.

---

💡 *Built for use with [Claude Code](https://claude.ai) by Anthropic.*
