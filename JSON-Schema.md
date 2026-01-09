# Abstracts
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": {
    "type": "object",
    "description": "A track containing papers",
    "additionalProperties": {
      "type": "object",
      "description": "Paper entry identified by a unique BibTeX key (e.g., DBLP ID)",
      "properties": {
        "pid": {
          "type": "string",
          "description": "Participant identifier"
        },
        "abstract": {
          "type": "string",
          "description": "Abstract text"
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
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "description": "Mapping of participant IDs to participant metadata",
  "additionalProperties": {
    "type": "object",
    "properties": {
      "pid": {
        "type": "string",
        "description": "Participant identifier"
      },
      "organization": {
        "type": "string",
        "description": "Affiliated organization"
      },
      "name": {
        "type": "string",
        "description": "Primary contact or participant name"
      },
      "trec": {
        "type": "string",
        "description": "TREC edition identifier"
      },
      "year": {
        "type": "integer",
        "description": "Year of participation"
      }
    },
    "required": [
      "pid",
      "organization",
      "name",
      "trec",
      "year"
    ],
    "additionalProperties": false
  }
}
```

# Publications
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "description": "Collection of TREC papers grouped by section or track",
  "additionalProperties": {
    "type": "object",
    "description": "Track",
    "additionalProperties": {
      "type": "object",
      "description": "Bibliographic record for a paper",
      "properties": {
        "pid": {
          "type": "string",
          "description": "Participant identifier"
        },
        "abstract": {
          "type": "string",
          "description": "Paper abstract"
        },
        "key": {
          "type": "string",
          "description": "Unique bibliographic key (e.g., DBLP identifier)"
        },
        "url": {
          "type": "string",
          "format": "uri",
          "description": "URL to the paper"
        },
        "biburl": {
          "type": "string",
          "format": "uri",
          "description": "URL to the BibTeX record"
        },
        "doi": {
          "type": "string",
          "description": "Digital Object Identifier"
        },
        "title": {
          "type": "string",
          "description": "Paper title"
        },
        "author": {
          "type": "string",
          "description": "Comma-separated list of authors"
        },
        "bibtex": {
          "type": "string",
          "description": "Raw BibTeX entry"
        }
      },
      "required": [
        "pid",
        "abstract",
        "key",
        "url",
        "biburl",
        "doi",
        "title",
        "author",
        "bibtex"
      ],
      "additionalProperties": false
    }
  }
}
```

# Results
```
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "description": "TREC evaluation results grouped by track",
  "additionalProperties": {
    "type": "object",
    "description": "Track",
    "additionalProperties": {
      "type": "object",
      "description": "Run identifier",
      "properties": {
        "trec_eval": {
          "type": "object",
          "description": "trec_eval evaluation output",
          "properties": {
            "all": {
              "type": "object",
              "description": "Aggregate evaluation metrics over all topics",
              "properties": {
                "P_10": {
                  "type": "string",
                  "description": "Precision at 10"
                },
                "P_100": {
                  "type": "string",
                  "description": "Precision at 100"
                },
                "P_1000": {
                  "type": "string",
                  "description": "Precision at 1000"
                },
                "Rprec": {
                  "type": "string",
                  "description": "R-precision"
                },
                "map": {
                  "type": "string",
                  "description": "Mean Average Precision"
                },
                "summary": {
                  "type": "string",
                  "description": "Raw trec_eval summary output"
                }
              },
              "required": [
                "P_10",
                "P_100",
                "P_1000",
                "Rprec",
                "map",
                "summary"
              ],
              "additionalProperties": false
            }
          },
          "required": ["all"],
          "additionalProperties": false
        }
      },
      "required": ["trec_eval"],
      "additionalProperties": false
    }
  }
}
```
> [!NOTE]
> Please note that this schema is more like an example, the actual measures may differ depending on the track.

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