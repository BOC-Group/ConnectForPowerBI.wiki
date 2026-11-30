# Load data in Power BI

This guide starts after an administrator has [configured OAuth 2.0](OAuth-2.0) and the report author has [installed the custom connector](Install-the-Custom-Connector).

## 1. Open the connector

1. Start Power BI Desktop and open an existing report or create a blank one.
2. Select **Home → Get data → More**.
3. Search for `BOC`, `ADONIS`, or `ADOIT`.
4. Select **BOC ADONIS/ADOIT Connector**.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-1.0.png" alt="Open the complete Get Data dialog in Power BI" width="70%">
</p>

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-1.1.png" alt="Select BOC ADONIS/ADOIT Connector in the Get Data dialog" width="85%">
</p>

## 2. Enter the connection parameters

Enter:

- **Base URL**: The root URL of the ADONIS or ADOIT installation, for example `https://example.com/ADOIT/`.
- **Client ID**: Leave empty to use `PowerBIID`. Enter a value only when your administrator registered a different OAuth client ID.

Do not append `auth.view`, `main.view`, `/oauth2/`, or `/rest/4.0/`. If the product is installed below a path, keep that product path and end the URL at its root.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-2.png" alt="Enter the Base URL and optional Client ID, then sign in with OAuth" width="95%">
</p>

## 3. Sign in

1. Select **Sign in** when Power BI displays the OAuth credentials page.
2. Sign in on the product login page with your normal user account.
3. Complete the configured login method, such as Standard, IDM, or SAML authentication.
4. Approve access for the Power BI client when the consent page appears.
5. After the login succeeded, click **Next** in the bottom right.


<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-3.0.png" alt="Sign in to ADOIT from the Power BI OAuth window" width="95%">
</p>

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-3.1.png" alt="Allow the Power BI OAuth client to access ADOIT resources" width="95%">
</p>

## 4. Understand the Navigator

After login, the Navigator shows three main folders.

### Repositories

Contains every repository available to the signed-in user. Open a repository to see its visible, non-abstract metamodel classes. Class names are displayed in a human-readable form.

Each class entry is a function. Select it, enter comma-separated technical attribute and relation names, and choose **Invoke**. For example:

```text
A_DESCRIPTION, A_VALID_FROM, RC_IS_APPLICATION_OWNER
```

`NAME` is always requested, and `ID` is added automatically. The resulting table begins with `ID`, `Type`, and `Name`, followed by the requested attributes and relations. Multiple values or relation targets are combined in one cell with `; `.

If the repository contains no object of that class, the preview returns an informational message instead of a missing-column error.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-4.0.png" alt="Select a readable class function and enter comma-separated attributes and relations" width="70%">
</p>

### Relation and Attribute Names

Contains one `- A/R` mapping table per visible, non-abstract class. These tables are built recursively from the class notebook and map readable display names to the technical names expected by the loading functions.

Use this folder when you do not know a customer's configured technical attribute or relation name:

1. Open the matching `Class name - A/R` table.
2. Find the required attribute or relation by its display name.
3. Copy its **Technical Name**.
4. Paste it into the class function's comma-separated input.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-4.1.png" alt="Look up attribute and relation technical names in a class A/R table" width="90%">
</p>

### Functions

Contains reusable functions for technical classes, relation tables, repository/class discovery, notebook field discovery, and saved searches. See the [Function reference](Functions) for all parameters.

## 5. Load a saved search (new and recommended)

> **New and recommended:** Use saved searches with the new search experience in ADOIT. This workflow is also planned for ADONIS when the new search experience becomes available there.

1. Obtain the saved search ID in either of these ways:
   - Open **Functions → List Saved Searches**, enter a repository ID if necessary, select a scope (`ALL`, `OWN`, or `PUBLISHED`), invoke the function, and copy the **Saved Search ID**.
   - Alternatively, open the saved-search panel in ADONIS/ADOIT and copy the saved search ID there.
