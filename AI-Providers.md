# AI Providers

`gitai` supports multiple AI backends. You can switch between them using the `--provider` flag or the `ai.provider` configuration setting.

## OpenAI (GPT)

Uses OpenAI's GPT models (default: `gpt-3.5-turbo`) to generate commit messages.

*   **Provider ID**: `gpt`
*   **Required Config**: API Key

### Setup

1.  Get an API key from [OpenAI Platform](https://platform.openai.com/).
2.  Set it via environment variable (recommended):
    ```sh
    export GITAI_AI_API_KEY="sk-..."
    # or legacy
    export OPENAI_API_KEY="sk-..."
    ```
3.  Run:
    ```sh
    gitai suggest --provider=gpt
    ```

## Google Gemini

Uses Google's Gemini models (via `google.golang.org/genai`).

*   **Provider ID**: `gemini`
*   **Required Config**: API Key

### Setup

1.  Get an API key from [Google AI Studio](https://aistudio.google.com/).
2.  Set it via environment variable:
    ```sh
    export GITAI_AI_API_KEY="AIza..."
    # or legacy
    export GEMINI_API_KEY="AIza..."
    ```
3.  Run:
    ```sh
    gitai suggest --provider=gemini
    ```

## Ollama (Local)

Runs completely locally using Ollama. This is the most private option as no code leaves your machine.

*   **Provider ID**: `ollama`
*   **Required Config**: Path to Ollama binary (usually auto-detected if in PATH).
*   **Model**: Uses `llama3.1:8b` by default.

### Setup

1.  [Install Ollama](https://ollama.com/).
2.  Pull the model:
    ```sh
    ollama pull llama3.1:8b
    ```
3.  (Optional) Set path if not in standard location:
    ```yaml
    ollama:
      path: "/path/to/ollama"
    ```
4.  Run:
    ```sh
    gitai suggest --provider=ollama
    ```

## Gemini CLI Wrapper

Uses an external `gemini-cli` wrapper tool if you prefer delegating the actual call to another binary.

*   **Provider ID**: `geminicli`

### Setup

1.  Ensure the wrapper is installed and available in your PATH.
2.  Run:
    ```sh
    gitai suggest --provider=geminicli
    ```

## Fine-Tuning Generation

You can adjust how the AI generates messages:

*   **Temperature** (`--temperature`, default `0.7`): Controls "creativity". Lower values (e.g., `0.2`) make output more deterministic and focused. Higher values (e.g., `0.9`) make it more varied.
*   **Max Tokens** (`--max_tokens`, default `256`): Limits the length of the generated message.
