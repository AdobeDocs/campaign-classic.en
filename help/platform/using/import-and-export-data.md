---
product: campaign
title: Import and export data
description: Find the Campaign v8 pages that describe imports and exports, and the information that is specific to on-premise and hybrid deployments
feature: Monitoring
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 2cbf3f2b-515c-4aef-80c7-b26a76d7f434
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
---

# Import and export data {#import-and-export-data}

Campaign lets you load data from files into the database and extract data from it. You can run one-shot jobs with the import and export assistants, or automate them in workflows.

>[!NOTE]
>
>As part of the transition from Campaign v7 to v8, the Campaign Classic documentation set has been streamlined and reorganized. Common features are now available exclusively in the Campaign v8 documentation set. This page lists these pages and describes the information that is specific to on-premise and hybrid deployments.
>
>[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}

## Import and export in the Campaign v8 documentation {#v8-documentation}

* [Import and export data](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"} (Campaign v8 documentation): overview of all the import and export pages.
* [Use the import and export assistants](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (Campaign v8 documentation): configure an import or an export step by step, map the fields, reconcile the data and handle errors.
* [Import examples](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-operations-samples){target="_blank"} (Campaign v8 documentation): generic examples to import a list of recipients, add new records, update, insert and enrich data.
* [Monitor jobs execution](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/monitoring-jobs-execution){target="_blank"} (Campaign v8 documentation): track import and export jobs, read their logs and rejects, and understand their statuses.
* [Compress and encrypt files](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (Campaign v8 documentation): zip and encrypt the files you export, and unzip and decrypt the files you import.
* [SFTP server best practices](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (Campaign v8 documentation): use the SFTP server safely and troubleshoot connection issues.
* [Import and export best practices](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-export-best-practices){target="_blank"} (Campaign v8 documentation): keep your data consistent and avoid common errors.

## Specific to on-premise and hybrid deployments {#on-premise-hybrid}

### Install the compression and encryption utilities {#install-utilities}

If your installation of Adobe Campaign is on premise, install the utility you want to use (for example GPG or GZIP) as well as the necessary keys (encryption key) on the application server. Then follow the steps described in [Compress and encrypt files](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (Campaign v8 documentation).

### Configure the pre-processing commands {#preprocessing-commands}

If you are working with a hybrid deployment, you can configure the pre-processing commands used to unzip or decrypt files directly from the server configuration file (serverConf.xml). [Learn how to configure pre-processing commands in the server configuration file](../../installation/using/the-server-configuration-file.md#preprocesscommand).

### Control Panel requirements {#control-panel}

To manage GPG keys or monitor your SFTP server storage with the Control Panel, your instance must be upgraded with the [latest GA build](../../rn/using/rn-overview.md). Learn how to check your version in [this section](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version).

To decrypt files with a key generated in the Control Panel, your instance must also be hosted on AWS. To check if your instance is hosted on AWS, follow the steps detailed in [this page](https://experienceleague.adobe.com/docs/control-panel/using/faq.html){target="_blank"}.

### Troubleshoot the "Couldn't resolve host name" error {#resolve-host-name}

When a file transfer fails with the "Couldn't resolve host name" error, the session logs and the allowlist checks are described in [SFTP server best practices](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (Campaign v8 documentation). In addition, if you can access the Adobe Campaign server, check the following:

1. Check if the server name has been added into the local DNS server.
1. If yes, run the following command on the Adobe Campaign server to get the IP address:

    `nslookup <server domain name>`

    This confirms that the FTP server is working and reachable from the Adobe Campaign application server.

1. Run the tracert and telnet commands from the Adobe Campaign server to the SFTP server to see if there are any connection issues.
