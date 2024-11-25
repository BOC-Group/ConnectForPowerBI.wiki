When configuring ADOIT for ConnectForPowerBI, you have two user-friendly authentication options to choose from. Let’s look at what these options are and how you can set them up:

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
    <td>Username & Password is stored encrypted on the users machine</td>
    <td>ID & Secret is stored in plain text in the .pbix file</td>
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
    <td>Can only access objects his user is authorized to</td>
    <td>Can only access objects the technical user is authorized to</td>
  </tr>
</table>

### Option 1: Basic Authentication
This is the straightforward method where you use your existing ADOIS/ADOIT credentials to log in. It's simple and efficient, especially if you are familiar with ADOIT's interface.

To enable Basic Authentication for your users, you can follow the detailed steps in this guide:

[ADOIT 17.x.x Basic Authentication](https://docs.boc-group.com/adoit/en/docs/16.0/administration_manual/lbm-000000/?_gl=1*1iafyc7*_gcl_au*MTIxOTQwMzQ2NC4xNzA1OTI5MzA0*_ga*MTk3OTAyMDQwMi4xNzA1OTI5MzA0*_ga_JS2NDPDBD8*MTcwNTk1OTE4OS4yLjEuMTcwNTk1OTI0Ni4wLjAuMA..&_ga=2.156155902.437426613.1705929305-1979020402.1705929304#libcs-L7000)

[ADOIT 15.x.x and 16.x.x Basic Authentication](https://docs.boc-group.com/adoit/en/docs/15.0/administration_manual/lbm-000000/?_gl=1*1iafyc7*_gcl_au*MTIxOTQwMzQ2NC4xNzA1OTI5MzA0*_ga*MTk3OTAyMDQwMi4xNzA1OTI5MzA0*_ga_JS2NDPDBD8*MTcwNTk1OTE4OS4yLjEuMTcwNTk1OTI0Ni4wLjAuMA..&_ga=2.156155902.437426613.1705929305-1979020402.1705929304#libcs-L7000)

[ADONIS 16.x.x Basic Authentication](https://docs.boc-group.com/adoit/en/docs/16.0/administration_manual/lbm-000000/?_gl=1*1iafyc7*_gcl_au*MTIxOTQwMzQ2NC4xNzA1OTI5MzA0*_ga*MTk3OTAyMDQwMi4xNzA1OTI5MzA0*_ga_JS2NDPDBD8*MTcwNTk1OTE4OS4yLjEuMTcwNTk1OTI0Ni4wLjAuMA..&_ga=2.156155902.437426613.1705929305-1979020402.1705929304#libcs-L7000)

[ADONIS14.x.x and 15.x.x Basic Authentication](https://docs.boc-group.com/adonis/en/docs/15.0/administration_manual/lbm-000000/?_gl=1*1iafyc7*_gcl_au*MTIxOTQwMzQ2NC4xNzA1OTI5MzA0*_ga*MTk3OTAyMDQwMi4xNzA1OTI5MzA0*_ga_JS2NDPDBD8*MTcwNTk1OTE4OS4yLjEuMTcwNTk1OTI0Ni4wLjAuMA..&_ga=2.156155902.437426613.1705929305-1979020402.1705929304#libcs-L7000)

### Option 2: OAuth (client credentials flow)
To enable OAuth for your users, you can follow the detailed steps in this guide:
Note: If you want to update your data from PowerBI Service (Microsoft cloud) instead of PowerBI Desktop, you cant choose this option.


[ADOIT 17.x.x OAuth](https://docs.boc-group.com/adoit/en/docs/17.0/admin_page/compset-00000/#compset-R7000)

[ADOIT 15.x.x and 16.x.x OAuth](https://docs.boc-group.com/adoit/en/docs/16.0/administration_manual/lbm-000000/?_gl=1*1iafyc7*_gcl_au*MTIxOTQwMzQ2NC4xNzA1OTI5MzA0*_ga*MTk3OTAyMDQwMi4xNzA1OTI5MzA0*_ga_JS2NDPDBD8*MTcwNTk1OTE4OS4yLjEuMTcwNTk1OTI0Ni4wLjAuMA..&_ga=2.156155902.437426613.1705929305-1979020402.1705929304#libcs-L8000)

[ADONIS 16.x.x OAuth](https://docs.boc-group.com/adonis/en/docs/16.0/admin_page/compset-00000/#compset-R7000)

[ADONIS14.x.x and 15.x.x OAuth](https://docs.boc-group.com/adonis/en/docs/15.0/administration_manual/lbm-000000/?_gl=1*1iafyc7*_gcl_au*MTIxOTQwMzQ2NC4xNzA1OTI5MzA0*_ga*MTk3OTAyMDQwMi4xNzA1OTI5MzA0*_ga_JS2NDPDBD8*MTcwNTk1OTE4OS4yLjEuMTcwNTk1OTI0Ni4wLjAuMA..&_ga=2.156155902.437426613.1705929305-1979020402.1705929304#libcs-L8000)

### Disclaimer
The template and instructions are provided "as is" and "as available," with BOC assuming no liability for the information provided herein. Users are responsible for configuring communication and authentication between Power BI and ADONIS in compliance with their organization’s guidelines and security requirements. We strongly advise consulting with IT and security professionals to verify compatibility and safeguard sensitive information.

In case one considers OAuth authentication to work with the template Microsoft recommends that the Data Connectors should not use confidential secrets in their OAuth flows, as users may inspect the extension or network traffic to learn the secret. You can learn more [here](https://learn.microsoft.com/en-us/power-query/handling-authentication).