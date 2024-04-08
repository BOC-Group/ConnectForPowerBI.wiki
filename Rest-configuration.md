When configuring ADOIT for ConnectForPowerBI, you have two user-friendly authentication options to choose from. Let’s look at what these options are and how you can set them up:

### Option 1: Basic Authentication
This is the straightforward method where you use your existing ADOIT credentials to log in. It's simple and efficient, especially if you are familiar with ADOIT's interface.

- **How to Set It Up**: To enable Basic Authentication for your users, you can follow the detailed steps in this guide: [Enable Basic Authentication](https://docs.boc-group.com/adoit/en/docs/16.0/administration_manual/lbm-000000/?_gl=1*1iafyc7*_gcl_au*MTIxOTQwMzQ2NC4xNzA1OTI5MzA0*_ga*MTk3OTAyMDQwMi4xNzA1OTI5MzA0*_ga_JS2NDPDBD8*MTcwNTk1OTE4OS4yLjEuMTcwNTk1OTI0Ni4wLjAuMA..&_ga=2.156155902.437426613.1705929305-1979020402.1705929304#libcs-L7000). This documentation will guide you through the process step by step.

### Option 2: OAuth
If you prefer a more secure considered method, OAuth is your go-to option. It requires a bit more setup but offers enhanced security with the use of tokens. Note: If you want to update your data from PowerBI Service (Microsoft cloud) instead of PowerBI Desktop, you cant choose this option.

- **How to Set It Up**: For OAuth, you'll need to go through a different setup process. This involves using a "Client Credentials Flow". Here's a comprehensive guide to help you enable OAuth for your users: [Enable OAuth Authentication](https://docs.boc-group.com/adoit/en/docs/16.0/administration_manual/lbm-000000/?_gl=1*1iafyc7*_gcl_au*MTIxOTQwMzQ2NC4xNzA1OTI5MzA0*_ga*MTk3OTAyMDQwMi4xNzA1OTI5MzA0*_ga_JS2NDPDBD8*MTcwNTk1OTE4OS4yLjEuMTcwNTk1OTI0Ni4wLjAuMA..&_ga=2.156155902.437426613.1705929305-1979020402.1705929304#libcs-L8000).

   During this setup, remember to note down your scope name (configured in the admin toolkit) and your OAuth ID and secret (set up in the web admin page). These details are crucial for using the OAuth template effectively.

Choose the option that best fits your needs and follow the provided guides to set up your ADOIT authentication for ConnectForPowerBI. Happy analyzing!