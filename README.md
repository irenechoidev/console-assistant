# Console Assistant

A collection of AI-powered console agents built in Java. Each module connects to a different AI provider (currently Gemini), but all share the same architecture: a conversational loop with function-calling tools.

```
you type → model thinks → calls a tool → result goes back → final answer
```

---

## Modules

| Module | Provider | Model |
|---|---|---|
| [`gemini-console-assistant`](gemini-console-assistant/) | Google Gemini | gemini-3.1-flash-lite |

---

## Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Build | Maven 3.9+ (multi-module) |
| AI SDK | [Google Gen AI Java SDK](https://github.com/googleapis/java-genai) 1.5.0 |
| Testing | JUnit Jupiter 5.11 |

---

## Prerequisites

- **Java 21+** — `java -version` should report `21` or higher
- **Maven 3.9+** — `mvn -version`
- **A Gemini API key** — get one at [aistudio.google.com](https://aistudio.google.com/)

---

## Setup

```bash
# 1. Clone
git clone https://github.com/your-username/console-assistant.git
cd console-assistant

# 2. Set your API key (add to ~/.zshrc or ~/.bashrc to persist)
export GEMINI_API_KEY=your_key_here

# 3. Build everything
mvn compile
```

---

## Running

```bash
# Run the Gemini assistant
cd gemini-console-assistant
mvn -q compile exec:java
```

Or from the repo root:

```bash
mvn -q -pl gemini-console-assistant compile exec:java
```

Type `exit` to quit.

---

## Testing

```bash
# Run all tests from the repo root
mvn test

# Run tests for a specific module
mvn -pl gemini-console-assistant test
```

---

## Project Structure

```
console-assistant/
├── pom.xml                          # Parent POM (Java 21, shared deps)
├── gemini-console-assistant/
│   ├── pom.xml
│   └── src/
│       └── main/java/com/example/assistant/
│           ├── ConsoleAssistant.java  # Entry point + agent loop
│           ├── Tools.java             # Tool definitions + dispatch
│           └── Calculator.java        # Safe math expression parser
```

---

## Adding a New Module

1. Create a new directory (e.g., `openai-console-assistant/`)
2. Add a `pom.xml` referencing the parent POM
3. Register the module in the root `pom.xml` `<modules>` block
4. Implement the same three-class pattern: entry point, tools, any supporting classes

See [`AGENTS.md`](AGENTS.md) for conventions and patterns used across all modules.