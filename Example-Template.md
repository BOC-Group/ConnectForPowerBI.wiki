# ADONIS Connect for Power BI - User Guide

## 1. Scenario Overview

The ADONIS Connect for Power BI scenario enables a connection between the data stored in ADONIS and Microsoft Power BI.

**Note**: This document focuses on integration with ADONIS. Integration with ADOIT and ADOGRC is also possible.

The current version of the module supports the following features:

- **Quick start with predefined template**: Use the predefined dashboard to visualize your key BPM data in Power BI. By inserting your URL, the dashboard will automatically be updated with your data from ADONIS.
- **Reports**: It is possible to embed your Power BI dashboard in MS Teams or MS PowerPoint to keep your colleagues in the loop of the current state of your Process Management Portfolio.
- **Real-time Synchronization**: View your ADONIS data in real-time in Power BI by synchronizing your dashboard or configure the dashboard to update itself at certain intervals.
- **Personalize your dashboard**: Change the colors, content and shapes of your graphic presentations quickly and easily by leveraging the data from your ADONIS repository without coding.

The following image shows one page of the predefined template in Power BI having data retrieved from ADONIS:

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image01.png" alt="Dashboard in Power BI showing Risks that are connected to Processes in ADONIS.">
</p>

---

## 2. Architecture

The connection between ADONIS and Power BI is realized through the usage of the ADONIS Standard REST API. Power BI needs the BASE URL of the ADONIS version that the user is currently using. How this is done will be demonstrated in the next chapter.

---

## 3. Configure REST Settings

Follow the link below to configure your REST settings:

[REST Configuration][restOverview]

---

## 4. Download the Template File

We offer two different template files for you to choose from, depending on your language preference:

