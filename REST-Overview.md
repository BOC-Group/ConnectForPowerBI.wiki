### Security
<table>
  <tr>
    <th>Basic Auth</th>
    <th>OAuth 2.0 (client credentials)</th>
  </tr>
  <tr>
    <td><b>MUST</b> be used with HTTPS</td>
    <td><b>MUST</b> be used with HTTPS</td>
  </tr>
  <tr>
    <td>Username & Password is stored <b>encrypted</b> on the users machine</td>
    <td>ID & Secret is stored in <b>plain text</b> in the .pbix file</td>
  </tr>
</table>

### Scope
<table>
  <tr>
    <th>Basic Auth</th>
    <th>OAuth 2.0 (client credentials)</th>
  </tr>
  <tr>
    <td>Queries are executed through the <b>user</b></td>
    <td>Queries are execute throught the <b>technical user</b> of the scope</td>
  </tr>
  <tr>
    <td>Can only access objects his <b>user</b> is authorized to</td>
    <td>Can only access objects the <b>technical user</b> is authorized to</td>
  </tr>
</table>

When configuring ADOIT/ADONIS for ConnectForPowerBI, you have two user-friendly authentication options to choose from. Let’s look at what these options are and how you can set them up:

### Option 1: Basic Authentication
This is the straightforward method where you use your existing ADOIT/ADONIS credentials to log in. It's simple and efficient, especially if you are familiar with the interface of ADOIT or ADONIS.

To enable Basic Authentication for your users, please refer to one of these guides corresponding to your product and the version you are using:

* [ADOIT 17.0 or later & ADONIS 16.0 or later][restBasicAuthWebATK]
* [[Legacy] ADOIT 15.x.x and 16.x.x][restBasicAuthATK]
* [[Legacy] ADONIS 14.x.x and 15.x.x][restBasicAuthATK]

### Option 2: OAuth 2.0 (client credentials flow)
To enable OAuth 2.0 for your users, please refer to one of these guides corresponding to your product and the version you are using:

Note: If you want to update your data from PowerBI Service (Microsoft cloud) instead of PowerBI Desktop, you cant choose this option.

* [ADOIT 17.0 or later & ADONIS 16.0 or later][restOAuthWebATK]
* [[Legacy] ADOIT 15.x.x and 16.x.x][restOAuthATK]
* [[Legacy] ADONIS 14.x.x and 15.x.x][restOAuthATK]

### Disclaimer
The template and instructions are provided "as is" and "as available," with BOC-Group assuming no liability for the information provided herein. Users are responsible for configuring communication and authentication between Power BI and ADOIT/ADONIS in compliance with their organization’s guidelines and security requirements. We strongly advise consulting with IT and security professionals to verify compatibility and safeguard sensitive information.

In case one considers OAuth 2.0 authentication to work with the template Microsoft recommends that the Data Connectors should not use confidential secrets in their OAuth 2.0 flows, as users may inspect the extension or network traffic to learn the secret. You can learn more [here](https://learn.microsoft.com/en-us/power-query/handling-authentication).

[restBasicAuthATK]: https://github.com/BOC-Group/ConnectForPowerBI/wiki/[Legacy]-Basic-Auth
[restBasicAuthWebATK]: https://github.com/BOC-Group/ConnectForPowerBI/wiki/Basic-Auth
[restOAuthATK]: https://github.com/BOC-Group/ConnectForPowerBI/wiki/[Legacy]-OAuth
[restOAuthWebATK]: https://github.com/BOC-Group/ConnectForPowerBI/wiki/OAuth