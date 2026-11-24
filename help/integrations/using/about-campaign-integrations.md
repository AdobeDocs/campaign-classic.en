---
product: campaign
title: About Campaign integrations
description: Use other Adobe solutions and combine their different capabilities with Campaign
feature: Overview
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: ceb584da-bc97-4b71-9499-59df5e6d10c3
TQID: 'https://experienceleague.adobe.com/PUFoWjnwax8oHM3dH-FJDH7b26p4qNBMaJfm2qWGNz0'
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
# Get started with Adobe Campaign integrations {#about-campaign-integrations}

[!DNL Adobe CX Enterprise] is a comprehensive set of best-in-class, integrated solutions built on a common data platform with a common set of powerful solutions and apps.

Learn more about functional integrations available between Adobe Campaign and [!DNL CX Enterprise] solutions in [this page](https://experienceleague.adobe.com/en/docs/core-services/interface/administration/integrations){_blank}. 

The full list of Adobe solutions and apps services which can be integrated with Adobe Campaign, as well as associated documentation, is available in [this section](#experience-cloud-integrations).

>[!NOTE]
>
>As part of the transition from Campaign v7 to v8, the Campaign Classic documentation set has been streamlined and reorganized. Common features are now available exclusively in the Campaign v8 documentation set. To learn more about connecting Campaign with your solutions, refer to the [Campaign v8 documentation](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/integration){target=_blank}.
>
>[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/integration){target="_blank"}

>[!CAUTION]
>
>These integrations require to implement Adobe Identity Management System (IMS), to log in via an Adobe ID. [Learn more in this page](../../integrations/using/about-adobe-id.md).
>

## Linking your solutions {#working-with-experience-cloud-solutions}

Multiple solutions can be linked to [!DNL CX Enterprise]. The **organization** is the customer entity that enables an administrator to configure groups and users, and to control single sign-on (SSO) in [!DNL CX Enterprise]. The organization acts like a log-in company that spans all the [!DNL CX Enterprise] products and solutions. Most often, an organization is your company name. However, a company can have many organizations.

Organization management and linking [!DNL CX Enterprise] accounts are detailed in the [Adobe Experience Cloud help portal](https://experienceleague.adobe.com/en/docs/core-services/interface/administration/organizations){_blank}. 

## Identity and cookie management {#id-and-cookies}

When installing Adobe Campaign or integrating an existing installation with [!DNL CX Enterprise], the [Adobe Experience Cloud Identity Service](https://experienceleague.adobe.com/en/docs/id-service/using/home){_blank} is enabled. This service replaces the permanent cookie used first and foremost by Adobe Campaign for its tracking functionalities.

The Adobe Experience Cloud Identity Service (ID service) provides a universal, persistent ID that identifies your visitors across all the solutions in the [!DNL CX Enterprise].

A unique visitor ID will be assigned to recipients generating tracking logs. This ID will be saved in the **[!UICONTROL Requester UUID (@sourceID)]** field of the **[!UICONTROL nms:trackingLogRcp]** table. **The tracking data of recipients who existed before the visitor ID service was implemented will therefore no longer be usable**.

The ID will then be recognized by the other [!DNL CX Enterprise] solutions with the same CNAME. [Learn more](https://experienceleague.adobe.com/en/docs/id-service/using/reference/analytics-reference/cname){_blank}.

## [!DNL CX Enterprise] integrations {#experience-cloud-integrations}

The following tables provide access to available [!DNL CX Enterprise] integration documentation.

### Integrations common to v7 and v8 {#v8-documentation}

These integrations are common to Campaign v7 and v8. They are documented only in the Campaign v8 documentation. Information that applies only to on-premise and hybrid deployments is available in the pages linked in the table.

<table> 
 <thead> 
  <tr> 
   <th> Solutions &amp; Apps<br /> </th> 
   <th> Use cases<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Experience Manager</strong><br /> </td> 
   <td> Configure this integration to create email contents or forms mapped to the Adobe Campaign database directly in <strong>Adobe Experience Manager</strong>.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">Learn more</a> about Adobe Campaign - Adobe Experience Manager integration. See also <a href="other-v7-specificities.md#aem">on-premise and hybrid specifics</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Target</strong><br /> </td> 
   <td> Configure this integration to insert images that are dynamically computed by <strong>Adobe Target</strong> when the email created and sent by Adobe Campaign is opened.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-at" target="_blank">Learn more</a> about Adobe Campaign - Adobe Target integration. See also <a href="other-v7-specificities.md#target">on-premise and hybrid specifics</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Audience Manager</strong><br /> </td> 
   <td> Configure this integration to share audiences between the CX Enterprise solutions and apps that you use.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">Learn more</a> about Adobe Campaign - Adobe Audience Manager integrations. See also <a href="other-v7-specificities.md#audience-sharing">on-premise and hybrid specifics</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Assets</strong><br /> </td> 
   <td> Configure this integration to insert assets from your CX Enterprise library into emails and landing pages created in Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">Learn more</a> about Adobe Campaign - Assets integration. See also <a href="other-v7-specificities.md#assets">on-premise and hybrid specifics</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>AEM Assets</strong><br /> </td> 
   <td> Configure this integration to insert assets from your <strong>AEM Assets</strong> library into emails and landing pages created in Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">Learn more</a> about Adobe Campaign - AEM Assets integration. See also <a href="other-v7-specificities.md#assets">on-premise and hybrid specifics</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Experience Cloud Triggers</strong><br /> </td> 
   <td> Configure the integration between <strong>Adobe Experience Cloud Triggers</strong> and Adobe Campaign to send personalized emails to your customers as a reaction to specific behaviors that are tracked on your website by Adobe Analytics.<br /> <p><a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-triggers" target="_blank">Learn more</a> about Adobe Campaign - Experience Cloud triggers integration. See also <a href="other-v7-specificities.md#triggers">on-premise and hybrid specifics</a>.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>

### V7 Integrations {#v7-documentation}

<table> 
 <thead> 
  <tr> 
   <th> Solutions &amp; Apps<br /> </th> 
   <th> Use cases<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Real-time Customer Data Platform (RTCDP)</strong><br /> </td> 
   <td> Configure the integration between Adobe Campaign and Adobe Real-time Customer Data Platform (RTCDP) to share segments data and import audiences to Adobe Campaign.<br /> <p><a href="../../integrations/using/get-started-sources-destinations.md">Learn more</a> about Campaign - Adobe Real-time Customer Data Platform integration.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Identity Management System (IMS) - Adobe ID</strong><br /> </td> 
   <td> Configure Adobe IMS to connect to Adobe Campaign with the same Adobe ID as for the other CX Enterprise solutions.<br /> An Adobe ID has to be used to log in in order to use certain functionalities linked to the CX Enterprise integrations.<br /> <p><a href="../../integrations/using/about-adobe-id.md">Learn more</a> about implementing Adobe ID with Adobe Campaign.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Analytics Connector</strong><br /> </td> 
   <td> Configure this integration to allow Adobe Campaign and Adobe Analytics interact through segments concerning user behavior following an email campaign. Conversely, it sends indicators and attributes of email campaigns delivered by Adobe Campaign to Adobe Analytics.<br /> <p><a href="../../integrations/using/gs-aa.md">Learn more</a> about Campaign - Analytics Connectors integration.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>
