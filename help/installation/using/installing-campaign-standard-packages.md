---
product: campaign
title: Install Campaign Classic built-in packages
description: Learn how to install Campaign built-in packages
feature: Installation, Application Settings
badge-v7-prem: label="On-premise/hybrid only" type="Caution" url="https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/architecture-and-hosting-models/hosting-models-lp/hosting-models.html" tooltip="Applies to on-premise and hybrid deployments only"
exl-id: 2bc077c4-ed65-4157-bfc9-df5d0442f476
TQID: 'https://experienceleague.adobe.com/o-8uf081NQCy3ZB8mmLk0Gm8J9Pu--Zh4znqn3HUjr0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e656c701-3899-4db3-989c-de0980ddfffa
    internal-label: Installation
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
---
# Install Campaign Classic built-in packages{#installing-campaign-standard-packages}



## About built-in packages {#campaign-standard-packages}

Built-in packages contain a set of features that can be installed according to your needs and depending on your contract. The full list of Campaign built-in packages is available below.

>[!CAUTION]
>
>You may only install packages corresponding the options mentioned in your license agreement.
>
>Installing a new package can impact all your platform: it must be tested and validated before final deployment.
>
>Once a package is installed, you cannot uninstall it.
>
>As a hosted or hybrid customer, contact Adobe to have a new built-in package deployed.

To install a built-in package:

1. Access the package import assistant from **[!UICONTROL Tools > Advanced > Import package]** in the Adobe Campaign client console.
1. Select **[!UICONTROL Install a standard package]**.
1. In the package list, check the packages you want to install.
   >[!NOTE]
   >
   >When a package is greyed out, it means that is already installed or it is not compatible with your instance. Compatibility is detailed in the table below.
1. Click **[!UICONTROL Next]**, then **[!UICONTROL Start]** to start the package installation.

   Once the packages are installed, the progress bar shows **100%** and you can see the following message in the installation logs: **[!UICONTROL Installation of packages successful]**.

1. **[!UICONTROL Close]** the installation window.

The packages are now installed.

### List of out-of-the-box Packages {#list-of-standard-packages}

The following table lists all Campaign built-in packages. 

