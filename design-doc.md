# Generate Google-Style Design Doc

Generate a professional Google-style design document based on the current repository.

## Instructions

Analyze the repository thoroughly, then produce a complete Architecture Design Document (ADD) in Markdown following the structure and principles below. Output the document to a file named `DESIGN_DOC.md` in the repo root (or a path specified by the user).

**Important — Date Tracking:** If an existing `DESIGN_DOC.md` already exists, read it first. When creating or updating the document, always set the `**Last Updated:**` field to today's date. This ensures the document always reflects when it was last modified.

### Step 1: Explore the Repository

Before writing, gather context by:

1. Reading `README.md`, `CLAUDE.md`, `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, or equivalent project manifests.
2. Identifying the primary language(s), frameworks, and dependencies.
3. Mapping the high-level directory structure and module boundaries.
4. Reading key source files to understand core abstractions, data flow, and entry points.
5. Checking for existing docs, ADRs, or architecture notes.
6. Reviewing recent git history (`git log --oneline -30`) to understand active development areas.

### Step 2: Write the Design Document

Use the following template. Every section is required unless marked optional. Replace placeholder text with real content derived from the repo.

---

```markdown
# [Project Name] — Architecture Design Document (ADD)

**Author(s):** [infer from git log or leave TBD]
**Last Updated:** [today's date]
**Status:** Living Document

---

## 1. Overview

_One to three paragraphs summarizing what this system does, why it exists, and the key value it provides. A reader should understand the purpose of the project after this section alone._

## 2. Context & Motivation

- What problem does this project solve?
- What is the background or prior art? Compare and contrast with existing/similar solutions.
- What constraints or requirements drove the design?

## 3. Scope

**In scope:**
- [Bullet list of what this document and system cover]

**Out of scope:**
- [Bullet list of what is explicitly excluded — only items a reader might reasonably expect]

## 4. Target Audience & Prerequisites

- **Primary audience:** [e.g., backend engineers, platform team, external API consumers]
- **Prerequisites:** [knowledge, tools, or access required to understand or use this system]

## 5. Architecture & High-Level Design

_Describe the system architecture. Include:_

- Major components/modules and their responsibilities
- How components interact (data flow, control flow)
- Key interfaces and boundaries
- External dependencies and integrations

_Use Mermaid diagrams (` ```mermaid `) to illustrate component relationships. Do NOT use ASCII art — always use Mermaid syntax for all visual diagrams throughout the document (flowcharts, sequence diagrams, ER diagrams, etc.)._

## 6. Detailed Design

### 6.1 [Component/Module A]

- Purpose and responsibilities
- Key data structures or models
- Important algorithms or logic
- API surface (if applicable)

### 6.2 [Component/Module B]

_(Repeat for each major component. Use as many subsections as needed.)_

### 6.3 Data Model

- Core entities and their relationships
- Storage layer (database, file system, in-memory)
- Schema or data format details

### 6.4 API Design _(if applicable)_

- Endpoint overview or CLI interface
- Request/response formats
- Authentication and authorization

## 7. Trade-offs & Alternatives Considered

| Decision | Chosen Approach | Alternatives Considered | Rationale |
|----------|----------------|------------------------|-----------|
| [e.g., storage engine] | [chosen] | [alt 1, alt 2] | [why chosen wins] |

_For each significant design decision, explain what was chosen, what was rejected, and why._

## 8. Cross-Cutting Concerns

- **Error handling:** How errors propagate and are reported
- **Logging & observability:** What is logged, metrics, tracing
- **Security:** Authentication, authorization, input validation, secrets management
- **Performance:** Known bottlenecks, optimization strategies, scaling approach
- **Testing strategy:** Unit, integration, e2e — what exists and what is recommended

## 9. Known Limitations & Future Work

- Current limitations or known issues
- Planned improvements or features
- Technical debt worth tracking

## 10. References

- Links to related documents, RFCs, external specs
- Relevant ADRs or prior design docs
```

---

### Writing Style Guidelines (Google Technical Writing)

Follow these principles throughout the document:

- **State scope early.** The overview and scope sections must clearly set expectations about what the document covers and does not cover.
- **Identify the audience explicitly.** Declare who should read this and what they need to know beforehand.
- **Start strong.** The overview must answer the reader's essential questions immediately. Spend extra effort making the first section compelling — most readers won't go past it if it's weak.
- **Compare and contrast.** When introducing design choices, relate them to familiar technologies or patterns the audience already knows.
- **Use active voice.** Write "the server validates the token" not "the token is validated by the server."
- **Keep paragraphs focused.** Each paragraph should have a single theme. Open with the key point, then support it.
- **Prefer lists and tables for structured information.** Use prose for narrative context, lists for enumerating items, and tables for comparing options.
- **Use precise, unambiguous language.** Define acronyms on first use. Avoid vague terms like "various," "many," or "things."
- **Write for scanning.** Use descriptive headings, short paragraphs, and visual hierarchy so readers can navigate quickly.

### Step 3: Review & Polish

After drafting, review the document for:

1. **Completeness:** Does every section have substantive content derived from the actual codebase?
2. **Accuracy:** Do descriptions match what the code actually does (not what it aspires to do)?
3. **Clarity:** Could a new team member understand the system from this document?
4. **Navigation:** Can a reader jump to any section and get value without reading everything before it?

## Arguments

$ARGUMENTS — optional: path to write the output file (defaults to `DESIGN_DOC.md` in repo root), or specific focus area (e.g., "focus on the API layer").
