### Tags for Collection. (Tag.url is not used)
<pre>

{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {
        "type": "integer"
      },
      "Tag": {
        "type": "object",
        "properties": {
          "getContentObject": {
            "type": "object",
            "properties": {
              "id": {
                "type": "integer"
              },
              "name": {
                "type": "string"
              },
              "url": {
                "type": "string"
              }
            },
            "required": [
              "id",
              "name",
              "url"
            ]
          },
          "id": {
            "type": "integer"
          },
          "name": {
            "type": "string"
          },
          "url": {
            "type": "string"
          },
          "createdAt": {
            "type": "string"
          },
          "updatedAt": {
            "type": "string"
          }
        },
        "required": [
          "getContentObject",
          "id",
          "name",
          "url",
          "createdAt",
          "updatedAt"
        ]
      }
    },
    "required": [
      "id",
      "Tag"
    ]
  }
}

</pre>
