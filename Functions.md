# ConnectForPowerBI Documentation

This document explains every function available for users of ConnectForPowerBI. Each function is designed to request data from ADOIT/ADONIS in a way that best fits your reporting needs in PowerBI.

## Table of Contents

- [getObject](#getobjectobjectname-as-text-langindependentattributes-as-list-langdependentattributes-as-list)
- [getObjectWithName](#getobjectwithnameobjectname-as-text-langindependentattributes-as-list-langdependentattributes-as-list)
- [getObjectWithNameDelimiter](#getobjectwithnamedelimiterobjectname-as-text-langindependentattributes-as-list-langdependentattributes-as-list-optional-delimiter-as-text)
- [getRelationTable](#getrelationtableobjecta-as-text-relationname-as-text-objectb-as-text)
- [getRelationTableIncoming](#getrelationtableincomingobjecta-as-text-relationname-as-text-objectb-as-text)
- [getRelationTableOutgoing](#getrelationtableoutgoingobjecta-as-text-relationname-as-text-objectb-as-text)

---

## getObject(objectName as text, langIndependentAttributes as list, langDependentAttributes as list)

**Description:**  
This function requests a single type of object from ADOIT/ADONIS, similar to a search operation. Relation attributes are resolved to the IDs of their recipients.

**Parameters:**

1. **objectName**  
   - *Type:* text  
   - *Description:* The language-independent name of your object (e.g., `"C_APPLICATION_COMPONENT"` to request "Application Components").

2. **langIndependentAttributes**  
   - *Type:* list  
   - *Description:* A list of language-independent attribute names to include (e.g., `{"NAME", "A_DESCRIPTION"}` to request the name and description). It is best practice to only request necessary attributes to avoid long processing times.

3. **langDependentAttributes**  
   - *Type:* list  
   - *Description:* A list of language-dependent attribute names (e.g., `{"Name", "Description"}`). Including entries here typically results in significantly longer processing times, so it is recommended to use language-independent attributes instead.

---

## getObjectWithName(objectName as text, langIndependentAttributes as list, langDependentAttributes as list)

**Description:**  
This function requests a single type of object from ADOIT/ADONIS, with relation attributes resolved to the names of the recipients. When a relation involves two or more endpoints, PowerBI will automatically duplicate the row to account for each relation.

**Parameters:**

1. **objectName**  
   - *Type:* text  
   - *Description:* The language-independent name of your object (e.g., `"C_APPLICATION_COMPONENT"`).

2. **langIndependentAttributes**  
   - *Type:* list  
   - *Description:* A list of language-independent attribute names to include (e.g., `{"NAME", "A_DESCRIPTION"}`). Only include needed attributes to optimize performance.

3. **langDependentAttributes**  
   - *Type:* list  
   - *Description:* A list of language-dependent attribute names (e.g., `{"Name", "Description"}`). It is best to avoid using these unless absolutely necessary due to performance concerns.

---

## getObjectWithNameDelimiter(objectName as text, langIndependentAttributes as list, langDependentAttributes as list, optional delimiter as text)

**Description:**  
This function behaves like `getObjectWithName` but concatenates the names of relation endpoints into a single string, separated by a specified delimiter.

**Parameters:**

1. **objectName**  
   - *Type:* text  
   - *Description:* The language-independent name of your object (e.g., `"C_APPLICATION_COMPONENT"`).

2. **langIndependentAttributes**  
   - *Type:* list  
   - *Description:* A list of language-independent attribute names to include (e.g., `{"NAME", "A_DESCRIPTION"}`). Use only necessary attributes for efficient processing.

3. **langDependentAttributes**  
   - *Type:* list  
   - *Description:* A list of language-dependent attribute names (e.g., `{"Name", "Description"}`). It is recommended to keep this list empty.

4. **delimiter (optional)**  
   - *Type:* text  
   - *Description:* An optional string to separate the names of relation endpoints in the resulting concatenated string.

---

## getRelationTable(objectA as text, relationName as text, objectB as text)

**Description:**  
This function creates a relation table linking two specified object types. Each row consists of an ID from object type A and an ID from object type B that are related by the specified relation.

**Parameters:**

1. **objectA**  
   - *Type:* text  
   - *Description:* The language-independent name of the first object type (e.g., `"C_APPLICATION_COMPONENT"`).

2. **relationName**  
   - *Type:* text  
   - *Description:* The name of the relation connecting the objects.

3. **objectB**  
   - *Type:* text  
   - *Description:* The language-independent name of the second object type.

---

## getRelationTableIncoming(objectA as text, relationName as text, objectB as text)

**Description:**  
This function creates a relation table similar to `getRelationTable`, but it only displays **incoming** relations for the first object (objectA). Use this function when you are interested only in relationships where objectA is the recipient.

**Parameters:**

1. **objectA**  
   - *Type:* text  
   - *Description:* The language-independent name of the first object type. This object will only display incoming relations.

2. **relationName**  
   - *Type:* text  
   - *Description:* The name of the relation connecting the objects.

3. **objectB**  
   - *Type:* text  
   - *Description:* The language-independent name of the second object type.

---

## getRelationTableOutgoing(objectA as text, relationName as text, objectB as text)

**Description:**  
This function creates a relation table similar to `getRelationTable`, but it only displays **outgoing** relations for the first object (objectA). Use this function when you are interested only in relationships where objectA is the source.

**Parameters:**

1. **objectA**  
   - *Type:* text  
   - *Description:* The language-independent name of the first object type. This object will only display outgoing relations.

2. **relationName**  
   - *Type:* text  
   - *Description:* The name of the relation connecting the objects.

3. **objectB**  
   - *Type:* text  
   - *Description:* The language-independent name of the second object type.
