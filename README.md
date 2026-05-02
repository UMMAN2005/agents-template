# Agents Template - Agent Package Manager (APM) Project

Welcome to the **Agents Template** workspace. This repository is a golden template for quickly starting with AI agents, custom commands, and modular skills for **Claude Code** and the **Gemini CLI**.

## 🚀 Overview

This project leverages the **Agent Package Manager (APM)** to create a highly extensible AI development environment. It serves as a foundational blueprint for integrating the **Everything Claude Code (ECC)** ecosystem into any new project.

### Key Features
- **Multi-Platform Support:** Unified management of capabilities for both Claude and Gemini.
- **Agent Orchestration:** A wide array of specialized agent personas (Architects, Reviewers, etc.).
- **Modular Skills:** 100+ plug-and-play skills covering testing, security, UI design, and more.
- **Custom Commands:** Powerful CLI commands to automate complex workflows.
- **Automated Hooks:** Smart triggers for quality gates, continuous learning, and context management.

---

## 📁 Project Structure

The workspace is organized into several key directories:

- **`.claude/`**: Core configuration for Claude Code.
    - `agents/`: Markdown-based agent definitions.
    - `commands/`: Custom Claude commands.
    - `skills/`: Claude-compatible skills.
    - `settings.json`: Global settings and automation hooks.
- **`.gemini/`**: Resources for the Gemini CLI.
    - `skills/`: The primary library of specialized skills.
    - `commands/`: TOML-based command definitions.
- **`.github/`**: Shared resources for GitHub-specific workflows.
- **`apm_modules/`**: Dependencies installed via APM.
- **`apm.yml`**: The project's manifest defining dependencies and metadata.

---

## 🛠️ Getting Started

### Prerequisites
- [Claude Code](https://docs.anthropic.com/claude/docs/claude-code) installed.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) (if using Gemini features).
- [APM (Agent Package Manager)](https://github.com/affaan-m/apm) for dependency management.

### Installation
Clone the repository and install dependencies:
```bash
apm install
```

---

## 🧩 Adding Capabilities

### Adding an Agent
Create a new `.md` file in `.claude/agents/`. Define the agent's persona, instructions, and tools.

### Adding a Skill
Skills are modular directories. To add one, create a new folder in `.gemini/skills/` containing a `SKILL.md` (instructions) and optional supporting files.

### Adding a Command
- **For Claude:** Add a new command file in `.claude/commands/`.
- **For Gemini:** Add a TOML file in `.gemini/commands/`.

---

## 📦 Dependencies

This project relies on the following key packages:
- `affaan-m/everything-claude-code`: The core framework for agents and skills.
- `anthropics/skills`: Official Anthropic-designed skills.
- `obra/superpowers`: Advanced utility skills and patterns.

---
## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
*Maintained by Umman Mammadov*

