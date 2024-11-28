## Setup

### 1. Prerequisites

*ADOIT 17.x.x or ADONIS 16.x.x must be installed.*

**The following description is done using ADONIS 16.0.**

### 2. Unlock OAuth 2.0 Authentication in Administration Page

1. **Library Management**:
  
    - To access the ADOIT/ADONIS data in Power BI, OAuth 2.0 must first be allowed in the **Administration Page**.

    - To do this, **click on the gears icon** in the Administration Page. When you see the Administration banner on top of the login with your Administration credentials.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image02.jpg" alt="Administrator authorization selection" width="45%">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image03.jpg" alt="Administrator login screen" width="45%">
</p>

2. **Open Settings in Administration Page**:

   Under “Product Configuration & Licence” section click on **Settings**. Then click on **Standard RESTful services** and open **General**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image04.png" alt="Open Standard RESTful services in Administration page">
</p>

3. **Enable REST globally and Configure Settings for OAuth 2.0**:
    - Conduct the following steps on the “Standard RESTful services (General)” tab:
      1. Enable **Standard RESTful Services globally** to use the authenticated REST API.
      2. Go to **OAuth 2.0** and click on checkbox **Enable OAuth 2.0**.
      3. Enable all Repository scenarios as shown in.
      4. Click **Add Scopes** and add a new scope. Leave *IP constraints* empty and add a *name*. (e. g. REST_READ). Click **Next** and pick at least 1 Technical User for the Scope. Then **Save** in the bottom-right corner.
      5. Under **Cache path**, click **Enable HATEOAS links**.
      6. After checking all checkboxes click on **Save** to save your changes.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/OAuth 2.0_1.png" alt="Configure Standard RESTful services">
</p>

**Note:** *Make sure to **restart** the Application Server **before** you open ADOIT/ADONIS in the Web Client for the next step.*

4. **Enable Basic Authentication for ADOIT/ADONIS**:

    **ADOIT 17.0 / ADONIS 16.1 and higher:** Return to the Home page of the Administration Page and select **Authentication** under *Product Configuration & License* section.

    **ADONIS 16.0:** Return to the Home page of the Administration Page and select **More Options** in the top-right corner. Then scroll until you find a **OAuth 2.0** button under **Authentication section** and click on it.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image06.png" alt="Selecting More Options">
</p>

Enable **OAuth 2.0 clients** in the **OAuth 2.0** tab and **Create** a client with *confidential Type, unique ID, name and redirect URI (e. g. https://myadonis-url/oauth/callback). Secret can be generated.*

After adding your OAuth 2.0 clients, make sure to save your changes in top-right corner button **Save**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/OAuth 2.0_2.png" alt="Configure OAuth 2.0 Clients">
</p>