# Connect for Power BI

Connect for Power BI is a Power BI custom connector for reading ADONIS and ADOIT data through the REST 4.0 API.

The connector provides a Navigator in Power BI. Report authors can select a repository, discover the available classes, choose only the attributes and relations they need, execute saved searches, and load the result as Power BI tables. The connector handles REST calls, paging, and OAuth authentication.

## Start here

1. An administrator [enables REST and configures an OAuth 2.0 public client](OAuth-2.0).
2. Each report author [downloads and installs the `.mez` custom connector](Install-the-Custom-Connector).
3. In Power BI Desktop, the author selects **BOC ADONIS/ADOIT Connector**, enters the product base URL, and signs in with their normal product account.
4. The author uses the Navigator and its functions to [select and load data](Using-the-Custom-Connector).

> **IMAGE PLACEHOLDER — Process overview:** Add a simple overview showing: Download `.mez` → install connector → Get Data → OAuth login → select repository/class → Load or Transform Data.

## Authentication and security

This process supports OAuth 2.0 Authorization Code Flow only. The connector is registered as a public client and uses PKCE with `S256`; it does not contain or request a client secret. REST requests run in the context of the user who signs in, so Power BI can only read repositories and content available to that user.

Always use HTTPS for the product base URL.

Basic Authentication, OAuth Client Credentials, technical-user scopes, and the old copied Power Query function/template process are no longer part of this guide.

## Requirements

- Power BI Desktop on Windows.
- An ADONIS or ADOIT version that supports REST 4.0 and OAuth 2.0 Authorization Code Flow for public clients with PKCE `S256`.
- A configured OAuth client and enabled REST read scenarios.
- A product user with access to the required repositories and objects.

## Main capabilities

- Browse all repositories available to the signed-in user.
- Browse visible, non-abstract metamodel classes with readable class names.
- Load selected attributes and relations instead of fetching every field.
- Discover technical attribute and relation names from the class notebook.
- Build relation tables for Power BI models.
- List and execute saved searches with automatic paging.
- Return `ID`, `Type`, and `Name` first, followed by the requested attributes and relations.

## Further reading

- [Install the custom connector](Install-the-Custom-Connector)
- [Configure OAuth 2.0](OAuth-2.0)
- [Load data in Power BI](Using-the-Custom-Connector)
- [Function reference](Functions)
- [REST and authentication overview](REST-Overview)
