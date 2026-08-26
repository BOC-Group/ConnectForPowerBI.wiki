## Setup

### 1. Prerequisites

*ADONIS 16.0+ or ADOIT 17.0+ must be installed.*

**The following description uses ADONIS 16.0. Labels and positions may vary slightly in newer ADONIS or ADOIT versions.**

### 2. Unlock OAuth 2.0 Authentication in Administration Page

1. **Library Management**:

   - To access ADONIS/ADOIT data in Power BI, OAuth 2.0 must first be allowed in the **Administration Page**.
   - Click the **gears icon** in the Administration Page. When the Administration banner appears, sign in with your Administration credentials.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image02.jpg" alt="Administrator authorization selection" width="45%">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image03.jpg" alt="Administrator login screen" width="45%">
</p>

2. **Open Settings in Administration Page**:

   Under **Product Configuration & Licence**, click **Settings**. Then click **Standard RESTful services** and open **General**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image04.png" alt="Open Standard RESTful services in Administration page">
</p>

3. **Enable REST globally and configure OAuth 2.0**:

   Conduct the following steps on the **Standard RESTful services (General)** page:

   1. Enable **Standard RESTful Services globally** to use the authenticated REST API.
   2. Go to **OAuth 2.0** and select **Enable OAuth 2.0**.
   3. Enable the Repository scenarios required for reading and searching repository data AND Enable **Metamodel read APIs** under the Metamodel scenarios. The connector needs metamodel access to build its class navigation and attribute/relation mapping tables.
   4. No Client Credentials scope or technical user is required. The connector uses Authorization Code Flow and the permissions of the user who signs in from Power BI. You dont need to delete an existing scope.
   5. Under **Cache path**, keep **Enable HATEOAS links** enabled.
   6. Click **Save**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/OAuth 2.0_1.png" alt="Configure Standard RESTful services for OAuth 2.0">
</p>

**Note:** *Restart the Application Server before opening ADONIS/ADOIT in the Web Client for the next step.*

4. **Enable OAuth 2.0 for ADONIS/ADOIT**:

   **ADOIT 17.0 / ADONIS 16.1 and higher:** Return to the Home page of the Administration Page and select **Authentication** under **Product Configuration & Licence**.

   **ADONIS 16.0:** Return to the Home page of the Administration Page and select **More Options** in the top-right corner. Scroll to the **Authentication** section and click **OAuth 2.0**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/image06.png" alt="Selecting More Options">
</p>

Enable **OAuth 2.0 clients** in the **OAuth 2.0** tab and click **Create**. Configure the Power BI client as follows:

| Setting | Value |
|---|---|
| Type | **Public** |
| ID | `PowerBIID` |
| Name | For example, `BOC ADONIS/ADOIT Connector for Power BI` |
| Redirect URI | `https://oauth.powerbi.com/views/oauthredirect.html` |
| Secret | Leave empty; public clients do not use a client secret |

`PowerBIID` is the connector's default client ID. If your installation requires a different unique ID, configure that ID here and enter the same value in the optional **Client ID** field when connecting from Power BI.

After adding the OAuth 2.0 client, click **Save** in the top-right corner.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/OAuth 2.0_4.png" alt="Configure OAuth 2.0 client" width="45%">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/webatk/OAuth 2.0_5.png" alt="Configure OAuth 2.0 client" width="45%">
</p>

The connector uses OAuth 2.0 Authorization Code Flow with PKCE `S256`. Every REST request is executed with the repository permissions of the user who signs in from Power BI.
