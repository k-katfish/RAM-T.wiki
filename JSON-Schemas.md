# JSON Schemas for all the data types

## GET /api/location

All Locations:

```
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "array",
  "items": [
    {
      "type": "object",
      "properties": {
        "name": {
          "type": "string"
        },
        "id": {
          "type": "integer"
        },
        "address": {
          "type": "string"
        },
        "rooms": {
          "type": "array",
          "items": [
            {
              "type": "integer"
            }
          ]
        }
      },
      "required": [
        "name",
        "id",
        "address",
        "rooms"
      ]
    }
  ]
}
```
