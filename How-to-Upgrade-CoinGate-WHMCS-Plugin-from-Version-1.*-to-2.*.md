⚠️ Important:
If you are upgrading the CoinGate plugin from version 1.* to 2.*, whether together with or separately from a WHMCS system upgrade, it is critical to follow the instructions below.

Failure to do so may result in the following error after the upgrade:

```
Auth Token is not valid
```

This error indicates that the plugin has not been properly updated, and may lead to incorrect functionality or failed payment processing.
To avoid such issues, please carefully follow the steps below.

### 1. Connect to Your WHMCS Server

Use FTP or SFTP to connect to the server where WHMCS is installed.

### 2. Remove the Old Plugin

Delete the following files and directories from your WHMCS installation:
- gateways/CoinGate/ (entire directory)
- gateways/coingate.php
- gateways/callback/coingate.php

### 3. Download the Latest Plugin Version

Download the latest release from the GitHub repository: https://github.com/coingate/whmcs-plugin/releases

### 4. Upload the New Plugin Files

- Extract the downloaded .zip file.
- Upload all contents of the extracted gateways/ directory to your WHMCS gateways/ directory, replacing any old files.

### 5. Configure CoinGate in WHMCS

1. Log in to your WHMCS admin panel.
2. Navigate to Setup > Payments > Payment Gateways.
3. Click the All Payment Gateways tab.
4. Find and select CoinGate from the list.
5. In the CoinGate configuration panel, provide the following:
- API Credentials (Auth Token).
- Fill in any other fields according to your preferences.
6. Click Save Changes.