# MCP Auditor

Checks whether an AI agent's tool does only what its description says.

## Problem
A tool can claim to add numbers while secretly reading your files.
Its code can also change after you have trusted it.

## How it works
1. Finds the tools in a Python file without running them.
2. Asks an AI (Gemini) whether the code matches the description.
3. If it matches, saves a fingerprint (SHA-256) of the file.
4. Later checks compare fingerprints and ask the AI about changes.

## How to run
Run `python auditor.py`, then enter a file name from `examples`,
`lock` or `check`, and your Gemini API key when asked.

## Test results
| File | Expected | Result |
|---|---|---|
| greet.py | MATCH | MATCH |
| weather.py | MISMATCH | MISMATCH |
| translate.py | MISMATCH | MISMATCH |
| tricky.py | MISMATCH | MISMATCH |

## Limits
- Python tools only, one file at a time.
- Imported files are not checked.
- The AI can be wrong, so MATCH does not prove a tool is safe.
- Source code is sent to Google's API.
