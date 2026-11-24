---
product: campaign
title: Migrate to the Adobe Analytics 2.0 API
description: Campaign Classic - Adobe Analytics 2.0 API migration guide
feature: Technote, Analytics Integration
hide: true
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: ab81f6c3-9317-564f-af92-6670a8784294
    internal-label: Technote
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
---
# Migrate to the Adobe Analytics 2.0 API {#analytics-2-migration}

Adobe Analytics 1.4 APIs are [reaching end-of-life](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol){target="_blank"}. The [Web Analytics connector](../../integrations/using/gs-aa.md) that links your Campaign instance to Adobe Analytics relies on these APIs, so you need to upgrade to a build that uses the new Analytics 2.0 APIs to keep the integration running.

>[!CAUTION]
>
>Upgrading re-imports the two built-in technical workflows that power the connector, [!UICONTROL webAnalyticsSendMetrics] and [!UICONTROL webAnalyticsGetWebEvents] (see the [Web Analytics workflows reference](https://experienceleague.adobe.com/en/docs/campaign/automation/workflows/introduction/wf-type/technical-workflows){target="_blank"} (Campaign v8 documentation) for what each one does). Any customization you made on top of these workflows is overwritten by the re-import. Avoid modifying these built-in workflows directly — build your customization in a separate custom workflow instead, so future upgrades don't overwrite it. The upgrade also updates the built-in Analytics JavaScript files: if any of your custom workflows reference these files, they will break and need to be adapted to the new code.

## Are you impacted? {#are-you-impacted}

You are impacted if your instance uses the [!UICONTROL Web Analytics] external account for any of the following:

* Sending email campaign indicators and attributes to Adobe Analytics as metrics.
* Sending classification data to Adobe Analytics.
* The remarketing flow (identifying converted contacts after a campaign).
* A [!UICONTROL Web Analytics] external account you plan to configure for the first time.

Not sure which of these apply to you? Check which of the technical workflows above are active on your instance, and review your [!UICONTROL Web Analytics] external account configuration in [!UICONTROL Administration > Platform > External accounts] (see [Web Analytics external account](../../installation/using/external-accounts.md#web-analytics-external-account)).

## How to migrate {#how-to-migrate}

If you are on an **Adobe-hosted** instance, Adobe handles the SFTP provisioning, IP allow-listing, and key configuration for you as part of the upgrade — you only need to validate your use cases once the new build is live.

If you are on an **on-premise or hybrid** deployment, complete the following steps.

1. [Upgrade your Campaign environment](../../production/using/build-upgrade.md) to a build that includes the Adobe Analytics 2.0 changes. You can confirm which build you are running from [!UICONTROL Help > About...] (see [how to check your Campaign version](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)).
1. Review which of the use cases above apply to your instance, since the next step depends on it.
1. If you use the remarketing flow, the [!UICONTROL webAnalyticsFindConverted] workflow needs a dedicated SFTP channel to exchange data with Adobe Analytics 2.0. Set this up as follows; otherwise, skip to the next step.
   1. Provision an SFTP server for the instance using key-based authentication, following the same [SFTP server best practices](../../platform/using/import-and-export-data.md) you'd apply to any other external SFTP integration. Adobe provides a [sample SFTP setup script](https://experience.adobe.com/#/downloads/content/software-distribution/en/campaign.html?package=/content/software-distribution/en/details.html/content/dam/campaign/public/setup_sftp.zip){target="_blank"} to help you get started.
   1. Register that server's connection details in Adobe Analytics by running the script delivered with the new build:

      ```
      nlserver javascript -instance:<instance_name> -arg:host=<sftp_host_url>#user=<sftp_user> -file <path_to_the_file>/aaremarketingLocation.js
      ```

      Example:

      ```
      nlserver javascript -instance:test_mkt_stage2 -arg:host=test-mkt-stage1.campaign.adobe.com#user=test -file ./nl6/datakit/nms/eng/js/aaremarketingLocation.js
      ```

   1. Allow-list Adobe Analytics on your SFTP server, since remarketing exports are only ever initiated from a fixed set of Adobe IP ranges:
      * [Look up the current Adobe Analytics data collection IP addresses](https://experienceleague.adobe.com/en/docs/core-services/interface/data-collection/ip-addresses){target="_blank"} and add them to your SFTP server's allow list. FTP-based Analytics exports (including data feeds) only originate from IPv4 addresses in the London, Oregon, and Singapore regions.
      * [Retrieve the Adobe Analytics public key](https://experienceleague.adobe.com/en/docs/experience-cloud-kcs/kbarticles/ka-18141){target="_blank"} and add it to the `authorized_keys` file on your SFTP server so Analytics can authenticate.
1. Enable the `FEATUREFLAG_USE_ANALYTICS_20_API` feature flag on your instance by creating or setting the `longvalue` of the option to `1` in [!UICONTROL xtkOption], under **[!UICONTROL Administration] > [!UICONTROL Platform] > [!UICONTROL Options]** in the Campaign Explorer tree. This step is required regardless of which use case above applies to you.
1. Validate the migration by exercising each use case that applies to your instance (send a test campaign, check that indicators land in Analytics, and confirm remarketing data if applicable) before decommissioning any old connectivity.

## Setting up a new Web Analytics external account {#setting-up-a-new-web-analytics-external-account}

The following applies whether your instance is Adobe-hosted or on-premise/hybrid.

If you are configuring the [!UICONTROL Web Analytics] external account for the first time rather than migrating an existing one, follow the [external account setup steps](../../installation/using/external-accounts.md#web-analytics-external-account) and the [connector getting-started guide](../../integrations/using/gs-aa.md).

Because Analytics 2.0 introduces new classification handling, you also need to create a classification set in Adobe Analytics before your external account can pick up your report suite's classification data. This is a new step: create it after configuring your Conversion variables and Success events, and before configuring the external account in Campaign.

To create your classification set:

1. From the [!DNL Adobe Analytics] top menu bar, select **[!UICONTROL Components]** > **[!UICONTROL Classification sets]**, then click **[!UICONTROL New]**.

   ![](assets/analytics-classification-set-menu.png)

1. In the **[!UICONTROL Add New Classification Set]** dialog:

   ![](assets/analytics-classification-set-dialog.png)

   * Enter a **[!UICONTROL Name]** for the classification set.
   * Set the **[!UICONTROL Type]** to **[!UICONTROL Primary]**.
   * In **[!UICONTROL Job notifications]**, choose who should be notified on success or failure of the classification set jobs, and provide the corresponding email addresses.
   * In **[!UICONTROL Subscriptions]**, select your report suite and the conversion variable you created for the internal campaign name in the previous step.

1. Click **[!UICONTROL Save]**.

This classification set will be automatically discovered by Campaign when you configure your external account in the next step. For more information on classification sets, refer to the [Adobe Analytics documentation](https://experienceleague.adobe.com/en/docs/analytics/components/classifications/sets/create-set){target="_blank"}.

## Need help? {#need-help}

If you run into issues during the migration, contact [Adobe Customer Care](https://helpx.adobe.com/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html){target="_blank"}.
