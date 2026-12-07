---

title: SSL Verify option in Git Integration for Jira Data Center
description: "Find where to set SSL Verify for new and existing repositories and integrations in Git Integration for Jira Data Center, and what disabling it does."
post_date: "2022-05-06 19:21:11"
post_excerpt: "Find where to set SSL Verify for new and existing repositories and integrations in Git Integration for Jira Data Center, and what disabling it does."
product: Git Integration for Jira Data Center
feature: Proxy and SSL
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [ssl verify, ssl certificates, repository settings, integration settings, advanced setup]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "SSL verify"
    nav_order: 70
    nav_parent: "managing-repository-or-integration-configuration-gij-self-managed"
    page_type: "content"
    card_icon: "shield-lock"
    card_color: "blue"
    card_description: "Find where to set the SSL Verify option for new and existing repositories and integrations, and what disabling it does"
    rank_math_description: "Find where to set SSL Verify for new and existing repositories and integrations in Git Integration for Jira Data Center, and what disabling it does."
---

The **SSL Verify** option in Git Integration for Jira Data Center is `Enabled` by default, so the app verifies SSL certificates when it connects to a git server. Set it at the following locations on the Manage Git repositories page:

*   <b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>EXISTING INTEGRATION</b> <br>Actions ➜ **Edit integration connection settings**

*   <b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>EXISTING REPOSITORY</b> <br>Actions ➜ **Edit repositories settings** ➜ Repository Settings section

*   <b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>NEW REPOSITORY</b> <br>Connect to Git repository ➜ **Advanced setup** ➜ Repository Settings section

*   <b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>EXISTING INTEGRATION</b> <b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>EXISTING REPOSITORY</b> <br>Under **Repository/integration** _column_ ➜ click an integration or repository URL name

&nbsp;
* * *
&nbsp;

The **SSL Verify** option is set to `Enabled` by default. If set to `Disabled`, the Git Integration for Jira app will ignore verification of SSL certificates when connecting to a git server.

<img src='/wp-content/uploads/gij-gitserver-integration-repo-settings-SSLv-sel.png' style='display:block;margin:25px auto;max-width:100%' />

<div align='center' style='margin-top:10px'><i>In the above example, the Integration Connection Settings screen from Git Integration <br>for Jira Server/Data Center is shown.</i></div>

> **Info:** The <b>SSL Verify</b> setting is available in Jira Server, Data Center and Jira Cloud. This option is not available for non-fetched repositories.

&nbsp;
* * *

[**Prev:** Edit repository settings](/git-integration-for-jira-data-center/edit-repository-settings-gij-self-managed)

[**Next:** View integration or repository properties](/git-integration-for-jira-data-center/View-integration-or-repository-properties-gij-self-managed)