- [Download EN Template](https://github.com/BOC-Group/ConnectForPowerBI/raw/refs/heads/main/templates/ADONIS/Template%20ADONIS%20EN.pbit)
- [Download DE Template](https://github.com/BOC-Group/ConnectForPowerBI/raw/refs/heads/main/templates/ADONIS/Template%20ADONIS%20DE.pbit)

*Please ensure you download the correct template based on your language preference. This choice will be important later when opening the `.pbit` file, as detailed in section 5, sub-chapter 2 ("Please open the .pbit file you downloaded before.").*

**Note for FR and PL Users**: Unfortunately, we currently do not offer a template in French (FR) or Polish (PL). If you wish to use the template in one of these languages, please use the empty template provided. In this case, you will need to create the visuals, filters, and queries yourself using the preconfigured functions available.
- You can download the empty template using the following link: [Template v4.2](https://raw.githubusercontent.com/BOC-Group/ConnectForPowerBI/main/templates/Template%20v4.2.pbit).

*The steps for connecting to the repository remain the same as described below.*

---

## 5. Test the ADONIS Connect for Power BI

  Perform the following steps to test the ADONIS Connect for Power BI and fill the template with your BPM data.

1. Start the ADONIS services and open ADONIS in a browser. Copy the BASE URL of your ADONIS version (without admin or main views).

   **Example**: `https://myadonis-url/ADONIS16_0`

   **Note:** We strongly advise using only HTTPS instead of HTTP for all connections between Power BI and 
   ADONIS, as HTTPS encrypts data, significantly enhancing the security of transmitted information. This is 
   essential to safeguard sensitive data and meet compliance with modern security standards. Please consult 
   with your IT or security team to ensure HTTPS is properly implemented and maintained in all integrations.

2. Please open the .pbit file you downloaded before. You will be presented with the following screen, where you have to add a few parameters to make the template work.
  
    1. **Language Selection**: Choose the language for your data (EN or DE). This step is crucial, as it ensures that the correct template is being used for your language selection. If you choose to use the template in French (FR) or Polish (PL), please ensure you select the appropriate language option. However, please note that the template is not specifically designed for these languages, and errors occur. You will need to adjust the visuals, filters, and queries to align with the language-specific model objects of the chosen language.
    2. **REST Base URL:** Enter the URL of your ADONIS instance, omitting everything after the last “/”. For example, convert https://myadonis-url/ADONIS16_0/auth.view to https://myadonis-url/ADONIS16_0.
    3. **Repository Index:** Select the repository from which you wish to draw data. If you do not typically choose a repository after logging into ADONIS, enter '1'. Otherwise, number your repositories starting from '1' and enter the corresponding index.
    4. **OAuth Authentication (Optional):** For Basic Authentication, set this to 'false' and leave subsequent fields empty. For OAuth, set to 'true' and fill in the following:
        - *OAuthScope:* Specify the scope name as defined in the ADONIS admin toolkit.
        - *OAuthID:* Enter the ID from the ADONIS web admin page.
        - *OAuthSecret:* Provide the secret from the ADONIS web admin page.
    5. Click **Load** to validate and apply your settings.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image09.png" alt="Rest Basis URL.">
</p>

   **Note**: Make sure that the ADONIS services are running, as Power BI pulls the ADONIS data directly from the ADONIS web client.

3. Only if you are using **OAuth 2.0**, a pop-up window will appear. In this window, select the option to ignore the data protection level check for this file, then click **Save** to proceed.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/OAuth 2.0_3.png" alt="Enter ADONIS credentials in Power BI">
</p>

4. The data will not be able to load at first because you have to insert your ADONIS credentials to access the data in Power BI. A window will pop up, in which you have to switch to the **Basic tab** and enter your credentials.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image10.png" alt="Enter ADONIS credentials in Power BI">
</p>

5. Once all these steps have been completed, the template should be filled with your data and your data will be visualized in Power BI.

    *Please note that errors may occur if certain objects in the prebuilt template are missing from your repository. You can simply delete the parts that are not functioning as expected. (more information below)*

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image11.png" alt="Power BI template with ADONIS data">
</p>

---

## 6. Troubleshooting Loading Errors

If you encounter errors during the data loading process, such as those shown in the screenshots below, they are typically caused by queries referencing objects that do not exist in your ADONIS repository:

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/loading_error.PNG" alt="Loading Error - Missing Object">
</p>

**These errors appear when:**
- The selected repository is **missing ADONIS object instances for the object types used in the template** (e.g., *Organisational Units, Risks*).
- Queries like `Organisational Units` or `Process_OrgUnit_relation` try to retrieve data from tables that are **empty**, causing errors such as:
  - `The column 'Column1' of the table wasn't found.`
  - `There weren't enough elements in the enumeration to complete the operation.`

**Solution**:

1. Open the **Power BI Query Editor** by clicking the **Transform Data** button in the **Home** tab of Power BI Desktop.
2. Look for the queries and any related ones that triggered the error message:  
   `The column 'Column1' of the table wasn't found.`
3. Delete the queries that are not compatible with your repository (e.g., in this case):
   - `Organisational Units`
   - `Process_OrgUnit_relation`
4. Apply the changes and reload the report.
5. Review and adjust the **dashboard views** and **visuals** that depend on the deleted queries. These will no longer function correctly and may display errors or blank data.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/loading_error_delete_queries.PNG" alt="Loading Error - Delete Query of Missing Object">
</p>

This ensures that the Power BI template can still be used with repositories that **do not contain object instances for all ADONIS object types** used in the template. For example, when there are no instances of objects like Organisational Units.

---

### Pre-filled Example Option for Troubleshooting

To help users test and explore the dashboard even if their repository setup is incomplete, we offer a **pre-filled `.pbix` file** based on our demo repository *ADOMoney Bank*. This file includes example data and is ideal for:

- Understanding the layout and structure of the predefined visuals.
- Demonstrating how different object types are connected.
- Troubleshooting any setup issues before connecting to your own data source.

You can download the `.pbix` example file here:

- [Download EN Prefilled Example](https://github.com/BOC-Group/ConnectForPowerBI/raw/refs/heads/main/templates/ADONIS/prefilled_examples/Template%20ADONIS%20EN.pbix)
- [Download DE Prefilled Example](https://github.com/BOC-Group/ConnectForPowerBI/raw/refs/heads/main/templates/ADONIS/prefilled_examples/Template%20ADONIS%20DE.pbix)

---

### Build Custom Dashboards with Predefined Functions

If you are a Power BI expert looking to create your own dashboards, we recommend reviewing the [ADOIT Usage Example](https://github.com/BOC-Group/ConnectForPowerBI/wiki/Usage-Example-4.2-4.1). While this example is based on ADOIT, the same functions can be reused for ADONIS as well.

The template is designed to be **plug-and-play**, as long as your ADONIS repository contains the relevant object types. This makes it easy to customize or extend the visualizations according to your organization's requirements.


[restOverview]: https://github.com/BOC-Group/ConnectForPowerBI/wiki/REST-Overview