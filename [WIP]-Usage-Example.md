Welcome to our comprehensive guide designed to help you navigate and utilize ConnectForPowerBI and PowerBI effectively. This step-by-step manual is crafted especially for those new to these tools, providing clear instructions to assist you in generating reports similar to the one illustrated below. Before diving in, ensure you can connect to ADOIT using one of the supported REST methods. If you're uncertain about this process, please consult the [Rest Configuration](https://github.com/BOC-Group/ConnectForPowerBI/wiki/%5BWIP%5D-Rest-configuration) guide for more information.

![Wiki 1](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/e921c85f-b76b-4149-822c-0841a4aff69b)

## Initial Configuration of the Template
Please open the downloaded .pbit file. You will be presented with the following screen, where you have to add a few parameters to make the template work.

![Wiki 2](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/92bd281d-852a-4539-b149-814d4cb704bd)

1. **Language Selection**: Choose the language for your data.
2. **REST Base URL**: Enter the URL of your ADOIT instance, omitting everything after the last “/”. For example, convert `https://demo.boc-cloud.com/auth.view` to `https://demo.boc-cloud.com/`.
3. **Repository Index**: Select the repository from which you wish to draw data. If you do not typically choose a repository after logging into ADOIT, enter '1'. Otherwise, number your repositories starting from '1' and enter the corresponding index.
4. **OAuth Authentication (Optional)**: For Basic Authentication, set this to 'false' and leave subsequent fields empty. For OAuth, set to 'true' and fill in the following:
   - OAuthScope: Specify the scope name as defined in the ADOIT admin toolkit.
   - OAuthID: Enter the ID from the ADOIT web admin page.
   - OAuthSecret: Provide the secret from the ADOIT web admin page.
5. Click “Load” to validate and apply your settings.min page.

## Loading data from ADOIT

To start loading data from ADOIT, please click the “Transform data” button in the “Home” tab at the top. A new window with several queries on the left-hand side will open up. At the top of the queries, you'll find an example query named “Examples”. You can click on it, followed buy a click on “Advanced” editor in the “Home” tab to see its content. You can find a detailed explanation of [every function on this page.](https://github.com/BOC-Group/ConnectForPowerBI/wiki/%5BWIP%5D-Functions)
Close the advanced editor and create a new, blank query. For this example to work, we require Application Components as well as Capabilities. So paste the following code inside the advanced editor and rename the query to “Application Component”. 
```
let
    Source = getObject("C_APPLICATION_COMPONENT", {"NAME", "A_BUSINESS_FITNESS"}, {})
in
    Source
```
This will every object of type “Application Component” with the attributes “Name” and “Business Fit” into PowerBI. If you chose to authenticate you might receive this warning: 

![Wiki 3](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/7ad76de9-6c59-420e-83b9-e00cce124275)

If that's the case, click on “Edit Credentials”, select “Basic” in the list on the left and enter your basic auth credentials (ADOIT user credentials) followed by a click on “Connect”.

Create a second query, name it “Capability” and paste the following code into the advanced editor.
```
let
    Source = getObject("C_CAPABILITY", {"NAME"}, {})
in
    Source
```

At last, create a third query named “ApplComp_Capability” and paste the following code into the advanced editor:
```
let
    Source = getRelationTable("C_APPLICATION_COMPONENT", "RC_REALIZATION", "C_CAPABILITY")
in
    Source
```
The last query should create a table consisting of ID pairs of Application Components and Capabilities that are connected via the “Realization” relation


Afterwards, click “Close & Apply” in the top-left corner to save your work.

## Create Relations
To get the full usage from our now loaded data, we need to draw relations between our tables. Select the “Model view” on the left hand side to start creating those.

![Wiki 4](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/8359948e-595f-4ada-a0b6-973f953fd2c0)

Now click on “Manage relationships” in the home tab at the top. Here you will see all of your relations in a table. WE now want to create a relation between our Apllication Components and Capabilities.
To do this, start by clicking the “New” button to create a new relation. Select “Application Component” in the top selector, and click its “ID” column. The ID column should now be highlighted. Select “ApplComp_Capability” in the bottom select, also click on the “Appplication Component” column. 

You should now be able to click “OK” to save your new relation. After connect your Capabilities the same way. You should end up with this table.

![Wiki 5](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/63e56e08-1af1-47a3-a3a4-9a4e95308661)


## Create a Report — Analyze your Data
Now you're able to start to analyze your data. For this, go back to the “Report view”.

### Pie Chart, Application Components with Attribute Business Fit
To create a new Pie Chart, select it from the list of visualizations at the right-hand side. Afterwards, expand “Application Component” at the “Data” panel, and drag and drop the “Business fit” attribute onto the “Legend” data field.

![Wiki 6](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/6884d26f-e5cc-480d-ba89-3e979fe81da8)

Follow that up by dragging the “Name” attribute on to the “Values” data field. You should now have a complete Pie Chart.

The last thing left to change is the name of the Pie Chart. For this, select the chart again if it's not selected anymore, and right click “Count of Name” in the “Values” list. Follow that up by a clicking on “Rename for this visual” and change the name to “Count of Application Components” or just “Application Components”. If you followed all of these steps correctly, you should end up with this visualization. 

![Wiki 7](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/f7f8c820-3f6e-4f0a-b3ab-d3dc0e7e65a3)

### Table, Application Components connected to Capabilities via “Realization”
Start by creating a new matrix visual. Select it, and drag the “Name” attribute from “Application Component” and from “Capability” to the “Row” data field of the matrix.

![Wiki 8](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/1ce61f1c-37eb-45e6-b83a-277427ef47c9)

Rename them for this visual to “Application Component” and “Capability”.
Follow that up by a clicking on the “Format Visual”-Icon, go to “Row headers” → “Options” and disable “Stepped layout”.

![Wiki 9](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/2a01e68f-e390-473b-b0da-ff2d0eb8ba4a)

Afterwards, expand the columns as shown in this screenshot.

![Wiki 10](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/77ef33a6-1e3a-4b6a-911a-d80e4cbaf7ce)

If you followed all of these steps correctly, you should have a matrix that resembles this one:

![Wiki 11](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/e68193ad-1c59-4494-b70d-bf30629031be)

### Conclusion and Additional Resources

You've now learned how to configure, load data, and create visual relationships and reports in PowerBI. For further assistance, you can download a complete example from [here](this link).

 

