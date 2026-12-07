---

title: Working with tracked folders in Git Integration for Jira Data Center
description: "Add a tracked folder in Git Integration for Jira Data Center to import the Git repositories under a local path on the Jira server."
post_date: "2022-05-06 18:45:27"
post_excerpt: "Add a tracked folder in Git Integration for Jira Data Center to import the Git repositories under a local path on the Jira server."
product: Git Integration for Jira Data Center
feature: Tracked Folders
content_type: overview
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [tracked folders, local path, auto-detect, disk space, repository import]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Working with Tracked folders"
    nav_order: 110
    nav_parent: "getting-started-for-git-administrators-gij-self-managed"
    page_type: "content"
    card_icon: "folder-search"
    card_color: "blue"
    card_description: "Use tracked folders to scan a local path on the Jira server and automatically import the Git repositories it contains"
    rank_math_description: "Add a tracked folder in Git Integration for Jira Data Center to import the Git repositories under a local path on the Jira server."
---

<!-- getting started -->

![](/wp-content/uploads/gij-gitserver-gitcfg-connect2git-menu-add-tracked-folder.png)

The tracked folders feature in Git Integration for Jira Data Center scans a locally accessible path for cloned Git repositories and automatically imports those Git repository references into Jira. A repository group called FOLDER is added in the Git Integration for Jira app repository settings.

> **Info:** The <b><i>Add tracked folder</i></b> feature requires that Jira and the git servers must be on the same filesystem. Make sure that the user that Jira is running with has access permissions to the path with the git repositories.

> **Tip:** The Tracked Folder feature helps save disk space in case of a mounted folder. Thus, improving Jira performance.

If you have a local folder that contains multiple repositories, the Git Integration for Jira app will auto-detect and connect this folder to Jira as a tracked folder.

For more information about this feature, see [Integration guide - Adding tracked folders](/git-integration-for-jira-self-managed/tracked-folders).

&nbsp;
* * *

[**Prev:** Increasing timeout threshold for large repositories while doing a Git pull](/git-integration-for-jira-data-center/increasing-timeout-threshold-for-large-repositories-while-doing-a-git-pull-gij-self-managed)

[**Next:** Recommended upgrade method for Git Integration for Jira](/git-integration-for-jira-data-center/recommended-upgrade-method-for-git-integration-for-jira-gij-self-managed)

&nbsp;

### More related articles on Git for Jira administrators

[Setup GitLab Server to respond to incoming network API calls](/git-integration-for-jira-data-center/setup-gitLab-server-to-respond-to-incoming-network-API-calls-gij-self-managed)

[New GitLab v10+ authentication](/git-integration-for-jira-data-center/New-GitLab-v10-authentication-gij-self-managed)

[General settings: Improving Jira performance](/git-integration-for-jira-data-center/general-settings-Improving-Jira-performance-gij-self-managed)

[Adding a repository hosted on Windows Servers or Windows Network Share (Admins)](/git-integration-for-jira-data-center/adding-a-repository-hosted-on-windows-servers-or-windows-network-share-(admins)-gij-self-managed)

[Setting up repository root not located in Jira Home directory (Admins)](/git-integration-for-jira-data-center/setting-up-repository-root-not-located-in-Jira-Home-directory-(admins)-gij-self-managed)

[Reindex API to trigger indexing](/git-integration-for-jira-data-center/reindex-API-to-trigger-indexing-gij-self-managed)

[Recommended reindex interval setting](/git-integration-for-jira-data-center/recommended-reindex-interval-setting-gij-self-managed)

[Setting up web linking](/git-integration-for-jira-data-center/setting-up-web-linking-gij-self-managed)

[Setting up webhooks](/git-integration-for-jira-data-center/setting-up-webhooks-gij-self-managed)

[Increasing timeout threshold for large repositories while doing a Git pull](/git-integration-for-jira-data-center/increasing-timeout-threshold-for-large-repositories-while-doing-a-git-pull-gij-self-managed)

**Working with Tracked folders** (this page)

[Recommended upgrade method for Git Integration for Jira](/git-integration-for-jira-data-center/recommended-upgrade-method-for-git-integration-for-jira-gij-self-managed)

[Discard cloned files in Jira Home directory (General setting)](/git-integration-for-jira-data-center/discard-cloned-files-in-Jira-Home-directory-(general-setting)-gij-self-managed)

