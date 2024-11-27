## Setup

### 1. Prerequisites

*ADONIS 14.0 or higher and Power BI Desktop 2.9 or higher must be installed.*

**The following description is done by using ADONIS 15.0.**

### 2. Unlock Basic Authentication in Administration Toolkit

1. **Library Management**:  
   To access the ADONIS data in Power BI, Basic Authentication must first be allowed in the Administration Toolkit. In order to do this, open Administration Toolkit and click on the **Library Management** menu. Then click on **Component Settings** and expand the list of Component Settings by clicking on the plus sign. Further, open **Standard RESTful services** and double-click on **General**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image02.png" alt="Open Standard RESTful services in ATK.">
</p>

2. **Enable MFB REST globally**:  
   Now, you have to enable **Standard RESTful Services** globally in the **Token** tab to use the authenticated REST API. Nothing else has to be done in the Token tab.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image03.png" alt="Enable Standard RESTful services.">
</p>

3. **Configure Settings for Basic Authentication**:  
    Now switch to the tab **OAuth 2.0** and make sure that OAuth 2.0 is enabled. Further, enable all scenarios as shown in Figure 4. Then Click **Add Scope** and add a new scope. *Leave IP constraints empty and add a name (e. g. REST_READ).* Also pick at least 1 Technical User for the Scope. Once everything is complete, proceed by clicking on **OK** to save your changes.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/OAuth 2.0_1.png" alt="Enable OAuth 2.0.">
</p>

*Make sure to restart the Application Server before you open ADONIS in the Web Client for the next step.*

4. **Enable OAuth 2.0 for ADONIS**:  
    OAuth 2.0 is turned off by default in ADONIS. If you want to use OAuth 2.0 for Authentication, you need to enable OAuth 2.0 and create a client. To open the Admin Page open a web browser and navigate to the BASE URL of your respective ADONIS installation, which could look as follows: `http://<SERVER_NAME>:<TOMCAT_PORT>/ADONIS14_0/admin.view`.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/OAuth 2.0_2.png" alt="Admin View in ADONIS.">
</p>

You will be lead to a new site, where you can configure your OAuth 2.0 settings. Enable OAuth 2.0 and create a client with *confidential Type, unique ID, name and redirect URI (e. g. https://myadonis-url/oauth/callback). Secret can be generated.*
<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/OAuth 2.0_3.png" alt="Edit OAuth 2.0 settings.">
</p>

After adding your OAuth 2.0 clients, make sure to save your changes in bottom-right corner button **Save changes**.