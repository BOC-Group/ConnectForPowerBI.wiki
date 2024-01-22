# ConnectForPowerBI Usage Example

In the following article, you'll get a brief introduction about how to use ConnectForPowerBI and PowerBI itself, resulting in the Report you see below. This guide expects that you can already connect to ADOIT using one of the supported rest methods. If you cannot or are unsure about this, please look at [INSERT WIKI LINK].
![Wiki 1](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/e921c85f-b76b-4149-822c-0841a4aff69b)

## Opening configuration of the template
Please open the downloaded .pbit file. You will be presented with the following screen, where you have to add a few parameters to make the template work.
![Wiki 2](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/92bd281d-852a-4539-b149-814d4cb704bd)

1. Language — please select your desired data language
2. REST Base URL — Insert the url of your ADOIT instance, but remove everything after the last "/". E.g. https://demo.boc-cloud.com/auth.view -> https://demo.boc-cloud.com/
3. Repository Index — Choose the repository to select your data from. If you don't have to choose a repository after logging into ADOIT then simply enter a 1. If you can select repositories, assign numbers to your list starting at one and enter the corresponding index in this field.
4. Use OAuth? — If you want to use Basic Authentication as your connection method, leave this field at false and all the following fields empty. If you want to use OAuth instead, change the value to true.
5. OAuthScope — The name of the scope as defined in the ADOIT admin toolkit. 
6. OAuthID — The ID of the OAuth flow as defined in the ADOIT web admin page.
7. OAuthSecret — The secret of the OAuth flow as defined in the ADOIT web admin page.

After you validated your inputs, please click the “Load” button at the bottom right.

## Loading data from ADOIT

To start loading data from ADOIT, please click the "Transform data" button in the "Home" tab at the top. A new window with several queries on the left-hand side will open up. At the top of the queries, you'll find an example query named "Examples". You can click on it, followed buy a click on "Advanced" editor in the "Home" tab to see its content.
In the following every of the functions you have an example for will be explained.

### getObject(objectName as text, langIndependentAttributes as list, langDependentAttributes as list)
This function allows you to request one type of Object from ADOIT just like you would by searching in ADOIT. Relation attributes will be resolved to IDs of the recipients. 

1. objectName — Language independent name of your object. E.g. "C_APPLICATION_COMPONENT" to request "Application Components"
2. langIndependentAttributes — A list of language independent attribute names to request with the object. E.g {"NAME", "A_DESCRIPTION"} to request the name and description attribute. You can leave the list empty ({}) to request every attribute but doing so will possibly result in extraordinary long processing times from PowerBI, so its best practice to only request attributes needed for reports.
3. langDependentAttributes — A list of language dependent attributes to request with the object. E.g {"Name", "Description"} to request the name and description attribute. Putting any entries into this list will almost always result in extraordinary long processing times from PowerBI, so its best practice to leave it empty and use langIndependentAttributes instead.


### getObjectWithName(objectName as text, langIndependentAttributes as list, langDependentAttributes as list)
This function allows you to request one type of Object from ADOIT just like you would by searching in ADOIT. Relation attributes will be resolved to the names of the recipients. If a relation has 2 or more endpoints, the line will be duplicated by PowerBI automatically, to allow for relations on PowerBI.

1. objectName — Language independent name of your object. E.g. "C_APPLICATION_COMPONENT" to request "Application Components"
2. langIndependentAttributes — A list of language independent attribute names to request with the object. E.g {"NAME", "A_DESCRIPTION"} to request the name and description attribute. You can leave the list empty ({}) to request every attribute but doing so will possibly result in extraordinary long processing times from PowerBI, so its best practice to only request attributes needed for reports.
3. langDependentAttributes — A list of language dependent attributes to request with the object. E.g {"Name", "Description"} to request the name and description attribute. Putting any entries into this list will almost always result in extraordinary long processing times from PowerBI, so its best practice to leave it empty and use langIndependentAttributes instead.


### getObjectWithNameDelimiter(objectName as text, langIndependentAttributes as list, langDependentAttributes as list, optional delimiter as text)
This function allows you to request one type of Object from ADOIT just like you would by searching in ADOIT. Relation attributes will be resolved to the names of the recipients. If a relation has 2 or more endpoints, all the names will be placed into one string, separated by the function attribute "delimiter" .

1. objectName — Language independant name of your object. E.g. "C_APPLICATION_COMPONENT" to request "Application Components"
2. langIndependentAttributes — A list of language independent attribute names to request with the object. E.g {"NAME", "A_DESCRIPTION"} to request the name and description attribute. You can leave the list empty ({}) to request every attribute but doing so will possibly result in extraordinary long processing times from PowerBI, so its best practice to only request attributes needed for reports.
3. langDependentAttributes — A list of language dependent attributes to request with the object. E.g {"Name", "Description"} to request the name and description attribute. Putting any entries into this list will almost always result in extraordinary long processing times from PowerBI, so its best practice to leave it empty and use langIndependentAttributes instead.
4. (optional) delimiter — A optional delimiter to seperate names of relation endpoints.
 

