## Setup

### 1. Prerequisites

*ADOIT 17.x.x or ADONIS 16.x.x must be installed.*

**The following description is done using ADONIS 16.0.**

### 2. Unlock Basic Authentication in Administration Page

1. **Library Management**:
  
    - To access the ADOIT/ADONIS data in Power BI, Basic Authentication must first be allowed in the **Administration Page**.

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

3. **Enable REST globally and Configure Settings for Basic Authentication**:
    - Conduct the following steps on the “Standard RESTful services (General)” tab:
      1. Enable **Standard RESTful Services globally** to use the authenticated REST API.
      2. Go to **Basic Auth** and click on checkbox **Enable basic authentication**.
      3. Enable all Repository scenarios as shown in.
      4. Under **Cache path**, click **Enable HATEOAS links**.
      5. After checking all checkboxes click on **Save** to save your changes.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image05.png" alt="Configure Standard RESTful services">
</p>

**Note:** *Make sure to **restart** the Application Server **before** you open ADOIT/ADONIS in the Web Client for the next step.*

4. **Enable Basic Authentication for ADOIT/ADONIS**:

    **ADOIT 17.0 / ADONIS 16.1 and higher:** Return to the Home page of the Administration Page and select **Authentication** under *Product Configuration & License* section.

    **ADONIS 16.0:** Return to the Home page of the Administration Page and select **More Options** in the top-right corner. Then scroll until you find a **General Settings** button under **Authentication section** and click on it. The following works the same way as described in [[Legacy] ADONIS 14.x.x and 15.x.x][restBasicAuthATK] **at 2.4 after the first image**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image06.png" alt="Selecting More Options">
</p>

Click on the **More options** button in the top-right corner.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image07.png" alt="Authentication section in ADONIS Admin Page">
</p>

Select **Security settings**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image08.png" alt="Open Security settings">
</p>

**Add a Basicauth IP restriction in the REST section:**
  1. Click on the **REST** tab.
  2. Open the expandable section **Basicauth IP restrictions**.
  3. Click the **Add IP restriction** button.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image09.png" alt="Allow Basic Authentication as Admin">
</p>

Select **Allow** and **All** and click *OK*.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image10.png" alt="Add IP restriction">
</p>

5. **Save Changes**: 

    After adding your IP restriction, make sure to save your changes in lower-right corner button **Save**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image11.png" alt="Save changes">
</p>

[restBasicAuthATK]: https://github.com/BOC-Group/ConnectForPowerBI/wiki/[Legacy]-Basic-Auth