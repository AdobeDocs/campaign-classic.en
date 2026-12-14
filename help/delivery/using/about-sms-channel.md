---
product: campaign
title: About SMS messages
description: Learn about SMS messages in Campaign Classic v7 and find the pages common to Campaign v7 and v8
feature: SMS
role: User
exl-id: 17c41870-f88a-45a8-8384-fe7c1caab5fa
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# About SMS messages{#about-sms-channel}

With Adobe Campaign, create SMS deliveries to send personalized text messages to your audience.

>[!NOTE]
>
>As part of the transition from Campaign v7 to v8, the Campaign Classic documentation set has been streamlined and reorganized. Common features are now available exclusively in the Campaign v8 documentation set.

>[!BEGINTABS]

>[!TAB SMS channel documentation] 

To learn more about the SMS channel, refer to the [Campaign v8 documentation](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms){target=_blank}.


[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms){target="_blank"}


>[!TAB SMS delivery creation]

Learn the key steps to create and send an SMS delivery **in the Campaign v8 documentation**:

* [Create a SMS delivery](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/create-sms){target="_blank"}: Learn how to create an SMS delivery.
* [Define the content](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-content){target="_blank"}: Learn how to define and personalize the content of an SMS delivery.
* [Select the audience](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-audience){target="_blank"}: Learn how to set up the audience of an SMS delivery.
* [Send SMS proofs](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-proofs){target="_blank"}: Learn how to send proofs of an SMS delivery.
* [Send to the audience](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-send){target="_blank"}: Learn how to send an SMS delivery to an audience.


>[!TAB SMS channel configuration]

Refer to these pages to learn how to configure the SMS channel **in the Campaign v8 documentation**:

* [SMS delivery settings](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/sms-delivery-settings){target="_blank"}: Learn how to set up an SMS delivery.
* [SMPP external account settings](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/smpp-external-account){target="_blank"}: Learn how to configure the SMPP external account.
* [Validating a SMPP connection](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connection){target="_blank"}: Learn how to validate an SMPP connection.
* [Mid-sourcing infrastructure](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/sms-mid-sourcing){target="_blank"}: Learn how to configure an SMS delivery in a mid-sourcing infrastructure.
* [SMPP connector description](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connector-delivery){target="_blank"}: Learn about the settings of the SMPP connector in deliveries.


>[!ENDTABS]

## Configuration specific to Campaign Classic {#v7-specificities}

The following pages describe the SMS channel configuration and operation that are specific to Campaign Classic v7:

* [Configure SMS on a standalone instance](sms-set-up.md): create the SMPP external account, set the character transliteration, the text encodings and the automatic reply.
* [Configure SMS on a mid-sourcing infrastructure](sms-set-up-mid.md): create the SMS operator and the external accounts on the mid-sourcing and marketing servers.
* [SMS connector protocol and settings](sms-protocol.md): the SMPP protocol, the PDUs and the connector settings.
* [Additional configuration](sms-send.md): advanced sending parameters, inbound messages, the inSMS schema and automatic replies.
* [SMS troubleshooting](troubleshooting-sms.md): diagnose the most common issues with external accounts, providers and message sending.
