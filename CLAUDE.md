# CLAUDE.md

Context for Claude Code sessions in this repo.

---

## Project at a Glance

Multi-module Maven project. Each module is a self-contained console agent for one AI provider. Currently one module: `gemini-console-assistant`.

**Entry point:** `ConsoleAssistant.java` — reads stdin, maintains conversation history, runs the agent loop.  
**Tools:** `Tools.java` — function declarations sent to the model + Java implementations run locally.  
**Calculator:** `Calculator.java` — recursive-descent parser so user math input never executes as code.

---

## Build & Run Commands

```bash
# Compile everything
mvn compile

# Run the Gemini assistant
mvn -q -pl gemini-console-assistant compile exec:java

# Run all tests
mvn test
```

`GEMINI_API_KEY` must be set in the environment before running.

---

## Adding a Tool

All tool work lives in `Tools.java`:

1. Add a `public static final FunctionDeclaration YOUR_TOOL` with name, description, and JSON schema.
2. Add it to the `Tool.builder()` list in `ALL`.
3. Add a `case "your_tool" -> yourTool(input);` branch in `execute()`.
4. Implement the private method — throw `IllegalArgumentException` for bad input.
5. Add a test in `ToolsTest.java`.

---

## Conventions

- No external libraries for logic — only the Google Gen AI SDK as a dependency.
- Tools throw `IllegalArgumentException`, never return error strings. The agent loop catches it and sends the message back to the model.
- History is append-only. The only exception: on a top-level API error the last user message is removed to avoid a dangling turn.
- `MAX_TOOL_ROUNDS = 10` is a hard safety cap. Don't raise it without a reason.
- Java 21 features are encouraged: text blocks, switch expressions, pattern matching, records.
- No comments that describe what the code does — only for non-obvious constraints or workarounds.

---

## Testing

`ToolsTest.java` tests `Tools.execute()` directly — no mocking, no network calls. Keep it that way.  
Never write tests that hit the Gemini API.

---

## What to Avoid

- No scripting engine (`javax.script`, Groovy, etc.) for math — `Calculator.java` exists for this reason.
- Never store the API key in a file — environment only.
- No Spring, Quarkus, or any framework — intentionally framework-free.
- No new dependency just to avoid a small utility method.