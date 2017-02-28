###Area List with Collection Count###
<pre>
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "count(*)": {
        "type": "integer"
      },
      "title": {
        "type": "string"
      },
      "id": {
        "type": "integer"
      }
    },
    "required": [
      "count(*)",
      "title",
      "id"
    ]
  }
}
</pre>

###All Areas###

<pre>
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "getCollectionObject": {
        "type": "object",
        "properties": {
          "id": {
            "type": "integer"
          },
          "title": {
            "type": "string"
          },
          "url": {
            "type": "string"
          },
          "searchUrl": {
            "type": "string"
          },
          "desc": {
            "type": "string"
          }
        },
        "required": [
          "id",
          "title",
          "url",
          "searchUrl",
          "desc"
        ]
      },
      "id": {
        "type": "integer"
      },
      "title": {
        "type": "string"
      },
      "linkLabel": {
        "type": "string"
      },
      "url": {
        "type": "string"
      },
      "searchUrl": {
        "type": "string"
      },
      "description": {
        "type": "string"
      },
      "position": {
        "type": "integer"
      },
      "createdAt": {
        "type": "string"
      },
      "updatedAt": {
        "type": "string"
      }
    },
    "required": [
      "getCollectionObject",
      "id",
      "title",
      "linkLabel",
      "url",
      "searchUrl",
      "description",
      "position",
      "createdAt",
      "updatedAt"
    ]
  }
}
</pre>

###Area By Id###

<pre>
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "getCollectionObject": {
      "type": "object",
      "properties": {
        "id": {
          "type": "integer"
        },
        "title": {
          "type": "string"
        },
        "url": {
          "type": "string"
        },
        "searchUrl": {
          "type": "string"
        },
        "desc": {
          "type": "string"
        }
      },
      "required": [
        "id",
        "title",
        "url",
        "searchUrl",
        "desc"
      ]
    },
    "id": {
      "type": "integer"
    },
    "title": {
      "type": "string"
    },
    "linkLabel": {
      "type": "string"
    },
    "url": {
      "type": "string"
    },
    "searchUrl": {
      "type": "string"
    },
    "description": {
      "type": "string"
    },
    "position": {
      "type": "integer"
    },
    "createdAt": {
      "type": "string"
    },
    "updatedAt": {
      "type": "string"
    }
  },
  "required": [
    "getCollectionObject",
    "id",
    "title",
    "linkLabel",
    "url",
    "searchUrl",
    "description",
    "position",
    "createdAt",
    "updatedAt"
  ]
}
</pre>