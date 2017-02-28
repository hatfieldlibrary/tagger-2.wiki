# API Endpoints

---

## Areas ##

Area list with collection counts.

_Method:_ **GET**

_Params:_ no parameters

_Route:_ **/rest/area/collections**

_Controller:_ **listAreasWithCount**

---

Retrieve list of areas.

_Method:_ **GET**

_Params:_ no parameters

_Route:_ **/rest/areas**

_Controller:_ **list**

---

Retrieve area by Id.

_Method:_ **GET**

_Params:_ id -- the area id

_Route:_ **/rest/area/byId/:id**

_Controller:_ **byId**

##Subjects##

Retrieve list of subjects in an area.

_Method:_ **GET**

_Params:_ **id** -- the area id

_Route:_ **/rest/subjects/byArea/:id**

_Controller:_ **subjectsByArea**


## Collections##

Retrieve the tags associated with a single collection.

_Method:_ **GET**

_Params:_ **collid** -- The collection ID.

_Route:_ **/rest/collection/tags/:collId**

_Controller:_ **tagsForCollection**

---

**typesForCollection** 

Retrieves the types associated with a single collection.

_Method:_ **GET**

_Params:_ **collid** -- The collection ID.

_Route:_ **/rest/collection/types/:collId**

---

**allCollections**

Retrieves a list of all collections.

_Method:_ **GET**

_Route:_ **/rest/collections/all**

---

**collectionById**

Retrieves single collection information.

_Params:_ **id** -- The collection ID.

_Method:_ **GET**

_Route:_ **/rest/collection/info/byId/:id**

---

**collectionsByArea**

Retrieves list of collections by area ID.

_Params:_ **id** -- The area ID.

_Method:_ **GET**

_Route:_ **/rest/collection/byArea/:id**

---

**collectionsBySubject**

Retrieves a list of collections by subject and area IDs.

_Params:_ **areaId** -- The area ID.  
        **id** -- The subject ID.

_Method:_ **GET**

_Route:_ **/rest/collection/bySubject/:id/area/:areaId**

---

**allCollectionsByCategory**

Retrieves a list of collections by category.

_Params:_ **id** -- The category ID.

_Method:_ **GET**

_Route:_ **/rest/collection/byCategory/:id**

---

**allCollectionsBySubject**

Retrieves collections by subject (from all areas)

_Params:_ **id** -- The subject ID.

_Method:_ **GET**

_Route:_ **/rest/collection/bySubject/:id**

---

**subjectsByArea**

Retrieves a list of subjects by area.

_Params:_ **id** -- The area ID.

_Method:_ **GET**

_Route:_ **/rest/subjects/byArea/:id** 

---

**browseList** (deprecated)

Returns a JSON list of objects retrieved from the eXist database host.

_Params:_ **collection** -- The collection name.

_Method:_ **GET**

_Route:_ **/rest/getBrowseList/:collection**

---


