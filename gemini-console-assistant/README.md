# Gemini Console Assistant

A console agent powered by the Gemini API. The model decides when and how to use its six tools — you just type.

```
you type → model thinks → calls a tool → result goes back → final answer
```

---

## Prerequisites

- Java 21+
- Maven 3.9+
- A Gemini API key — get one at [aistudio.google.com](https://aistudio.google.com/)

---

## Setup & Run

```bash
# Set your API key
export GEMINI_API_KEY=your_key_here

# From the repo root
mvn -q -pl gemini-console-assistant compile exec:java

# Or from inside this directory
mvn -q compile exec:java
```

Type `exit` to quit.

---

## Tools

| Tool | What it does | Example prompt |
|---|---|---|
| `get_current_time` | Current date and time in any timezone | "What time is it in Seoul?" |
| `calculate` | Evaluate any math expression | "What is 17.5% of 2340?" |
| `days_until` | Days from today until a date | "How many days until Christmas?" |
| `days_between` | Days between two dates | "How many days between Christmas and New Year?" |
| `convert_units` | Length, weight, temperature | "Convert 180cm to feet" |
| `convert_currency` | Between 8 currencies (fixed rates) | "Convert 100 USD to KRW" |

---

## Things to Try

| Ask | What to watch |
|---|---|
| `Hello!` | No tool used — model answers directly |
| `What time is it in Seoul?` | Single tool call |
| `What is 17.5% of 2340?` | Uses `calculate` instead of guessing |
| `How many days until Christmas?` | Uses `days_until` for an exact answer |
| `Convert 100 USD to KRW` | Uses `convert_currency` |
| `What time is it on Mars?` | Tool fails — model reads the error and explains |
| `And in New York?` (after a time question) | Model uses conversation history |

---

## How It Works

Read the source in this order:

1. **`Tools.java`** — each tool has a *definition* (name, description, JSON schema) the model sees, and a *Java method* that runs locally. The model never executes code; it only requests calls.
2. **`ConsoleAssistant.runAgentLoop`** — the loop:
   1. Send full history + tools to the model
   2. Save the model reply into history
   3. If no function calls in the response → return the text answer
   4. Otherwise run every requested tool
   5. Send all results back as a user message → repeat
3. **`Calculator.java`** — a safe recursive-descent parser. Used instead of a script engine because tool input is untrusted and must never run as arbitrary code.

Safety: `MAX_TOOL_ROUNDS` hard cap, input validation on every tool, errors returned to the model rather than crashing, unknown tool names rejected.

---

## Running Tests

```bash
mvn test
```

Tests cover all tools directly — no network, no API key required.