<table> 
 <thead> 
  <tr> 
   <th> Package </th> 
   <th> Description </th> 
   <th> Instance type </th>
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Delivery<br /> </td> 
   <td> Monitors deliveries and eventual issues encountered when messages are sent. <a href="../../delivery/using/about-delivery-monitoring.md">Learn more</a><br /> </td> 
   <td> All</td> 
  </tr> 
  <tr> 
   <td> Marketing campaigns (Campaign)<br /> </td> 
   <td> Defines, optimizes, executes and analyzes communications and marketing campaigns. <a href="https://experienceleague.adobe.com/docs/campaign/campaign-v8/campaigns/campaigns.html" target="_blank">Learn More</a><br /> </td> 
   <td> Marketing</td>
  </tr> 
  <tr> 
   <td> Marketing resources (MRM)<br /> </td> 
   <td> Controls marketing actions in a collaborative mode by providing management and tracking of the tasks, budgets and marketing resources. <a href="https://experienceleague.adobe.com/docs/campaign/automation/mrm/about-marketing-resource-management.html" target="_blank">Learn More</a> <br /> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Offer engine (interaction)<br /> </td> 
   <td> Responds in real time during an interaction with a given contact (a customer or target) by making them a single or several adapted offers.  Optional. <a href="../../interaction/using/interaction-and-offer-management.md#packages-configuration">Learn More</a> <br /> </td> 
   <td> All<br /> </td> 
  </tr> 
  <tr> 
   <td> Control of offer engine with execution instance. Optional.<br /> </td> 
   <td> Package to install on control instance for Offer engine (interaction). <a href="../../interaction/using/distributed-architectures.md#packages-configuration">Learn More</a> </td> 
   <td> Marketing<br /> </td>  
  </tr> 
  <tr> 
   <td> Offer engine for execution instances. Optional.<br /> </td> 
   <td> Package to install on execution instances for Offer engine (interaction). <a href="../../interaction/using/distributed-architectures.md">Learn More</a> </td> 
   <td> Mid, Execution <br /> </td>  
  </tr> 
  <!--
  tr> 
   <td> Lead Management (Leads) (deprecated)<br /> </td> 
   <td> Simplifies the process of building and maintaining the entire leads management life cycle. <br /> </td> 
   <td> Yes<br /> </td> 
   <td> Optional, <a href="https://helpx.adobe.com/campaign/kb/deprecated-and-removed-features.html">Learn More</a> </td> 
  </tr
  --> 
  <tr> 
   <td> Social networks (Social Marketing) <br /> </td> 
   <td> Synchronizes Adobe Campaign with X (formerly known as Twitter) and Facebook. <a href="../../social/using/about-social-marketing.md">Learn More</a> <br /> </td> 
   <td> All</td> 
  </tr> 
  <tr> 
   <td> Transactional message control (Message Center - Control)<br /> </td> 
   <td> Manages trigger messages generated from events triggered from information systems. Optional. <a href="../../message-center/using/about-transactional-messaging.md">Learn More</a> <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Transactional message execution (Message Center - Execution) <br /> </td> 
   <td> Ensures higher availability and better load management. Optional. <a href="../../message-center/using/about-transactional-messaging.md">Learn More</a><br /> </td> 
   <td> Execution<br /> </td>
  </tr> 
  <tr> 
   <td> LINE channel<br /> </td> 
   <td> Sends deliveries using the LINE channel with Adobe Campaign. Optional. Transactional messaging (Message center package) mandatory. <a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/other-channels/line" target="_blank">Learn More</a> (Campaign v8 documentation) <br /> </td> 
   <td> All<br /> </td> 
  </tr> 
  <tr> 
   <td> Direct Mail channel<br /> </td> 
   <td> Sends deliveries using the direct mail channel with Adobe Campaign. Optional. <a href="../../delivery/using/about-direct-mail-channel.md">Learn More</a><br /> </td> 
   <td> All<br /> </td>
  </tr> 
  <tr> 
   <td> Mobile channel (SMS) <br /> </td> 
   <td> Sends deliveries using the Mobile/SMS channel with Adobe Campaign. Optional. <a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms" target="_blank">Learn More</a> (Campaign v8 documentation) <br /> </td> 
   <td> All<br /> </td> 
  </tr> 
   <tr> 
   <td> Telephone channel<br /> </td> 
   <td> Sends deliveries using the telephone channel with Adobe Campaign. Used for call center. Optional. <a href="../../delivery/using/communication-channels.md">Learn More</a> <br /> </td> 
   <td> All<br /> </td> 
  </tr> 
  <tr> 
   <td> Mobile App Channel<br /> </td> 
   <td> Uses the Adobe Campaign platform to send personalized notifications to iOS and Android terminals via apps. Optional. <a href="../../delivery/using/about-mobile-app-channel.md">Learn More</a> <br /> </td> 
   <td> All<br /> </td> 
  </tr> 
  <tr> 
   <td> Content Manager<br /> </td> 
   <td> Creates recurrent newsletters or website then validate and publish your messages. <a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/content-management/about-content-management" target="_blank">Learn More</a> <br /> </td> 
   <td> </td>
  </tr> 
  <tr> 
   <td> Online surveys (Survey Manager)<br /> </td> 
   <td> Creates and manages online forms to add or modify profile information, to subscribe, to unsubscribe or a competition entry form. Optional. <a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/content/surveys/about-surveys" target="_blank">Learn More</a> (Campaign v8 documentation) <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Marketing Analytics<br /> </td> 
   <td> Enables you to analyze and measure data, calculate statistics, simplify and optimize report creation and calculation. Also, you can create reports and build target populations. Optional. <a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes" target="_blank">Learn More</a><br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Response Manager<br /> </td> 
   <td> Measures the success and profitability of marketing campaigns or offer propositions for all communication channels.  Optional. <a href="https://experienceleague.adobe.com/en/docs/campaign/automation/response-manager/about-response-manager" target="_blank">Learn More</a> (Campaign v8 documentation) <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Access to external data (Federated Data Access)<br /> </td> 
   <td> Provides the Federated Data Access (FDA) option in order to process information stored in one or more external databases so that you can access external data without changing the structure of Adobe Campaign data.  Optional. <a href="https://experienceleague.adobe.com/docs/campaign/automation/workflows/advanced-management/accessing-an-external-database-fda.html" target="_blank">Learn More</a> <br /> </td> 
   <td> All<br /> </td> 
  </tr> 
  <tr> 
   <td> Campaign Optimization<br /> </td> 
   <td> Controls, filters and monitors the sending of deliveries so that the messages sent best meet the needs and expectations of customers, in keeping with company communication policies. Optional. <a href="https://experienceleague.adobe.com/docs/campaign/automation/campaign-optimization/campaign-typologies.html" target="_blank">Learn More</a> <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Deliverability monitoring (Email Deliverability)<br /> </td> 
   <td> Measures the success of your campaigns reaching your recipients' inbox without bouncing, or being marked as spam. Optional. <a href="../../delivery/using/about-deliverability.md">Learn More</a> <br /> </td> 
   <td> All </td> 
  </tr> 
  <tr> 
   <td> Coupon Management<br /> </td> 
   <td> Creates a set of coupons to add to upcoming marketing offers. Optional. <a href="https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/personalize/personalized-coupons.html" target="_blank">Learn More</a> <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Inbox Rendering (IR)<br /> </td> 
   <td> Enables you to preview the message sent in the different contexts in which it may be received and check the compatibility in major desktops and applications. Optional. <a href="../../delivery/using/inbox-rendering.md">Learn More</a><br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Central/local Marketing (Distributed Marketing)<br /> </td> 
   <td> Implements cooperative campaigns between central entities (headquarters, marketing departments, etc.) and local entities (sales points, regional agencies, etc.). Optional. <a href="https://experienceleague.adobe.com/docs/campaign/automation/distributed-marketing/about-distributed-marketing.html" target="_blank">Learn More</a><br /> </td> 
   <td> Marketing </td> 
  </tr> 
  <tr> 
   <td> CRM connectors<br /> </td> 
   <td> Provides various CRM connectors for linking your Adobe Campaign platform to your third-party systems.  <a href="../../platform/using/crm-connectors.md">Learn More</a> <br /> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Web Analytics connectors<br /> </td> 
   <td> Allows Adobe Campaign and Adobe Analytics to interact through the Web Analytics connectors package. Not compatible with Transactional messaging (Message center package). <a href="../../integrations/using/gs-aa.md">Learn More</a><br /> </td> 
   <td> Marketing </td> 
  </tr> 
  <tr> 
   <td> AEM integration<br /> </td> 
   <td> Allows you to manage the content of your email deliveries as well as your forms directly in Adobe Experience Manager in order to benefit from AEM's content editing functionalities as well as Adobe Campaign's delivery capacities. <a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">Learn More</a> (Campaign v8 documentation) <br /> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Adobe Experience Cloud Shared Audiences Integration<br /> </td> 
   <td> Allows you to exchange and share audiences/segments with Adobe CX Enterprise solutions and apps. Requires IMS. <a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">Learn More</a> (Campaign v8 documentation) <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Integration with Adobe Experience Cloud<br /> </td> 
   <td> Enables you to import and export audiences/segments from different CX Enterprise solutions into Adobe Campaign. Optional. <a href="../../integrations/using/configuring-ims.md#installing-the-package">Learn More</a> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Privacy Data Protection Regulation<br /> </td> 
   <td> Contains additional functionality to help with your Privacy compliance in Campaign Classic. <a href="https://helpx.adobe.com/campaign/kb/acc-privacy.html">Learn More</a> <br /> </td> 
   <td> All</td> 
  </tr> 
  <tr> 
   <td> Transfer to Mid-Sourcing <br /> </td> 
   <td> Details the installation and configuration of a mid-sourcing server, as well as the deployment of an instance which enables third parties to send messages in mid-sourcing mode. Optional. <a href="../../installation/using/mid-sourcing-server.md">Learn More</a> <br /> </td> 
   <td> Marketing </td> 
  </tr> 
  <tr> 
   <td> Mid-sourcing platform<br /> </td> 
   <td> This configuration is an optimal intermediate solution between a hosted (ASP) configuration and internalization. The outward-facing execution components are carried out on a "mid-sourcing" server hosted at Adobe Campaign. Optional. <a href="../../installation/using/mid-sourcing-server.md">Learn More</a> <br /> </td> 
   <td> Mid-sourcing </td> 
  </tr> 
  <tr> 
   <td> AMP support<br /> </td> 
   <td> Enables you to use the new interactive AMP for email format, and send dynamic emails. Optional. <a href="https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-interactive-content.html" target="_blank">Learn More</a> <br /> </td> 
   <td> All </td> 
  </tr> 
  <tr> 
   <td> ACS Connector (deprecated)<br /> </td> 
   <td> Bridges Adobe Campaign v7 and Adobe Campaign Standard. It is an integrated feature in Campaign v7 that automatically replicates data to Campaign Standard, uniting the best of both applications. Optional.<br /> </td> 
   <td> Marketing </td> 
  </tr> 
 </tbody> 
