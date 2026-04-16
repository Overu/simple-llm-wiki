# AGENTS.md - LLM Wiki AI Instructions

This file provides context and instructions for AI coding and knowledge agents (Gemini, Claude, Cursor, etc.) working on this project.

## Project Overview
**LLM Wiki** is an AI-native knowledge management system. It uses an AI agent as a proactive "gardener" to maintain a structured, human-readable knowledge base in Markdown format.

## Directory Structure
- `raw/`: **Source of Truth (SoT)**. Immutable materials (PDFs, articles, notes). AI reads from here.
- `wiki/`: **Synthesized Knowledge Layer**. AI-owned and mutable.
    - `wiki/concepts/`: Definitions and deep dives into specific ideas.
    - `wiki/entities/`: Profiles of people, organizations, or tools.
    - `wiki/sources/`: Summaries and metadata for items in `raw/`.
    - `wiki/index.md`: The central entry point and map of the wiki.
    - `wiki/log.md`: Audit trail of AI operations.
- `outputs/`: Temporary reports or exported summaries.

## Standards & Conventions
- **File Naming**: Use `kebab-case.md` for all files.
- **Markdown Templates**: Every wiki page MUST start with YAML frontmatter:
  ```yaml
  ---
  title: "Page Title"
  type: concept | entity | source
  sources: ["[[link-to-raw]]", "[[other-page]]"]
  confidence: 1-5 (Integer)
  last_updated: YYYY-MM-DD
  ---
  ```
- **Links**: Use standard WikiLinks `[[page-name]]` for cross-references.

## Operational Workflows

### 1. Ingest
**Goal**: Process new files in `raw/` and integrate them into the `wiki/`.
- Identify unprocessed files in `raw/` by checking `wiki/log.md`.
- Create a source summary in `wiki/sources/`.
- Extract and update relevant pages in `wiki/concepts/` or `wiki/entities/`.
- Update `wiki/index.md` and log the completion.

### 2. Query
**Goal**: Answer complex questions using the wiki as a stateful knowledge base.
- Start by checking `wiki/index.md` for relevant entry points.
- Synthesize information from multiple wiki pages.
- Provide citations back to the original `raw/` files or `wiki/sources/`.

### 3. Lint
**Goal**: Maintain knowledge health.
- Check for broken WikiLinks or orphaned pages.
- Identify logical contradictions between interrelated concepts.
- Suggest new connections or gaps in the "raw" data.

## Environment & Tools
- **CLI**: Gemini CLI is used for primary maintenance tasks.
- **Frontend**: The repository is designed to be viewed in **Obsidian** for graph visualization.
- **Compatibility**: This `AGENTS.md` follows the standard at https://agents.md/.
