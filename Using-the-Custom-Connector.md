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


> **IMAGE PLACEHOLDER — Product sign-in:** Add a screenshot of the product login page without credentials.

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

> **IMAGE PLACEHOLDER — Repository class function:** Add a screenshot showing a repository, a readable class name, the comma-separated A/R input, and **Invoke**.

### Relation and Attribute Names

Contains one `- A/R` mapping table per visible, non-abstract class. These tables are built recursively from the class notebook and map readable display names to the technical names expected by the loading functions.

Use this folder when you do not know a customer's configured technical attribute or relation name:

1. Open the matching `Class name - A/R` table.
2. Find the required attribute or relation by its display name.
3. Copy its **Technical Name**.
4. Paste it into the class function's comma-separated input.

> **IMAGE PLACEHOLDER — A/R mapping:** Add a screenshot showing the Kind, Technical Name, and Display Name columns in an `- A/R` table.

### Functions

Contains reusable functions for technical classes, relation tables, repository/class discovery, notebook field discovery, and saved searches. See the [Function reference](Functions) for all parameters.

## 5. Load a class table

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

> **IMAGE PLACEHOLDER — Class preview:** Add a screenshot showing a result table with `ID`, `Type`, and `Name` first and additional fields after them.

Power BI creates an M query for the invoked function. You can later reopen Power Query and edit the comma-separated argument in the formula bar or Advanced Editor to add or remove fields.

## 6. Load a relation table

Use **Functions → Load Relation Table** when the Power BI model needs a bridge table between two classes.

Provide:

- Source class technical name.
- Relation technical name.
- Target class technical name.
- Direction: `BOTH`, `INCOMING`, or `OUTGOING`.
- Optional repository ID. Leave empty to use the first available repository.

Invoke and load the result, then create relationships from the bridge table's IDs to the `ID` columns in the two class tables.

> **IMAGE PLACEHOLDER — Relation function:** Add a screenshot of the Load Relation Table parameter form.

> **IMAGE PLACEHOLDER — Power BI model:** Add a Model view screenshot showing two class tables connected through the relation/bridge table.

## 7. Load a saved search

1. Open **Functions → List Saved Searches**.
2. Enter a repository ID if necessary and select a scope: `ALL`, `OWN`, or `PUBLISHED`.
3. Invoke the function and copy the **Saved Search ID**.
4. Open **Functions → Execute Saved Search**.
5. Paste the saved search ID.
6. Optionally enter a repository ID and additional comma-separated attributes or relations.
7. Keep **Include saved-query columns** set to `true` to include the columns configured in the saved search.
8. Invoke and load the result.

The connector requests results in pages of up to 1,000 rows and combines all pages automatically. Its output starts with `ID`, `Type`, and `Name`, followed by the saved and additionally requested attributes and relations.

> **IMAGE PLACEHOLDER — Saved search list:** Add a screenshot showing List Saved Searches and the Saved Search ID column.

> **IMAGE PLACEHOLDER — Execute saved search:** Add a screenshot showing the Execute Saved Search parameters and a flattened result preview.

## 8. Refresh and change credentials

Use **Home → Refresh** to retrieve current data with the saved connection credentials.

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
