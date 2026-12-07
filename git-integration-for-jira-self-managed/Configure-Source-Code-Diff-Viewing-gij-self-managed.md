---

title: Configure Source Code Diff Viewing in Jira Data Center
description: "Turn off Source Code Diff Viewing for a Git Integration for Jira Data Center integration or a single repository to hide its code from Jira users."
post_date: "2022-05-06 15:23:08"
post_excerpt: "Turn off Source Code Diff Viewing for a Git Integration for Jira Data Center integration or a single repository to hide its code from Jira users."
product: Git Integration for Jira Data Center
feature: Code Diff Viewing
content_type: how-to
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [source code diff viewing, repository settings, integration settings, view full commit, repository browser]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "how-to-articles-gij-self-managed"
    nav_label: "Configure Source Code Diff Viewing"
    nav_order: 70
    nav_parent: "how-to-articles-gij-self-managed"
    page_type: "content"
    card_icon: "file-diff"
    card_color: "amber"
    card_description: "Enable or disable source code diff viewing for an integration or an individual repository to control where users can see code in Jira"
    rank_math_description: "Turn off Source Code Diff Viewing for a Git Integration for Jira Data Center integration or a single repository to hide its code from Jira users."
---

<!-- how to articles -->

By default, Git Integration for Jira Data Center integrations (GitLab, GitHub, etc.) and individual repositories have _Source Code Diff Viewing_ enabled. Jira administrators can disable all user's access to source code viewing by integration or individual repository.

> **Info:** <b>Related features</b><br>
> Enabling or disabling the <i>Source Code Diff Viewing</i> setting for an integration or repository will limit repository source code displaying in:
> <ul style='margin-bottom:-10px'>
> <li><b>Git Commits</b> issue tab: <b>View full commit</b> button is removed.</li>
> <li><b>Git Roll Up</b> issue tab: <b>Diff</b> page: shows information message.</li>
> <li><b>Repository Browser: Browse</b> page: shows information message.</li>
> <li><b>Repository Browser: Compare</b> page: <b>View full commit</b> button is removed.</li>
> <li><b>Git Commits</b> project tab: <b>View full commit</b> button is removed.</li>
> </ul>

> **Warning:** Jira users must have the <b>View Development Tools</b> permission in the context of a Jira project to view content from the Git Integration for Jira app.

&nbsp;

### Instructions for integrations (GitLab, GitHub, etc)

To enable/disable the _Source Code Diff Viewing_ setting for all repositories within an integration:

1.  Navigate to **Manage Git repositories**.

2.  Add a new integration or edit existing integration's settings

3.  Locate the **Source Code Diff Viewing** setting.

4.  Select **Enabled** or **Disabled**.

5.  Click **Update**.

&nbsp;

#### Example: Disabling _Source Code Diff Viewing_ for an existing GitLab integration

<div class='embed-container' style='padding-bottom:75.21%'>
    <iframe width='709' height='533' src='https://fast.wistia.com/embed/iframe/qgatwyyv2m?videoFoam=true' frameborder='0' allowfullscreen ></iframe>
</div>

<div align='center' style='margin-top:10px'>
    <i>Right click <a href='https://gitkraken.wistia.com/medias/qgatwyyv2m'><b>here</b></a> to open this video in a new browser tab for more viewing options.</i>
</div>

&nbsp;

#### Example: Disabling _Source Code Diff Viewing_ at the repository level for an existing GitLab integration

<div class='embed-container' style='padding-bottom:75.21%'>
    <iframe width='709' height='533' src='https://fast.wistia.com/embed/iframe/4vpnakdzpf?videoFoam=true' frameborder='0' allowfullscreen ></iframe>
</div>

<div align='center' style='margin-top:10px'>
    <i>Right click <a href='https://gitkraken.wistia.com/medias/4vpnakdzpf'><b>here</b></a> to open this video in a new browser tab for more viewing options.</i>
</div>

&nbsp;

### Instructions for individual repositories

To enable/disable the Repository Browser for individual repositories:

1.  Navigate to **Manage Git repositories**.

2.  Add a new repository or edit existing repository's settings.

3.  Locate the **Source Code Diff Viewing** setting.

4.  Select **Enabled** or **Disabled**.

5.  Click **Update**.

&nbsp;

#### Example: Disabling _Source Code Diff Viewing_ for a repository

<div class='embed-container' style='padding-bottom:75.21%'>
    <iframe width='709' height='533' src='https://fast.wistia.com/embed/iframe/mtwnmihirc?videoFoam=true' frameborder='0' allowfullscreen ></iframe>
</div>

<div align='center' style='margin-top:10px'>
    <i>Right click <a href='https://gitkraken.wistia.com/medias/mtwnmihirc'><b>here</b></a> to open this video in a new browser tab for more viewing options.</i>
</div>

&nbsp;

### More How-to articles

[How to get a quote?](/git-integration-for-jira-data-center/how-to-get-a-quote-gij-self-managed/)

[Setting Project Permissions](/git-integration-for-jira-data-center/Setting-Project-Permissions-gij-self-managed)

[How to create a HAR file and send it to support for analysis](/git-integration-for-jira-data-center/how-to-create-a-har-file-and-send-it-to-support-for-analysis-gij-self-managed/)

[Working with Custom API Path](/git-integration-for-jira-data-center/Working-with-Custom-API-Path-gij-self-managed)

[Working with JMESPath Filters](/git-integration-for-jira-data-center/Working-with-JMESPath-Filters-gij-self-managed)

**Configure Source Code Diff Viewing** (this page)

[Creating and configuring SSH keys (Windows/MacOS/Linux)](/git-integration-for-jira-data-center/creating-and-configuring-ssh-keys-windows-macos-linux-gij-self-managed)

[Require Personal Access Tokens for user actions (create branch/pull request)](/git-integration-for-jira-data-center/Require-Personal-Access-Tokens-for-user-actions-(create-branch-pull-request)-gij-self-managed)

[Ways to Index Git Data to Jira Issues](/git-integration-for-jira-data-center/Ways-to-Index-Git-Data-to-Jira-Issues-gij-self-managed)

[Proxy settings on adding integrations (except AWS CodeCommit)](/git-integration-for-jira-data-center/Proxy-settings-on-adding-integrations-(except-AWS-CodeCommit)-gij-self-managed)

[Creating Personal Access Tokens](/git-integration-for-jira-data-center/Creating-Personal-Access-Tokens-gij-self-managed)

