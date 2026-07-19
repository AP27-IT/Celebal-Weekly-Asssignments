# 🧠 Single-Agent Smart Assistant

A simple AI agent that understands a user query, routes it to the right tool, and returns a structured JSON response.

## What It Does
- **Calculator** — handles math queries (e.g. `"Calculate 20 + 5"`)
- **Keyword Extractor** — pulls keywords from text (e.g. `"Extract keywords from ..."`)
- **Word Counter** (bonus) — counts words/characters (e.g. `"word count of ..."`)
- **General Response** — anything else gets a helpful fallback reply

## Output Format
\```json
{
  "type": "calculation / keywords / word_count / general / error",
  "result": ...
}
\```

## How to Run
1. Open `week8_Arpit Podia.ipynb` in Jupyter or Google Colab.
2. Run all cells in order.
3. Try the test cases, or use the interactive cell at the end to type your own queries (type `exit` to stop).

## Notes
- Includes basic error handling (empty queries, invalid math, etc.)
- Logs each step (info/warning/error) using Python's `logging` module
- Calculator input is sanitized to only allow safe math characters
