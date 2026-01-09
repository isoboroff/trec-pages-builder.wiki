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
        "description": "Task description (may be empty)"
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