Welcome to our comprehensive guide designed to help you navigate and utilize ConnectForPowerBI and PowerBI effectively. This step-by-step manual is crafted especially for those new to these tools, providing clear instructions to assist you in generating reports similar to the one illustrated below. Before diving in, ensure you can connect to ADOIT using one of the supported REST methods. If you're uncertain about this process, please consult the [Rest Configuration](https://github.com/BOC-Group/ConnectForPowerBI/wiki/Rest-configuration) guide for more information.

![Wiki 1](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/e921c85f-b76b-4149-822c-0841a4aff69b)

## 1. Initial Configuration of the Template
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

## 2. Loading data from ADOIT

There are 2 ways to load data from ADOIT. The first one is easier to execute but doesn't allow you to refresh the data from PowerBI Service (web based variant of PowerBI). So if you intend to publish your result and want to **refresh** them from PowerBI Service, then you'd need to follow the instructions from the second variant.

### Variant 1: Using normal functions (local refresh only)

To import your first data from ADOIT into PowerBI follow these simple steps:

1. **Begin the Process**: First, find the “Transform data” button in the “Home” tab, located at the top of your screen, and click it. This will open a new window where you'll see a list of queries on the left side.

2. **Explore an Example Query**: To understand how queries work, there's an “Examples” query at the top of the list. Click on it and then open the “Advanced” editor in the “Home” tab. Here, you can see the query’s details and get a thorough explanation of all functions at chapter [Functions](https://github.com/BOC-Group/ConnectForPowerBI/wiki/Functions).

3. **Create Your First Query**: Close the advanced editor and start a new, blank query. For this tutorial, we'll focus on Application Components and Capabilities. Copy and paste the code below into the advanced editor and rename the query to “Application Component”:

    ```
    let
        Source = getObject("C_APPLICATION_COMPONENT", {"NAME", "A_BUSINESS_FITNESS"}, {})
    in
        Source
    ```

   This code will load every “Application Component” object with the “Name” and “Business Fit” attributes into PowerBI.

4. **Authentication Warning**: If you have authentication enabled, you might see a warning like this:

    ![Authentication Warning](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/7ad76de9-6c59-420e-83b9-e00cce124275)

    Simply click on “Edit Credentials”, choose “Basic” from the list on the left, and enter your ADOIT user credentials, followed by clicking “Connect”.

5. **Add a Second Query**: Now, create another query named “Capability”. Paste the following code into the advanced editor:

    ```
    let
        Source = getObject("C_CAPABILITY", {"NAME"}, {})
    in
        Source
    ```

6. **Link Application Components and Capabilities**: Finally, make a third query called “ApplComp_Capability” and use this code:

    ```
    let
        Source = getRelationTable("C_APPLICATION_COMPONENT", "RC_REALIZATION", "C_CAPABILITY")
    in
        Source
    ```

    This will create a table showing pairs of IDs for Application Components and Capabilities connected through the “Realization” relation.

    Note: This in-between table is not strictly necessary. You can also directly add the relation inside the attributes of the Application Components. Skipping the in-between table is only considered best practice if you have one or at max two relations, since it will exponentially increase the size of your data table.

7. **Save Your Work**: To finish, click “Close & Apply” in the top-left corner. This saves all your queries and imports the data into PowerBI.

### Variant 2: Using generator functions (local & cloud refresh)
To import your first data from ADOIT into PowerBI while enabling both local and cloud refresh, proceed as follows:

1. **Begin by following steps 1 and 2** as outlined in Variant 1 to access the "Transform data" function and explore an example query.

2. **Diverging from Variant 1**, instead of manually creating queries, navigate to the "Generator" folder on the left side and select a generator function, such as getObject. Upon selecting, you'll be prompted to enter specific parameters. For instance, set "objectName" to "C_APPLICATION_COMPONENT" and "langIndependentAttributes" to "NAME,A_BUSINESS_FITNESS", leaving "langDependentAttributes" empty. Then, click "Invoke".

    ![Invoke Generator Function](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/5a041e16-42db-4960-89e9-8e87565f9e79)

3. **The screen will display a code snippet** resembling the example below. Copy this code and initiate a new blank query. In the advanced editor, paste the copied code and rename the query to “Application Component”.

    ![Generator Snippet](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/ddc74f26-d714-4c54-97b8-7556c8489813)


4. **Proceed with the steps from Variant 1**, but replace manual query creation with the use of generator functions as needed.


