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
                "type": "null"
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
            "type": "null"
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

### Collections in Area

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
      "title": {
        "type": "string"
      },
      "image": {
        "type": "string"
      },
      "url": {
        "type": "string"
      },
      "browseType": {
        "type": "string"
      },
      "description": {
        "type": "string"
      },
      "dates": {
        "type": "string"
      },
      "items": {
        "type": "string"
      },
      "ctype": {
        "type": "string"
      },
      "repoType": {
        "type": "string"
      },
      "restricted": {
        "type": "integer"
      },
      "published": {
        "type": "integer"
      },
      "createdAt": {
        "type": "string"
      },
      "updatedAt": {
        "type": "string"
      },
      "AreaId": {
        "type": "integer"
      },
      "CollectionId": {
        "type": "integer"
      }
    },
    "required": [
      "id",
      "title",
      "image",
      "url",
      "browseType",
      "description",
      "dates",
      "items",
      "ctype",
      "repoType",
      "restricted",
      "published",
      "createdAt",
      "updatedAt",
      "AreaId",
      "CollectionId"
    ]
  }
}
</pre>