# REST and authentication overview

The Power BI custom connector uses the ADONIS/ADOIT REST 4.0 API and OAuth 2.0 Authorization Code Flow.

## Supported process

| Area | Current connector process |
|---|---|
| Authentication | OAuth 2.0 Authorization Code Flow |
| Client type | Public client |
| PKCE | `S256` |
| User context | The interactively signed-in product user |
| Client ID | `PowerBIID` by default; configurable in the Power BI connection dialog |
| Redirect URI | `https://oauth.powerbi.com/views/oauthredirect.html` |
| Client secret | Not used |
| REST version | 4.0 |
| Transport | HTTPS required |

Basic Authentication and OAuth Client Credentials are not supported by the custom connector process documented in this wiki.

## Request flow

1. Power BI opens the product `/oauth2/authorize` endpoint.
2. The user signs in and grants access to the configured public client.
3. The connector exchanges the authorization code through `/oauth2/token`, including the PKCE verifier.
4. The connector sends REST 4.0 requests with the returned bearer token.
5. The product applies the signed-in user's normal repository and content permissions.

> **IMAGE PLACEHOLDER — OAuth/REST sequence:** Add a sequence diagram showing Power BI Desktop, the OAuth endpoints, the user login, and the REST 4.0 API.

## Required REST access

Enable the product's Standard RESTful Services globally and allow the OAuth method to use the necessary read scenarios:

- Repository read APIs.
- Repository search APIs.
- Metamodel read APIs.

Only enable additional scenarios when a concrete report requires them. The connector is designed for reading data and does not require repository write APIs for its standard functions.

## Security notes

- Use HTTPS so credentials, authorization codes, and access tokens are encrypted in transit.
- The connector's results are limited by the signed-in user's permissions.
- Install custom connectors only from a trusted release source.

For setup instructions, see [Configure OAuth 2.0](OAuth-2.0). For current product-specific protocol documentation, see the [BOC Developer Portal](https://developer.boc-group.com/).
