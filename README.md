# Awesome Agent Harness Notes

A collection of in-depth source code analyses of AI agent harness systems — the runtime infrastructure that turns large language models into interactive, tool-using agents.

## Why This Repo?

Modern AI coding assistants (Claude Code, Cursor, Windsurf, etc.) are not just "LLM + tools". They are full agent runtimes with sophisticated designs for prompt assembly, context window management, multi-layered memory, and tool orchestration. Most of these details are invisible to end users and poorly documented.

This repo digs into the source code of these systems and produces detailed, structured write-ups covering their internal mechanisms. The goal is to serve as a reference for:

- Researchers studying agent architectures and long-term memory systems
- Engineers building their own agent harnesses or copilot products
- Anyone curious about what actually happens between "you type a message" and "the AI responds"

## Contents

| System | Document | Language | Description |
|--------|----------|----------|-------------|
| **Claude Code** | [Deep Dive](claude-code/Claude_Code_Deep_Dive.md) ([PDF](claude-code/Claude_Code_Deep_Dive.pdf)) | Chinese | 3200+ line source code analysis covering runtime loop, prompt assembly, 5-layer memory architecture, context compression pipeline, hooks system, and more |

### Claude Code Deep Dive — Table of Contents

1. **Project Overview** — Tech stack, entry points, what Claude Code actually is
2. **Code Architecture** — Directory structure and module organization
3. **Core Runtime Loop** — From user input to model output (`query.ts` deep dive)
4. **System Prompt Assembly** — How the "worldview" is constructed for each turn
5. **Memory Module (Key Section)** — 5-layer memory architecture:
   - Layer 0: Path, scope, and feature gates
   - Layer 1: Memory behavioral rules (prompt injection)
   - Layer 2: Query-time retrieval (relevant memory recall)
   - Layer 3: Post-turn writeback (`extractMemories`, `SessionMemory`)
   - Layer 4: Offline consolidation (`AutoDream`)
   - Plus: Team Memory sync, memory size limits, ANT-only features
6. **Context Window Management** — 7-level compression pipeline, Session Memory Compact vs Full Compact, skill preservation analysis
7. **Hooks System** — Programmable lifecycle interceptors
8. **CLAUDE.md** — Project-level instruction injection mechanism
9. **Full Prompt Assembly Example** — End-to-end walkthrough of a real prompt
10. **Source File Index** — Quick reference to key files

Appendices cover feature flags, environment variables, memory file format reference, and a glossary.

## How These Notes Are Made

Each analysis is based on reading the actual source code (not documentation or blog posts). The process involves:

1. Systematic exploration of the codebase structure
2. Tracing execution paths from entry points through the runtime
3. Cross-referencing multiple files to understand how subsystems interact
4. Verifying claims against the actual implementation (with line-number citations)

## Contributing

If you've done similar deep dives into other agent harness systems (Cursor, Windsurf, Cline, Aider, OpenHands, etc.), contributions are welcome! Please open an issue or PR.
