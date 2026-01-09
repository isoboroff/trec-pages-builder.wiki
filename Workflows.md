# Workflow starting from the TREC table flat files
```mermaid
---
theme: forest
---

flowchart LR
    A@{ shape: lean-r, label: "trec/" } -->|create_db.py| B[(**SQLite database** <br> trec.sqlite)]
    B -->|build.ipynb| C@{ shape: docs, label: "**Markdown files**"}
    C -->|mkdocs| D@{ shape: docs, label: "**HTML files**"}
```
