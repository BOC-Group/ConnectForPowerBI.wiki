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
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image01.png" alt="Dashboard in Power BI showing Risks that are connected to Processes in ADONIS.">
</p>

---

## 2. Architecture

The connection between ADONIS and Power BI is realized through the usage of the ADONIS Standard REST API. Power BI needs the BASE URL of the ADONIS version that the user is currently using. How this is done will be demonstrated in the next chapter.

---

## 3. Setup

### 3.1 Prerequisites

*ADONIS 11.0 or higher and Power BI Desktop 2.9 or higher must be installed.*

**The following description is done by using ADONIS 14.0.**

**Note:** If you use an older version than ADONIS 14.0, please go to Chapter 6 after completing step 3 of chapter 3.2.

### 3.2 Unlock Basic Authentication in Administration Toolkit

1. **Library Management**:  
   To access the ADONIS data in Power BI, Basic Authentication must first be allowed in the Administration Toolkit. In order to do this, open Administration Toolkit and click on the **Library Management** menu. Then click on **Component Settings** and expand the list of Component Settings by clicking on the plus sign. Further, open **Standard RESTful services** and double-click on **General**.

<p align="center">
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image02.png" alt="Open Standard RESTful services in ATK.">
</p>

2. **Enable MFB REST globally**:  
   Now, you have to enable **Standard RESTful Services** globally in the **Token** tab to use the authenticated REST API. Nothing else has to be done in the Token tab.

<p align="center">
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image03.png" alt="Enable Standard RESTful services.">
</p>

3. **Configure Settings for Basic Authentication**:  
    Now switch to the next tab **Basic Auth** and make sure that basic authentication is enabled. Further, enable all repository scenarios as shown in Figure 4. After checking all scenarios click on **OK** to save your changes. *Make sure to restart the Application Server before you open ADONIS in the Web Client for the next step.*

<p align="center">
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image04.png" alt="Enable Basic Authentication.">
</p>

4. **Enable Basic Authentication for ADONIS**:  
    Basic Authentication is turned off by default in ADONIS. If you want to use the REST API with Basic Authentication, you need to adapt the **Security settings** on the Admin Page. To open the Admin Page open a web browser and navigate to the BASE URL of your respective ADONIS installation, which could look as follows: `http://<SERVER_NAME>:<TOMCAT_PORT>/ADONIS14_0/admin.view`.

<p align="center">
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image05.png" alt="Admin View in ADONIS.">
</p>

You will be lead to a new site, where you can configure your authentication settings. Click on the **Security settings** button.

<p align="center">
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image06.png" alt="Open Security settings.">
</p>

A new window will pop up with JSON code. You only have to allow basic authentication for all IP addresses by putting **allow all** between the brackets. Search for the keyword **rest**. The code in the security settings should look like this after editing:

<p align="center">
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image07.png" alt="Allow Basic Authentication as Admin.">
</p>

After **saving** your changes in the JSON code, make sure to save your changes in the admin view before logging out.

<p align="center">
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image08.png" alt="Save changes.">
</p>

---

## 4. Test the ADONIS Connect for Power BI

  Perform the following steps to test the ADONIS Connect for Power BI and fill the template with your BPM data.

1. Start the ADONIS services and open ADONIS in a browser. Copy the BASE URL of your ADONIS version (without admin or main views).

   **Example**: `https://myadonis-url/ADONIS14_0`

   **Note:** We strongly advise using only HTTPS instead of HTTP for all connections between Power BI and 
   ADONIS, as HTTPS encrypts data, significantly enhancing the security of transmitted information. This is 
   essential to safeguard sensitive data and meet compliance with modern security standards. Please consult 
   with your IT or security team to ensure HTTPS is properly implemented and maintained in all integrations.

2. Please open the .pbit file you downloaded from **!!LINK!!**. You will be presented with the following screen, where you have to add a few parameters to make the template work.

    1. **Language Selection:** Choose the language for your data.
    2. **REST Base URL:** Enter the URL of your ADONIS instance, omitting everything after the last “/”. For example, convert https://myadonis-url/ADONIS14_0/auth.view to https://myadonis-url/ADONIS14_0/.
    3. **Repository Index:** Select the repository from which you wish to draw data. If you do not typically choose a repository after logging into ADONIS, enter '1'. Otherwise, number your repositories starting from '1' and enter the corresponding index.
    4. **OAuth Authentication (Optional):** For Basic Authentication, set this to 'false' and leave subsequent fields empty. For OAuth, set to 'true' and fill in the following:
        - *OAuthScope:* Specify the scope name as defined in the ADONIS admin toolkit.
        - *OAuthID:* Enter the ID from the ADONIS web admin page.
        - *OAuthSecret:* Provide the secret from the ADONIS web admin page.
    5. Click **Load** to validate and apply your settings.

<p align="center">
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image09.png" alt="Rest Basis URL.">
</p>

   **Note**: Make sure that the ADONIS services are running, as Power BI pulls the ADONIS data directly from the ADONIS web client.

3. The data will not be able to load at first because you have to insert your ADONIS credentials to access the data in Power BI. A window will pop up, in which you have to switch to the **Basic tab** and enter your credentials.

<p align="center">
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image10.png" alt="Enter ADONIS credentials in Power BI">
</p>

4. Once all these steps have been completed, the template should be filled with your data and your data will be visualized in Power BI.

    *Please note that errors may occur if certain objects in the prebuilt template are missing from your repository. You can simply delete the parts that are not functioning as expected.*

<p align="center">
  <img src="https://github.com/kapfi02/testUserGuide/blob/main/12_files/image11.png" alt="Power BI template with ADONIS data">
</p>

---

## 5. Security

The user has to possess the rights to read the information from ADONIS.

The fact that Basic Authentication has to be permitted for Power BI means that it is also generally enabled.

The template and instructions are provided "as is" and "as available," with BOC assuming no liability for the information provided herein. Users are responsible for configuring communication and authentication between Power BI and ADONIS in compliance with their organization’s guidelines and security requirements.
We strongly advise consulting with IT and security professionals to verify compatibility and safeguard sensitive information.

In case one considers OAuth authentication to work with the template Microsoft recommends that the Data Connectors should not use confidential secrets in their OAuth flows, as users may inspect the extension or network traffic to learn the secret. You can learn more [here](https://learn.microsoft.com/en-us/power-query/handling-authentication).
