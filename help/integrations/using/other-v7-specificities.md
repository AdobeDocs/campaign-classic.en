---
product: campaign
title: Other v7 integration specificities
description: Learn what applies only to Campaign v7 on-premise and hybrid deployments for the integrations that are also available in Campaign v8
feature: Integrations
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: 187621a5-98a5-4137-b448-3a17c1934003
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Other v7 integration specificities {#other-v7-specificities}

The following integrations are common to Campaign v7 and v8. They are documented in the [Campaign v8 documentation](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/integration){target="_blank"}. This page describes what applies only to on-premise and hybrid deployments.

## Experience Cloud Triggers {#triggers}

For more information on how to use this feature, refer to the [Campaign v8 documentation](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-triggers){target="_blank"}.

Here are the specificities for on-premise and hybrid deployments:

* To implement Experience Cloud Triggers, update the authentication type to the Developer console project in the configuration file **config-&lt;instance-name&gt;.xml**, then run a `config -reload` and restart the pipelined process:

  ```
  <pipelined ... authType="imsJwtToken"  ... />
  ```

* After you configure the pipeline option, restart the pipelined process for the changes to take effect:

  ```
  nlserver restart pipelined@instance
  ```

* If the pipelined process fails with the error "No task corresponds to the mask pipelined@instance", your version of Adobe Campaign does not support the pipeline. Check if the pipelined element is present in the configuration file. If not, upgrade to Campaign 20.3 / Gold Standard 11, or higher.
* If the pipelined process fails with the error "the subject must be a valid organization or client", check that the Organization ID (ImsOrgId) is set in the **serverConf.xml** file. Also check if an empty Organization ID in the instance configuration file overrides the default one. If so, remove it.

## Adobe Experience Manager {#aem}

For more information on how to use this feature, refer to the [Campaign v8 documentation](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-aem){target="_blank"}.

Here are the specificities for on-premise and hybrid deployments:

We strongly recommend creating a security zone dedicated to AEM. For more on this, refer to the [Installation guide](../../installation/using/security-zones.md). To allow Adobe Experience Manager to connect to Adobe Campaign via login and password, open the **serverConf.xml** configuration file, access the **allowUserPassword** attribute of the selected security zone and set it to **true**.

## Assets {#assets}

For more information on how to use this feature, refer to the [Campaign v8 documentation](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}.

Here are the specificities for on-premise and hybrid deployments:

In the context of an Adobe Campaign on-premise environment, the integration with Assets is not available, unless AEM Assets is also on-premise.

Assets shared from Adobe Experience Cloud can be used in your emails and landing pages as follows:

1. Create a new email or a new landing page.

   If you use assets from Adobe Experience Manager assets library, use a delivery template created when [configuring the integration](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets#integrating-with-aem-assets){target="_blank"} (Campaign v8 documentation).

   If you do not have this specific template, make sure that in the delivery **Properties**, the **[!UICONTROL Content editing mode]** (**[!UICONTROL Advanced]** tab) is set to **DCE** and that the AEM external account that you want to use for accessing your AEM Assets resource library is provided.

1. In the editing window, select the option to add an image:

    * If you are using the [standard editing mode](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-the-email-content.html#adding-images){target="_blank"}, select **[!UICONTROL Image]** > **[!UICONTROL Select a shared asset]**.
    
      ![](assets/dam_insert_image_standard.png)

    * If you are using the [advanced editing mode](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/content/editing-html-content/about-campaign-html-editor){target="_blank"} (Campaign v8 documentation) (DCE), go to an image block, then via the contextual menu, select **[!UICONTROL Select a shared asset]**.
    
      ![](assets/dam_insert_image_dce.png)

      >[!NOTE]
      >
      >You cannot insert shared images from Adobe Campaign in [web access](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"} (Campaign v8 documentation) when using the DCE.

1. In the selection window that opens, select an image, then confirm.

   The available images either come from your Adobe Experience Cloud library, or your AEM Assets library, depending on how your Adobe Campaign instance is configured. Refer to the [Configuring access to Assets](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"} (Campaign v8 documentation) section.

   ![](assets/dam_shared_image_selection.png)

>[!NOTE]
>
>If you use the integration with Adobe Target, you can use a shared image as a default image. Refer to [this page](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-at){target="_blank"} (Campaign v8 documentation).

## Adobe Target {#target}

For more information on how to use this feature, refer to the [Campaign v8 documentation](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}.

Here are the specificities for on-premise and hybrid deployments:

As a hosted or hybrid customer, reach out to your Adobe representative to configure the integration with Adobe Target. The steps below apply to on-premise customers only.

This integration requires:

* [!DNL Adobe CX Enterprise] and Adobe Target organizations
* An Adobe Target rawbox specified to establish the connection with Adobe Campaign

To configure this integration in Adobe Campaign, follow the steps below:

1. Install the **[!UICONTROL Integration with the Adobe Experience Cloud]** built-in package. [Learn more](../../platform/using/working-with-data-packages.md#installing-a-standard-package)

    This package gives you access to the shared assets via Digital Asset Manager.

1. Enable connection via IMS (Adobe ID connection service) to use images shared via Adobe Experience Cloud in your emails. [Learn more](../../integrations/using/about-adobe-id.md)
1. Browse to **[!UICONTROL Administration > Platform > Options]** to configure the server and organization (Tenant) options for Adobe Target:

   ![](assets/tar_options.png)

    * **[!UICONTROL TNT_EdgeServer]**: Adobe Target server used for the integration. This option is already selected by default. This value corresponds to the Adobe Target **[!UICONTROL Domain Server]**, followed by the value **/m2**. For example: **tt.omtrdc.net/m2**.
    * **[!UICONTROL TNT_TenantName]**: Adobe Target Organization name. This value corresponds to the name of the Adobe Target **[!UICONTROL Client]**.

>[!CAUTION]
>
>For hybrid and hosted architectures, these options must be set on all servers, including the [mid-sourcing server](../../installation/using/mid-sourcing-server.md) and the [execution instance](../../message-center/using/configuring-instances.md#execution-instance).

## Audience sharing {#audience-sharing}

For more information on how to use this feature, refer to the [Campaign v8 documentation](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences){target="_blank"}.

Here are the specificities for on-premise and hybrid deployments:

Before you submit a request to Adobe for the audience sharing integration, make sure that Adobe Identity Management System (IMS) is enabled on your system. [Learn more](../../integrations/using/about-adobe-id.md).