## 3. Create Relations
Great job on loading your ADOIT data into PowerBI! Next, we'll connect the dots by establishing relationships between your tables. Here's how you can easily do it:

1. **Start in Model View**: On the left side of your PowerBI interface, click on “Model view”. This is where the magic of creating relationships between tables happens.

   ![Model View Example](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/8359948e-595f-4ada-a0b6-973f953fd2c0)

2. **Manage Relationships**: At the top of your screen, in the “Home” tab, you'll find the “Manage relationships” button. Click it to see all existing relations displayed in a table.

3. **Create New Relationship**: Now, it's time to link your Application Components with Capabilities. Click on the “New” button to start a new relationship. Here’s how:
   - In the top selector, choose “Application Component” and click on its “ID” column. This will highlight the “ID” column.
   - Then, in the bottom selector, pick “ApplComp_Capability” and click on the “Application Component” column.

4. **Save the Relationship**: After these selections, you can click “OK” to save your newly created relationship. 

5. **Connect Capabilities**: Follow a similar process to connect your Capabilities. This will ensure that all your data is interlinked properly.

6. **Final View**: Once you've created these relationships, your table should look something like this:

    ![Final Relationship Table](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/63e56e08-1af1-47a3-a3a4-9a4e95308661)

And that’s it! You've successfully established relationships between your tables in PowerBI. This needs to be done everytime you add new data from ADOIT.


## 4. Crafting a Report – Dive into Your Data

You've set up everything perfectly, and now it's time to explore your data in PowerBI! Let's create some insightful visualizations:

### Crafting a Pie Chart for Application Components Based on Business Fit
1. **Start with a Pie Chart**: Head over to the visualization options on the right-hand side and select the Pie Chart.
2. **Add Data to the Chart**: In the “Data” panel, find and expand “Application Component”. Then, drag the “Business fit” attribute to the “Legend” area of the chart.

   ![Pie Chart Data Setup](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/6884d26f-e5cc-480d-ba89-3e979fe81da8)

3. **Further Detailing**: Next, drag the “Name” attribute to the “Values” area. Your Pie Chart should now be populated with data.
4. **Customize the Title**: If you wish to change the chart title, right-click on “Count of Name” in the “Values” list, select “Rename for this visual”, and rename it to something like “Count of Application Components” or simply “Application Components”.

   Your Pie Chart is now complete and should look like this:

   ![Completed Pie Chart](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/f7f8c820-3f6e-4f0a-b3ab-d3dc0e7e65a3)

### Creating a Table Showing Application Components and Capabilities Connection
1. **Initiate with a Matrix Visual**: First, choose the matrix visual from the visualizations panel.
2. **Populate the Matrix**: Drag the “Name” attribute from both “Application Component” and “Capability” into the “Row” data field of the matrix.

   ![Matrix Data Setup](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/1ce61f1c-37eb-45e6-b83a-277427ef47c9)

3. **Rename for Clarity**: Right-click on each “Name” in your matrix and rename them for clarity to “Application Component” and “Capability” respectively.
4. **Adjust the Layout**: Click on the “Format Visual” icon, navigate to “Row headers” → “Options”, and turn off “Stepped layout” to achieve the clean look.

   ![Adjusting Matrix Layout](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/2a01e68f-e390-473b-b0da-ff2d0eb8ba4a)

5. **Expand Columns as Needed**: Finally, adjust your columns to clearly display the information, as shown in this example:

   ![Column Expansion](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/77ef33a6-1e3a-4b6a-911a-d80e4cbaf7ce)

   Your matrix is now ready and should resemble this:

   ![Completed Matrix](https://github.com/BOC-Group/ConnectForPowerBI/assets/28571214/e68193ad-1c59-4494-b70d-bf30629031be)

There you have it! You've successfully created a Pie Chart and a Matrix in PowerBI to beautifully visualize and analyze your ADOIT data.

## 5. Conclusion and Additional Resources

You've now learned how to configure, load data, and create visual relationships and reports in PowerBI. For further assistance, you can download this complete example from [here](https://github.com/BOC-Group/ConnectForPowerBI/raw/main/templates/Data%20Example%20v4.0.pbix). If you want to start your analysis, you can download the latest version of the template [here](https://github.com/BOC-Group/ConnectForPowerBI/raw/main/templates/Template%20v4.0.pbit)
