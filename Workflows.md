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
> [!NOTE]
> Please note that this workflow cannot be run with the resources in this repository. Instead, the workflow below describes the pipeline.

# Workflow based on JSON-formatted metadata

```mermaid
---
theme: forest
---

flowchart LR
	A@{ shape: docs, label: "**Input files** <br> in ./resources/input/"}	
    A -->|metadata_to_json.py| B@{ shape: docs, label: "**JSON files** <br> in ./metadata/"}
    B -->|build_all_conferences.py <br> or <br> build_single_conference.py| C@{ shape: docs, label: "**Markdown files** <br> in ./browser/"}
	B -->|create_db_from_json.py| D[(**SQLite database** <br> trec.sqlite)]
    C -->|mkdocs build| E@{ shape: docs, label: "**HTML files** <br> in ./browser/"}
```
