---
layout: post
title: "Intune CIS Benchmark"
date: 2026-12-09 14:00:00 +0100
categories: [Intune, Security]
tags: [Intune, Security baselines, CIS, Windows 11, Audit]
description: "Microsoft implemented a CIS Microsoft Intune for Windows 11 Benchmark Security Baseline."
---

{% assign img = '/assets/images/intune-cis-benchmark-audit/' %}

Microsoft implemented a CIS Microsoft Intune for Windows 11 Benchmark Security Baseline.

Where normal baselines tell you how you should configure your environment, the CIS baseline tells you how it is configured right now. It is audit only, so it doesn’t update or change anything for you.

## How to configure it

Go to **Intune – Endpoint Security – Security Baselines**

<figure>
  <img src="{{ img | append: '01-intune-admin-center-security-baselines.png' | relative_url }}" alt="Security baselines overview in the Intune admin center listing the CIS Benchmark (Audit Only)">
</figure>

**Create policy**

<figure>
  <img src="{{ img | append: '02-cis-baseline-profiles-create-policy.png' | relative_url }}" alt="Profiles page of the CIS Microsoft Intune for Windows 11 Benchmark with the Create policy button">
</figure>

And click **Create**

<figure>
  <img src="{{ img | append: '03-create-profile-cis-benchmark.png' | relative_url }}" alt="Create a profile dialog with the CIS Microsoft Intune for Windows 11 Benchmark (Audit Only) selected">
</figure>

The policy will tell us that it will begin enabling auditing of settings that are part of this baseline.

<figure>
  <img src="{{ img | append: '04-create-policy-audit-only.png' | relative_url }}" alt="Create policy wizard on the Configuration settings step, stating that assigning the profile enables auditing">
</figure>

We’ve assigned it to **All devices** and created it.

Open the policy and select **Audit report**.

<figure>
  <img src="{{ img | append: '05-audit-report-link.png' | relative_url }}" alt="CIS Benchmark profile page with the Audit report tile highlighted">
</figure>

Select **Generate Report**

<figure>
  <img src="{{ img | append: '06-generate-report.png' | relative_url }}" alt="Audit report page with the Generate report button">
</figure>

The report will be generated

<figure>
  <img src="{{ img | append: '07-generating-report.png' | relative_url }}" alt="Notification that the AuditPerPolicySettingsReport is being generated">
</figure>

The report is generated and you can see all settings.

<figure>
  <img src="{{ img | append: '08-audit-report-results.png' | relative_url }}" alt="Generated audit report with the settings, reference IDs, severity and success devices columns">
</figure>

You can also export the report. The severity will tell you if it is a Baseline setting, CIS L1 or CIS L2 settings.

Also check the Microsoft documentation about this:

[https://learn.microsoft.com/en-us/intune/device-security/security-baselines/cis-audit-baseline](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/cis-audit-baseline)

## Requirements

You need to have a license for **Microsoft Intune Advanced Analytics**. This option is included in the **Microsoft** **E3** and **E5** license since July 1, 2026.

See the Microsoft blog about the license changes:

[https://techcommunity.microsoft.com/blog/microsoftintuneblog/advanced-microsoft-intune-capabilities-now-available-in-microsoft-365-e3-and-e5/4529335](https://techcommunity.microsoft.com/blog/microsoftintuneblog/advanced-microsoft-intune-capabilities-now-available-in-microsoft-365-e3-and-e5/4529335)



