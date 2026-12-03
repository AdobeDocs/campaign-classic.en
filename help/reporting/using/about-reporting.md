---
product: campaign
title: Get started with reporting
description: Learn about reporting in Campaign Classic v7 and find the pages common to Campaign v7 and v8
feature: Reporting, Monitoring
exl-id: 5c0f1a52-3d4e-4b7a-9a59-6f1b2c8d7e41
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
---
# Get started with reporting {#reporting-overview}

>[!NOTE]
>
>As part of the transition from Campaign v7 to v8, the Campaign Classic documentation set has been streamlined and reorganized. Common features are now available exclusively in the Campaign v8 documentation set. To learn more about reporting, refer to the [Campaign v8 documentation](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target=_blank}.
>
>[![image](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}

Adobe Campaign lets you produce statistics on the data of your database with built-in reports, descriptive analysis, custom reports and cubes. Most of these features are common to Campaign v7 and v8: they are documented in the Campaign v8 documentation. This page lists them. It also presents what is specific to Campaign Classic v7.

## Reporting in Campaign v7 and v8 {#v8-documentation}

* [Get started with reports](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}: the reporting tools and the built-in reports.
* [Built-in reports](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports){target="_blank"}: how to access them, and the [global reports](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports){target="_blank"} and [delivery reports](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"}.
* [Best practices for reporting](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/best-practices){target="_blank"}: analyze your needs and optimize the design of your reports.
* [Analyze populations](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"}: create descriptive analysis reports with the assistant, manage them and use cases.
* [Create new reports](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/custom-reports){target="_blank"}: the key steps to create a custom report, then [create a new report](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/creating-new-reports/creating-a-new-report){target="_blank"}, collect data, tables, charts, layout, conditional content, advanced capabilities, properties, access and actions.
* [Get started with cubes](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes){target="_blank"}: create cubes and indicators, and use pivot tables to explore data.

## Reporting specifics in Campaign v7 {#v7-specificities}

### Volumes {#volumes}

* When using the Marketing Analytics module, reporting data must not exceed 10 million lines.
* Reports based on cubes may only be used as a standard for data volumes under 5 million fact lines.

>[!CAUTION]
>
>**Marketing Analytics** is an Adobe Campaign module. It needs to be installed on your instance so that you can use the cubes and pivot tables.

### Email delivery rates {#delivery-rates}

In Campaign v7, the **Success** rate of an email delivery evolves as follows:

* When the message is relayed to the MTA, the rate starts at 100% and the log is **Sent**.
* When a hard bounce is reported, the rate decreases and the log is **Failed**.
* When a temporary bounce is reported, the rate does not change immediately and the log is **Sent**.
* When the retry of a temporary bounce succeeds, the rate does not change and the log is **Sent**.
* When the retry fails, the rate decreases and the log is **Failed**.

In Campaign v8, the calculation is different when email feedback is handled by the Email Feedback Service (EFS). Learn more in [Data freshness and email delivery rates](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports#data-freshness){target="_blank"}.

### Data freshness {#data-freshness}

In Campaign v7, the delivery is executed on the Marketing instance, which allows a faster return of the MTA feedback. In Campaign v8, the delivery logs are copied from the mid-sourcing instance to the Marketing instance every hour and the counters are updated every 10 minutes.
