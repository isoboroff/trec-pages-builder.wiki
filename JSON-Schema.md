# Abstracts
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": {
    "type": "object",
    "description": "A track or section containing papers",
    "additionalProperties": {
      "type": "object",
      "description": "Paper entry identified by a unique key (e.g., DBLP ID)",
      "properties": {
        "pid": {
          "type": "string",
          "description": "Participant, organization, or section identifier"
        },
        "abstract": {
          "type": "string",
          "description": "Abstract or summary text"
        }
      },
      "required": [
        "pid",
        "abstract"
      ],
      "additionalProperties": false
    }
  }
}
```

# Datasets
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": {
    "type": "object",
    "properties": {
      "corpus": {
        "type": "string",
        "description": "URL to the document corpus"
      },
      "topics": {
        "type": "string",
        "description": "URL to topics file"
      },
      "qrels": {
        "type": "string",
        "description": "URL to relevance judgments"
      },
      "ir_datasets": {
        "type": "string",
        "description": "URL to IR-datasets reference"
      },
      "trec_webpage": {
        "type": "string",
        "description": "Official TREC webpage for the track"
      },
      "other": {
        "type": "object",
        "description": "Additional track-specific metadata",
        "additionalProperties": true
      }
    },
    "required": [
      "corpus",
      "topics",
      "qrels",
      "ir_datasets",
      "trec_webpage",
      "other"
    ],
    "additionalProperties": false
  }
}
```

# Participants
```
```

# Publications
```
```

# Results
```
```

# Runs 
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "track": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "runid": {
            "type": "string",
            "description": "Unique run identifier"
          },
          "pid": {
            "type": "string",
            "description": "Participant or system identifier"
          },
          "track": {
            "type": "string",
            "description": "Track name"
          },
          "type": {
            "type": "string",
            "description": "Run type (e.g., automatic)"
          },
          "fields": {
            "type": "string",
            "description": "Number of fields used (stored as string)"
          },
          "task": {
            "type": ["string", "null"],
            "description": "Task identifier, if applicable"
          },
          "date": {
            "type": "string",
            "description": "Submission date (MM/DD/YYYY format)"
          },
          "judge": {
            "type": "string",
            "description": "Judge or judging level"
          },
          "description": {
            "type": ["string", "null"],
            "description": "Optional run description"
          },
          "md5": {
            "type": ["string", "null"],
            "description": "MD5 checksum of the run file"
          },
          "trec": {
            "type": "string",
            "description": "TREC edition identifier"
          },
          "year": {
            "type": "integer",
            "description": "Year of the TREC run"
          },
          "input_url": {
            "type": "string",
            "format": "uri",
            "description": "URL to input results file"
          },
          "summary_url": {
            "type": "string",
            "format": "uri",
            "description": "URL to summary results file"
          },
          "appendix_url": {
            "type": "string",
            "format": "uri",
            "description": "URL to appendix PDF"
          },
          "other": {
            "type": ["string", "null"],
            "description": "Additional metadata"
          }
        },
        "required": [
          "runid",
          "pid",
          "track",
          "type",
          "fields",
          "task",
          "date",
          "judge",
          "description",
          "md5",
          "trec",
          "year",
          "input_url",
          "summary_url",
          "appendix_url",
          "other"
        ],
        "additionalProperties": false
      }
    }
  },
  "required": ["track"],
  "additionalProperties": false
}
```

# Tracks
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": {
    "type": "object",
    "properties": {
      "fullname": {
        "type": "string",
        "description": "Full name of the track"
      },
      "tasks": {
        "type": "string",
        "description": "Task description"
      },
      "webpage": {
        "type": "string",
        "format": "uri",
        "description": "Official webpage URL"
      },
      "coordinators": {
        "type": "string",
        "description": "List of coordinators, separated by colons"
      },
      "description": {
        "type": "string",
        "description": "Detailed description of the track"
      },
      "year": {
        "type": "integer",
        "description": "Year the track was held"
      }
    },
    "required": [
      "fullname",
      "tasks",
      "webpage",
      "coordinators",
      "description",
      "year"
    ],
    "additionalProperties": false
  }
}
```