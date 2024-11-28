This page explains every function that should be used by a User of ConnectForPowerBI


## getObject(objectName as text, langIndependentAttributes as list, langDependentAttributes as list)
This function allows you to request one type of Object from ADOIT/ADONIS just like you would by searching in ADOIT/ADONIS. Relation attributes will be resolved to IDs of the recipients. 

1. objectName — Language independent name of your object. E.g. "C_APPLICATION_COMPONENT" to request "Application Components"
2. langIndependentAttributes — A list of language independent attribute names to request with the object. E.g {"NAME", "A_DESCRIPTION"} to request the name and description attribute. You can leave the list empty ({}) to request every attribute but doing so will possibly result in extraordinary long processing times from PowerBI, so its best practice to only request attributes needed for reports.
3. langDependentAttributes — A list of language dependent attributes to request with the object. E.g {"Name", "Description"} to request the name and description attribute. Putting any entries into this list will almost always result in extraordinary long processing times from PowerBI, so its best practice to leave it empty and use langIndependentAttributes instead.


## getObjectWithName(objectName as text, langIndependentAttributes as list, langDependentAttributes as list)
This function allows you to request one type of Object from ADOIT/ADONIS just like you would by searching in ADOIT/ADONIS. Relation attributes will be resolved to the names of the recipients. If a relation has 2 or more endpoints, the line will be duplicated by PowerBI automatically, to allow for relations on PowerBI.

1. objectName — Language independent name of your object. E.g. "C_APPLICATION_COMPONENT" to request "Application Components"
2. langIndependentAttributes — A list of language independent attribute names to request with the object. E.g {"NAME", "A_DESCRIPTION"} to request the name and description attribute. You can leave the list empty ({}) to request every attribute but doing so will possibly result in extraordinary long processing times from PowerBI, so its best practice to only request attributes needed for reports.
3. langDependentAttributes — A list of language dependent attributes to request with the object. E.g {"Name", "Description"} to request the name and description attribute. Putting any entries into this list will almost always result in extraordinary long processing times from PowerBI, so its best practice to leave it empty and use langIndependentAttributes instead.


## getObjectWithNameDelimiter(objectName as text, langIndependentAttributes as list, langDependentAttributes as list, optional delimiter as text)
This function allows you to request one type of Object from ADOIT/ADONIS just like you would by searching in ADOIT/ADONIS. Relation attributes will be resolved to the names of the recipients. If a relation has 2 or more endpoints, all the names will be placed into one string, separated by the function attribute "delimiter" .

1. objectName — Language independant name of your object. E.g. "C_APPLICATION_COMPONENT" to request "Application Components"
2. langIndependentAttributes — A list of language independent attribute names to request with the object. E.g {"NAME", "A_DESCRIPTION"} to request the name and description attribute. You can leave the list empty ({}) to request every attribute but doing so will possibly result in extraordinary long processing times from PowerBI, so its best practice to only request attributes needed for reports.
3. langDependentAttributes — A list of language dependent attributes to request with the object. E.g {"Name", "Description"} to request the name and description attribute. Putting any entries into this list will almost always result in extraordinary long processing times from PowerBI, so its best practice to leave it empty and use langIndependentAttributes instead.
4. (optional) delimiter — A optional delimiter to seperate names of relation endpoints.


## getRelationTable(objectA as text, relationName as text, objectB as text)
This function creates a relation table of two specified objects. Every row will consist of a ID from object type A and a ID from object type B if they are related by the specified relation.

1. objectName — Language independant name of your object. E.g. "C_APPLICATION_COMPONENT" to request "Application Components"
2. langIndependentAttributes — A list of language independent attribute names to request with the object. E.g {"NAME", "A_DESCRIPTION"} to request the name and description attribute. You can leave the list empty ({}) to request every attribute but doing so will possibly result in extraordinary long processing times from PowerBI, so its best practice to only request attributes needed for reports.
3. langDependentAttributes — A list of language dependent attributes to request with the object. E.g {"Name", "Description"} to request the name and description attribute. Putting any entries into this list will almost always result in extraordinary long processing times from PowerBI, so its best practice to leave it empty and use langIndependentAttributes instead.
4. (optional) delimiter — A optional delimiter to seperate names of relation endpoints.