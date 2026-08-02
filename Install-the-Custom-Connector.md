# Install the custom connector

The custom connector is distributed as `BOCADONISADOITConnector.mez`. Install it for the Windows user who runs Power BI Desktop.

## 1. Download the connector

1. Open the [latest ConnectForPowerBI release](https://github.com/BOC-Group/ConnectForPowerBI/releases/latest).
2. Expand **Assets** if necessary.
3. Download `BOCADONISADOITConnector.mez`.
4. Keep only one active copy/version of this connector in the Power BI custom connector folder.

> **IMAGE PLACEHOLDER — Release download:** Add a screenshot of the GitHub release assets with `BOCADONISADOITConnector.mez` highlighted.

## 2. Locate the Power BI custom connector folder

The connector belongs in the current user's Documents folder:

```text
[Documents]\Power BI Desktop\Custom Connectors
```

The Documents folder may be redirected to OneDrive or another managed location. The following PowerShell commands show the effective location:

```powershell
$documents = [Environment]::GetFolderPath('MyDocuments')
Join-Path $documents 'Power BI Desktop\Custom Connectors'
```

Create the `Custom Connectors` folder if it does not exist, then copy `BOCADONISADOITConnector.mez` into it.

> **IMAGE PLACEHOLDER — Connector folder:** Add a File Explorer screenshot showing `BOCADONISADOITConnector.mez` in the correct `Custom Connectors` folder.

## 3. Allow the connector in Power BI Desktop

1. Open Power BI Desktop.
2. Go to **File → Options and settings → Options → Security**.
3. Under **Data Extensions**, select **(Not Recommended) Allow any extension to load without validation or warning**.
4. Select **OK**.
5. Close every Power BI Desktop window and start Power BI Desktop again.

We aim to make this step unnecessary in the future by making this Connector Microsoft certified.

> **IMAGE PLACEHOLDER — Data Extensions security:** Add a screenshot showing the Power BI **Security → Data Extensions** setting.

Microsoft documents the folder and security setting in [Connector extensibility in Power BI](https://learn.microsoft.com/power-bi/connect-data/desktop-connector-extensibility).

## 4. Verify the installation

1. In Power BI Desktop, select **Home → Get data → More**.
2. Search for `BOC`, `ADONIS`, or `ADOIT`.
3. Verify that **BOC ADONIS/ADOIT Connector** appears.

> **IMAGE PLACEHOLDER — Get Data dialog:** Add a screenshot showing **BOC ADONIS/ADOIT Connector** in the Get Data dialog.

Continue with [Load data in Power BI](Using-the-Custom-Connector).

## Update the connector

1. Close all Power BI Desktop windows.
2. Replace the existing `.mez` file with the new release.
3. Ensure there is only one `BOCADONISADOITConnector.mez` in the custom connector folder and remove any superseded connector package.
4. Restart Power BI Desktop.

If Power BI still appears to use an old version, clear the Power BI cache under **File → Options and settings → Options → Data Load** and restart Power BI Desktop.

The renamed connector has a new technical data-source identity. Reports created with a previous connector identity may need their source query recreated with **BOC ADONIS/ADOIT Connector**, followed by a fresh OAuth sign-in.

## Troubleshooting

### The connector is not listed

- Confirm that the file is in the effective Documents folder, including a possible OneDrive redirection.
- Confirm that the filename ends in `.mez` and was not saved as `.mez.zip`.
- Check the **Data Extensions** security setting.
- Fully restart Power BI Desktop.

### Power BI reports an uncertified connector

This is expected for an unsigned build. Enable the unsigned-extension setting only if you trust the downloaded file, or ask your administrator for a signed build and its certificate trust instructions.
