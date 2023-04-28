# JSON Schemas for all the data types

## GET /api/location

All Locations:

```
{
    "$schema": "http://json-schema.org/draft-06/schema#",
    "type": "array",
    "items": {
        "$ref": "#/definitions/locationslist"
    },
    "definitions": {
        "locationslist": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
                "id": {
                    "type": "integer"
                },
                "name": {
                    "type": "string"
                },
                "rooms": {
                    "type": "array",
                    "items": {
                        "$ref": "#/definitions/Room"
                    }
                }
            },
            "required": [
                "id",
                "name",
                "rooms"
            ],
            "title": "Welcome3Element"
        },
        "Room": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
                "id": {
                    "type": "integer"
                },
                "name": {
                    "type": "string"
                },
                "description": {
                    "type": "string"
                }
            },
            "required": [
                "description",
                "id",
                "name"
            ],
            "title": "Room"
        }
    }
}
```
