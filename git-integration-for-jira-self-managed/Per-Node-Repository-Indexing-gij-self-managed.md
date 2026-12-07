---

title: Per Node Repository Indexing in Jira Data Center
description: Choose which Jira Data Center nodes run Git Integration for Jira repository reindexing so other nodes can focus on user or API traffic.
post_date: "2022-05-05 18:46:09"
post_excerpt: "Choose which Jira Data Center nodes run Git Integration for Jira repository reindexing so other nodes can focus on user or API traffic."
product: Git Integration for Jira Data Center
feature: Data Center Clustering
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [n/a]
role_required: [Jira Administrator]
version_required: "4.2"
status: GA
last_verified: 2024-07
llms_include: true
tags: [per node indexing, data center nodes, repository reindexing, cluster, node configuration]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "administration-gij-self-managed"
    nav_label: "Per Node Repository Indexing – General setting"
    nav_order: 120
    nav_parent: "general-settings-gij-self-managed"
    page_type: "content"
    card_icon: "server-2"
    card_color: "amber"
    card_description: "Choose which Jira Data Center nodes run Git Integration for Jira repository reindexing so other nodes can focus on user or API traffic"
    rank_math_description: "Choose which Jira Data Center nodes run Git Integration for Jira repository reindexing so other nodes can focus on user or API traffic."
---

<b style='background-color:#EAE5FE; padding:1px 5px; color:#412C92; border-radius:3px; margin: 0 5px 0 0; font-size: small;'>NEW FEATURE</b>
<b style='background-color:#EAE5FE; padding:1px 5px; color:#412C92; border-radius:3px; margin: 0 5px 0 0; font-size: small;'>DATA CENTER ONLY</b>

> **Tip:** Available in version Git Integration for Jira Data Center <b>v4.2+</b>.

Large Jira Data Center deployments can be designed to have specific Jira Data Center nodes focusing exclusively on responding to user activity while other nodes focus on other activities (example: responding to API requests). As of version 4.2+, Git Integration for Jira Data Center allows the Jira administrator to designate some or all DC nodes to perform Git indexing.

&nbsp;

<img src='/wp-content/uploads/gij-datacenter-indexing-allow-all-nodes-reindex.png' style='display:block;margin:25px auto;max-width:100%' />

This setting allows administrators to carefully manage the nodes where repository reindexing tasks take place. By default (when enabled), all nodes within the cluster undergo repository reindexing. This configuration guarantees the consistency and availability of data throughout the entire cluster. Administrators can customize this setting by restricting repository reindexing to specific nodes.

The default setting is set to allow repository reindexing tasks to be performed on all Jira DC nodes. Uncheck the "Allow all nodes" checkbox to set specific dedicated Jira Data Center (DC) nodes to perform Git Integration for Jira indexing jobs. Set one or more DC nodes by typing the node name or select a node from the dropdown list.

If you're using a Jira Server instance this setting is disabled and unavailable for configuration.

<img src='/wp-content/uploads/gij-gitserver-gencfg-indexing-dc-nodes.png' style='display:block;margin:25px auto;max-width:100%' />

&nbsp;

### Setting specific nodes for repository reindexing

> **Info:** This setting is ideal for large Jira Data Center instances.

Uncheck the **Allow all nodes…** setting to access the drop down list and assign one or more dedicated nodes for repository reindexing tasks.

![](/wp-content/uploads/gij-gitdc-gencfg-indexing-allow-all-nodes-specific.png)

The repository reindexing tasks will be performed only on the specified nodes. This mode will reduce the background processing load on the non-selected DC nodes.

### Sample Jira Data Center nodes configuration

**Example 1:**

Jira API activity and GIJ indexing combined

*   Node 1: User activity

*   Node 2: User activity

*   Node 3: API activity + GIJ indexing

*   Node 4: API activity + GIJ indexing

<br>

**Example 2:**

Jira API activity and GIJ indexing on specific nodes

*   Node 1: User activity

*   Node 2: User activity

*   Node 3: API activity

*   Node 4: API activity

*   Node 5: GIJ indexing

*   Node 6: GIJ indexing

<br>

&nbsp;

## More on general settings

[Repository Browser general setting](/git-integration-for-jira-data-center/repository-Browser-general-setting-gij-self-managed)

[Source Code Diff Viewing general setting](/git-integration-for-jira-data-center/source-Code-Diff-Viewing-general-setting-gij-self-managed)

[Require User PAT general setting](/git-integration-for-jira-data-center/require-User-PAT-general-setting-gij-self-managed)

[Enforce Git service permissions setting](/git-integration-for-jira-data-center/enforce-Git-service-permissions-gij-self-managed)

[Git roll up issue tab setting](/git-integration-for-jira-data-center/git-roll-up-tab-setting-gij-self-managed)

[Git commits issue and project tabs setting](/git-integration-for-jira-data-center/git-commits-issue-and-project-tabs-gij-self-managed)

[Git integration features settings](/git-integration-for-jira-data-center/git-integration-features-gij-self-managed)

[Enable Automation for Jira general setting](/git-integration-for-jira-data-center/enable-Automation-for-Jira-general-setting-gij-self-managed)

[Audit log settings](/git-integration-for-jira-data-center/audit-log-settings-gij-self-managed)

[Branch and pull request settings (formerly Git Integration Options)](/git-integration-for-jira-data-center/branch-and-pull-request-settings-(formerly-Git-Integration-Options)-gij-self-managed)

[Email settings](/git-integration-for-jira-data-center/email-settings-gij-self-managed)

[Scheduled jobs settings](/git-integration-for-jira-data-center/scheduled-jobs-gij-self-managed)

**Per node repository indexing setting** (this page)

[Repositories garbage collection checker settings](/git-integration-for-jira-data-center/Repositories-garbage-collection-checker-gij-self-managed)

[Diff settings](/git-integration-for-jira-data-center/Diff-Settings-gij-self-managed)

[Discard cloned files in Jira HOME directory setting](/git-integration-for-jira-data-center/Discard-cloned-files-in-Jira-home-directory-gij-self-managed)

[Git operations timeout](/git-integration-fpr-jira-data-center/git-operations-timeout-gij-self-managed)

[Cache sizes settings](/git-integration-for-jira-data-center/cache-sizes-settings-gij-self-managed)

