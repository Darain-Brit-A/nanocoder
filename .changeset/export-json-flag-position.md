---
"@nanocollective/nanocoder": patch
---

`/export` now accepts `--json` after the filename as well as before it, and rejects an unknown or misplaced option with the usage instead of writing a file named after it. Quote a filename that really contains an option, such as `/export "my --draft notes.md"`. Closes #2430.
