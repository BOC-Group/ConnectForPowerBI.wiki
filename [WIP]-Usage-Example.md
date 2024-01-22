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

To start loading data from ADOIT, please click the "Transform data" button in the "Home" tab at the top. A new window with several queries on the left-hand side will open up. At the top of the queries, you'll find an example query named "Examples". You can click on it, followed buy a click on "Advanced" editor in the "Home" tab to see its content. You can find a detailed explanation of [every function on this page.](https://github.com/BOC-Group/ConnectForPowerBI/wiki/%5BWIP%5D-Functions)
Close the advanced editor and create a new, blank query. For this example to work, we require Application Components as well as Capabilities. So paste the following code inside the advanced editor and rename the query to "Application Component". 
```
let
    Source = getObject("C_APPLICATION_COMPONENT", {"NAME", "A_BUSINESS_FITNESS"}, {})
in
    Source
```
This will every object of type "Application Component" with the attributes "Name" and "Business Fit" into PowerBI. If you chose to authenticate you might receive this warning: 
![Wiki 3](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/7ad76de9-6c59-420e-83b9-e00cce124275)

If that's the case, click on "Edit Credentials", select "Basic" in the list on the left and enter your basic auth credentials (ADOIT user credentials) followed by a click on "Connect".

Create a second query, name it "Capabilities" and paste the following code into the advanced editor.
```
let
    Source = getObject("C_CAPABILITY", {"NAME"}, {})
in
    Source
```

At last, create a third query named "ApplComp_Capability" and paste the following code into the advanced editor:
```
let
    Source = getRelationTable("C_APPLICATION_COMPONENT", "RC_REALIZATION", "C_CAPABILITY")
in
    Source
```
The last query should create a table consisting of ID pairs of Application Components and Capabilities that are connected via the “Realization” relation


 
 

