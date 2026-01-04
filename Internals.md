# Internals

This page explains how `gitai` works under the hood, from the TUI interaction to the AI generation and security layers.

## Architecture Overview

`gitai` is built using a modular architecture that separates the user interface, domain logic, and external service integrations.

### Key Packages (`internal/`)

-   **`internal/tui/suggest`**: Manages the interactive terminal UI using the [Bubble Tea](https://github.com/charmbracelet/bubbletea) framework.
-   **`internal/ai`**: Orchestrates the prompt construction and interacts with AI backends via the `CommitMessageGenerator` interface.
-   **`internal/ai/provider`**: Implementation of specific AI adapters (OpenAI, Gemini, Ollama).
-   **`internal/git`**: Interacts with the repository using the [go-git](https://github.com/go-git/go-git) library to extract diffs, status, and metadata without requiring an external `git` binary.
-   **`internal/security`**: Implements the local keyword scanner that inspects diffs before they are processed.
-   **`internal/cleaner`**: Sanitizes and formats the raw text returned by AI providers.

## The Generation Flow

When you run `gitai suggest`, the following sequence occurs:

1.  **File Selection**: `gitai` queries the repository status using `go-git`. The user selects which files to include in the commit via the TUI.
2.  **Hint Input**: The user can provide an optional "hint" (e.g., "This fix handles null pointers").
3.  **Hint Processing**:
    -   If the hint contains a Jira URL (e.g., `jira.com/browse/PROJ-123`) or a GitHub issue link, the `HintProcessor` extracts the ID.
    -   This ID is automatically prepended to the AI prompt to ensure the generated message includes the ticket reference.
4.  **Release Detection**: `gitai` scans the diff for version updates in known manifest files (e.g., `VERSION`, `package.json`, `Cargo.toml`, `go.mod`). It explicitly ignores test files to avoid false positives. If a version bump is found (e.g., `0.4.0 -> 0.5.0`), it's injected into the prompt with an instruction to use the `chore(release)` format.
5.  **Security Scan**: A unified diff of the selected files is generated. The `security` package scans this diff for blocked keywords (passwords, keys). If a match is found, the flow is aborted.
6.  **Prompt Assembly**: `gitai` combines the system prompt (stored in `system_prompt.md`), the git diff, the git status, the processed hint, and any detected version info into a single payload.
7.  **AI Request**: The payload is sent to the configured `AIProvider`.
8.  **Cleaning & Output**: The AI response is sanitized (removing markdown code fences, trailing periods, etc.) and displayed in the TUI for review.

## Prompt Engineering

The core intelligence of `gitai` resides in `internal/ai/system_prompt.md`. This prompt instructs the AI to:
-   Follow **Conventional Commits** format.
-   Be concise and professional.
-   Categorize changes correctly (feat, fix, refactor, etc.).
-   Focus on the *why* and *what*, not just the code changes.

## Design Principles

-   **SOLID Compliance**: We use interfaces for AI providers and generators, making the codebase easy to extend and mock for testing.
-   **Configuration via Viper**: All internal parameters (temperature, max tokens, sensitive keywords) are exposed through a unified configuration layer.
-   **Local First**: Sensitive operations (scanning, local AI via Ollama) are prioritized to ensure developer privacy.