</table>

### Message Center package {#message-center-package}

You must install delivery channels (Email, Mobile channel, Mobile App channel, LINE, etc.) before installing Transactional messaging (Message center package). If you have started an email-only Message Center project, and need to add a new channel afterwards, you must follow these steps:

1. Install the new channel, for example the **Mobile channel**, using the package import assistant ( **[!UICONTROL Tools > Advanced > Import package > Adobe Campaign package]**).
1. Import the file ( **[!UICONTROL Tools > Advanced > Import package > File]**), and select:

   ```
   \datakit\nms\[Your language]\package\messageCenter.xml
   ```

1. In the **[!UICONTROL XML data content to import]**, keep only the Message Center delivery template corresponding to the related channel. For example, if you have added the **Mobile channel**, keep only the **entities** element corresponding to the **[!UICONTROL Mobile transactional message]** (smsTriggerMessage) template. If you have added the **Mobile App Channel**, keep only the **iOS transactional message** templates (iosTriggerMessage) and **Android transactional message** (androidTriggerMessage).

   ![](assets/messagecenter_install_channel.png)


### [!DNL LINE] channel setup{#line-package}

To set up the [!DNL LINE] channel, you must first install the [!DNL LINE] package.

In the context of a mid-sourcing configuration, you need to:

* Install the [!DNL LINE] package on both the Marketing and the MID instance

* Setup the [!DNL LINE] external account on the mkt instance to point to the mid instance by changing the delivery mode. [Learn more](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/other-channels/line#configure-line-external){target="_blank"} (Campaign v8 documentation)

* Setup the [!DNL LINE] credentials in the external account on the MID instance. 

>[!CAUTION]
>
>The Message Center delivery templates for [!DNL LINE] channel will not be available if the Message Center packages are installed before [!DNL LINE].