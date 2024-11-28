## Setup

### 1. Prerequisites

*ADOIT 15.x.x/16.x.x OR ADONIS 14.x.x/15.x.x must be installed*

**The following description is done by using ADONIS 14.0.**

### 2. Unlock Basic Authentication in Administration Toolkit

1. **Library Management**:  
    - To access the ADOIT/ADONIS data in Power BI, Basic Authentication must first be allowed in the Administration Toolkit.
    - In order to do this, open Administration Toolkit and click on the **Library Management** menu.
      - Then click on **Component Settings** and expand the list of Component Settings by clicking on the plus sign.
      - Further, open **Standard RESTful services** and double-click on **General**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image02.png" alt="Open Standard RESTful services in ATK.">
</p>

2. **Enable MFB REST globally**:  
   Now, you have to enable **Standard RESTful Services** globally in the **Token** tab to use the authenticated REST API. Nothing else has to be done in the Token tab.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image03.png" alt="Enable Standard RESTful services.">
</p>

3. **Configure Settings for Basic Authentication**:  
    - Switch to the next tab **Basic Auth** and make sure that basic authentication is enabled.
    - Further, enable all repository scenarios as shown in Figure 4.
    - After checking all scenarios click on **OK** to save your changes.
    
    *Make sure to restart the Application Server before you open ADOIT/ADONIS in the Web Client for the next step.*

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image04.png" alt="Enable Basic Authentication.">
</p>

4. **Enable Basic Authentication for ADOIT/ADONIS**:  
    Basic Authentication is turned off by default in ADOIT/ADONIS. If you want to use the REST API with Basic Authentication, you need to adapt the **Security settings** on the Admin Page.
    - To open the Admin Page open a web browser and navigate to the BASE URL of your respective ADOIT/ADONIS installation, which could look as follows: `http://<SERVER_NAME>:<TOMCAT_PORT>/ADONIS14_0/admin.view`.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image05.png" alt="Admin View in ADONIS.">
</p>

You will be lead to a new site, where you can configure your authentication settings. Click on the **Security settings** button.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image06.png" alt="Open Security settings.">
</p>

A new window will pop up with JSON code. You only have to allow basic authentication for all IP addresses by putting **allow all** between the brackets. Search for the keyword **rest**. The code in the security settings should look like this after editing:

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image07.png" alt="Allow Basic Authentication as Admin.">
</p>

After **saving** your changes in the JSON code, make sure to save your changes in the admin view before logging out.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/atk/image08.png" alt="Save changes.">
</p>

---
