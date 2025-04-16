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

## 4. Download the Template file

We offer two different template files for you to choose from, depending on your language preference:

- **English Template**: [Download EN Template](https://github.com/BOC-Group/ConnectForPowerBI/raw/refs/heads/main/templates/ADONIS/Template%20ADONIS%20EN.pbit)
- **German Template**: [Download DE Template](https://github.com/BOC-Group/ConnectForPowerBI/raw/refs/heads/main/templates/ADONIS/Template%20ADONIS%20DE.pbit)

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
    2. **REST Base URL:** Enter the URL of your ADONIS instance, omitting everything after the last “/”. For example, convert https://myadonis-url/ADONIS16_0/auth.view to https://myadonis-url/ADONIS16_0/.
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

    *Please note that errors may occur if certain objects in the prebuilt template are missing from your repository. You can simply delete the parts that are not functioning as expected.*

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image11.png" alt="Power BI template with ADONIS data">
</p>

[restOverview]: https://github.com/BOC-Group/ConnectForPowerBI/wiki/REST-Overview