2. Open **Functions → Execute Saved Search**.
3. Paste the saved search ID.
4. Optionally enter a repository ID and additional comma-separated attributes or relations.
5. Keep **Include saved-query columns** set to `true` to include the columns configured in the saved search.
6. Invoke and load the result.

The connector requests results in pages of up to 1,000 rows and combines all pages automatically. Its output starts with `ID`, `Type`, and `Name`, followed by the saved and additionally requested attributes and relations.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-5.0.png" alt="Choose a repository and scope in the List Saved Searches function" width="85%">
</p>

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-5.1.png" alt="Copy the Saved Search ID from the list of available saved searches" width="100%">
</p>

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-5.2.png" alt="Enter the saved search ID and optional additional fields in Execute Saved Search" width="85%">
</p>

## 6. Load a class table

The normal, repository-first workflow is:

1. Open **Repositories**.
2. Select the repository.
3. Select the required class.
4. Enter only the attribute and relation technical names needed by the report.
5. Select **Invoke**.
6. Review the preview.
7. Choose **Load** to import the table directly, or **Transform Data** to open Power Query first.
8. Give the generated query a clear business name.

Requesting only required fields reduces REST response size, refresh time, and server load.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-6.png" alt="Enter comma-separated attributes and relations before invoking a class table" width="85%">
</p>

Power BI creates an M query for the invoked function. You can later reopen Power Query and edit the comma-separated argument in the formula bar or Advanced Editor to add or remove fields.

## 7. Load a relation table

Use **Functions → Load Relation Table** when the Power BI model needs a bridge table between two classes.

Provide:

- Source class technical name.
- Relation technical name.
- Target class technical name.
- Direction: `BOTH`, `INCOMING`, or `OUTGOING`.
- Optional repository ID. Leave empty to use the first available repository.

Invoke and load the result, then create relationships from the bridge table's IDs to the `ID` columns in the two class tables.

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-7.0.png" alt="Enter source class, relation, target class, and direction in Load Relation Table" width="85%">
</p>

<p align="center">
  <img src="/BOC-Group/ConnectForPowerBI/wiki/images/powerbi/using-7.1.png" alt="Connect two class tables through the generated relation bridge table in Power BI Model view" width="90%">
</p>

## 8. Refresh and change credentials

Use **Home → Refresh** to retrieve current data with the saved connection credentials.

Refreshing will inevitably bring you to this PowerBI issue: [OAuth Refresh Error] invalid_grant"
<img width="712" height="282" alt="image" src="https://github.com/user-attachments/assets/0ba51002-06f5-4725-8583-acdb6449fd02" />

For steps on how to circumvent this, please visit: [Help! "[OAuth Refresh Error] invalid_grant"](Help!-"[OAuth-Refresh-Error]-invalid_grant")

To change the account, base URL, or client ID:

1. Go to **File → Options and settings → Data source settings**.
2. Select the ADONIS/ADOIT data source.
3. Choose **Clear Permissions**.
4. Connect again with the correct parameters and account.

This guide covers Power BI Desktop. Refreshing a custom connector through Power BI Service may additionally require an on-premises data gateway and organization-specific connector deployment; coordinate that setup with the Power BI administrator.

## Troubleshooting

### No repositories or classes are shown

- Confirm that the signed-in user can open a repository in the product.
- Confirm that Repository read/search and Metamodel read REST scenarios are enabled.
- Only visible, non-abstract classes appear in the repository/class Navigator.

### A class exists but no data is returned

The selected repository may contain no instances of that class, or the signed-in user may not have permission to read them. The connector returns an informational preview for an empty class.

### An attribute or relation name is rejected 

Use the matching table in **Relation and Attribute Names** and copy the technical name exactly. Customer-specific metamodels can rename or add fields.

### OAuth login fails

See [Configure OAuth 2.0](OAuth-2.0), especially the client type, client ID, redirect URI, and REST scenario settings.
