---

title: Logging FAQ for Git Integration for Jira Data Center
description: "Before you contact support about Git Integration for Jira Data Center, create a Jira support zip, turn on debug logging, and find the Jira log files."
post_date: "2022-06-12 09:34:08"
post_excerpt: "Before you contact support about Git Integration for Jira Data Center, create a Jira support zip, turn on debug logging, and find the Jira log files."
product: Git Integration for Jira Data Center
feature: Troubleshooting
content_type: faq
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic, github]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-10
llms_include: true
tags: [support zip, debug logging, jira logs, atlassian-jira.log, webhook logging]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "frequently-asked-questions-gij-self-managed"
    nav_label: "Logging – FAQ"
    nav_order: 100
    nav_parent: "frequently-asked-questions-gij-self-managed"
    page_type: "content"
    card_icon: "help-circle"
    card_color: "purple"
    card_description: "Learn how to create a Jira support zip, enable debug logging for the app and for GitHub, and find the Jira log files to send to support"
    git_hosts: ["generic", "github"]
    rank_math_description: "Before you contact support about Git Integration for Jira Data Center, create a Jira support zip, turn on debug logging, and find the Jira log files."
---
The standard Jira log holds the entries that Git Integration for Jira Data Center writes, and debug logging for the app adds more detail. Send support a Jira support zip or the Jira log files when you report a problem.

  Feel free to contact our support team via our [Support portal](https://help.gitkraken.com/git-integration-for-jira-data-center/gij-self-hosted-contact-support) if you don't see what you're looking for.

- [How to create the support zip file?](#how-to-create-the-support-zip-file)
- [How do I enable debug logging level for Git Integration for Jira app?](#how-do-i-enable-debug-logging-level-for-git-integration-for-jira-app)
- [How do I enable debug logging level for GitHub?](#how-do-i-enable-debug-logging-level-for-github)
- [Where can I find the Jira logs?](#where-can-i-find-the-jira-logs)

&nbsp;
* * *
&nbsp;

#### How to create the support zip file?

> **Warning:** <b>Note</b><br>
> Jira Cloud does not have the Support Zip feature.

Jira can produce a Support Zip file for diagnosing issues. This will give our support team a better view of the issue.

![](/wp-content/uploads/gij-gitserver-jira-admin-system-support-tools-zip.png)

You can create this file by accessing the Atlassian Support Tools in your Jira:

1.  On your Jira Server dashboard, go to **Jira Administration**.

2.  Click **System**.

3.  On the left sidebar, click **Troubleshooting and support tools**.

4.  Click the **Create support zip** tab.

5.  For **Customize zip**, leave all check marked options (recommended) or check/uncheck required information to generate.
    
    **RECOMMENDED!**&nbsp; For Jira Data Center instances, you may include **Thread dumps** for performance analysis.

6.  Click **Create zip** to start generating support data.

Locate the generated Support Zip file and send it via our [Support portal](https://help.gitkraken.com/git-integration-for-jira-data-center/faq-logging-gij-self-managed).

&nbsp;

#### How do I enable debug logging level for Git Integration for Jira app?

The debug logging level can be set by performing the following steps:

1.  On your Jira dashboard, go to Jira Administration ➜ **System**.

2.  On the sidebar, under **System support**, select **Logging and profiling**.

3.  Scroll down to the _**Default Loggers**_ section, then click **Configure**.

    ![](/wp-content/uploads/gij-gitserver-jira-admin-system-default-loggers-dlg-c.png)

4.  On the following screen, enter `com.bigbrassband.jira.git` for _**Package name**_ then set _**Logging Level**_ to **DEBUG**.

    ![](/wp-content/uploads/gij-gitserver-jira-admin-system-def-logs-cfg-dlg-c.png)

5.  Click **Add** to add this configuration to the _Debug Loggers_ list.

<br>

Starting GIJ v4.22, webhook logging is added to the Jira logs. The log will contain whether a webhook event has been triggered and which payload the request had.

To report errors:

1.  Collect errors and send log file via our [Support portal](https://help.gitkraken.com/git-integration-for-jira-data-center/faq-logging-gij-self-managed).

2.  Also, please add your Jira version, Git plugin version and OS used to run Jira.

> **Info:** The Git Integration for Jira app — like most Atlassian Marketplace apps — writes to the standard Jira log. The setting you've enabled here causes it to write more log data.

&nbsp;

#### How do I enable debug logging level for GitHub?

Turn on INFO logging for `com.bigbrassband.jira.git.services.integration.github` package. This will allow the GIJ app to track GetRepositories responses from GitHub.

1.  On your Jira dashboard, go to Jira Administration ➜ **System**.

2.  On the sidebar, under **System support**, select **Logging and profiling**.

3.  Scroll down to the _**Default Loggers**_ section, then click **Configure**.

    ![](/wp-content/uploads/gij-gitserver-jira-admin-system-default-loggers-dlg-c.png)

4.  On the following screen, enter `com.bigbrassband.jira.git` for _**Package name**_ then set _**Logging Level**_ to **DEBUG**.

    ![](/wp-content/uploads/gij-gitserver-jira-admin-system-def-logs-cfg-dlg-c.png)

5.  Click **Add** to add this configuration to the _Debug Loggers_ list.

The GitHub responses are now logged in the `atlassian-jira.log` file ([see below on how to find this file](#where-can-i-find-the-jira-logs)). Submit this log file to our support for analysis.

Make sure to turn off or remove this setting after the logs are acquired. Leaving this setting ON will greatly affect Jira performance.

&nbsp;

#### Where can I find the Jira logs?

The Git logging is also found in the standard Jira logs. This can change based on how Jira was installed, which version you have, and which version you started with. Generally, start by looking at `catalina.out` in the Jira Tomcat directory.

If you need to troubleshoot the installation of the Git Integration for Jira app (_or any Jira issue_), the best place to turn to or check is the logs that Jira offers.

Please follow the directions from Atlassian: [Atlassian Logging and Profiling](https://confluence.atlassian.com/display/Jira/Logging+and+Profiling) and send us the following file:

*   `atlassian-jira.log` (if Windows)

*   `catalina.out` (if Linux)

