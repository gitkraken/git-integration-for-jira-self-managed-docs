---

title: Shared reindex queue between Jira Data Center nodes
description: "The shared reindex queue in Git Integration for Jira Data Center skips duplicate requests and throttles webhooks to improve indexing across nodes."
post_date: "2022-05-05 20:20:56"
post_excerpt: "The shared reindex queue in Git Integration for Jira Data Center skips duplicate requests and throttles webhooks to improve indexing across nodes."
product: Git Integration for Jira Data Center
feature: Data Center Clustering
content_type: concept
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: "4.0"
status: GA
last_verified: 2024-09
llms_include: true
tags: [data center, reindex queue, cluster nodes, webhooks, skipping, cluster locks]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Shared reindex queue between DC nodes"
    nav_order: 110
    nav_parent: "features-gij-self-managed"
    page_type: "content"
    card_icon: "server-2"
    card_color: "purple"
    card_description: "Learn how the shared reindex queue skips duplicate requests and throttles webhooks to improve indexing across Jira Data Center nodes"
    rank_math_description: "The shared reindex queue in Git Integration for Jira Data Center skips duplicate requests and throttles webhooks to improve indexing across nodes."
---

<b style='background-color:#EAE5FE; padding:1px 5px; color:#412C92; border-radius:3px; margin: 0 5px; font-size: small;'>GIT INTEGRATION: DATA CENTER</b>

The shared reindex queue, introduced in Git Integration for Jira Data Center v4.0, is a persistent queue that all Jira Data Center nodes share. Any node can take a request from the queue, and each repository is processed on only one node at a time.

&nbsp;
<hr>
&nbsp;

### Main features

The shared reindex queue implementation added 2 new features that handle the queue between DC nodes.

#### The Skipping feature

Duplicate reindex requests are filtered out from the queue for the same repository. This does not interrupt and affect repositories currently being indexed. This feature affects all types of reindexing tasks – scheduled, manual and webhook.

#### Webhook sleeping

![](/wp-content/uploads/gij-gitserver-webhooks-new-feature.png)

&nbsp;

New Webhook settings are added under _**Advanced**_:

*   **Ignore non-matching webhooks** – Enable/disable this setting to filter out incoming duplicate webhooks or ignore it.

*   **Minimum repository reindex interval** – Webhooks will not reindex a repository more often than this value (in minutes). To disable the feature, set this value to **0** (zero).


Performing manual reindexing will process the repository and is always unaffected by this setting. Thus, the following operations are not affected:

*   manual reindexing from the plugin UI

*   reindexing via REST API

*   automatic reindexing (scheduled interval)

&nbsp;

### Before implementation

Every DC node performs reindexing independently.

The Atlassian ClusterLocks is used to sync indexing between nodes. Thus, this produces warnings if the lock is held for a long time. File locking is required to sync repository access and in the long run, these locks may cause issues.

The lack of synchronization between nodes also affects smart commit processing and e-mail sending.

There is no way to show the current indexing status on nodes other than one that performs the reindexing. If a repository is queued in some node, it will be handled only on this node even if other nodes are idle. For now, there is no way to see the processed repositories in the queue.

The scanning operations for integrations (during the integration connection) go to the same queue. Thus, if some reindexing is currently performed, the scanning is suspended until all indexing operations are completed.

&nbsp;

### Advantages

The shared reindex queue eliminates the drawbacks of the earlier implementation. Git Integration for Jira v4.0 introduces a new persistent reindex queue that is shared between nodes.

*   File locks are held only for a short time during the queue handling and will not be used to sync the repository access.

*   Smart commits and e-mail sending are performed only on the 'main' node (the node that took an item from the queue and started to handle it). This node also performs the repository fetching and merge/pull requests retrieved from the Git server.

*   The indexing status is shared between nodes and should be visible in all of them (please note that the **Manage repositories** screen still isn't automatically updated).

*   All nodes may take any requests from the queue regardless of the node that placed the request. For consistency reasons, each repository may be processed only on one node at a time.

&nbsp;

### Known issues

The shared reindex queue provides better utility and performance gains. However, it requires cluster lock usage to enforce synchronization between nodes.

&nbsp;

### See more Git Integration for Jira app features

[Manager permissions](/git-integration-for-jira-data-center/manager-permissions-gij-self-managed) (Git Integration for Jira Data Center)

[Cancel indexing](/git-integration-for-jira-data-center/cancel-indexing-revision-indexing-gij-self-managed/) (Git Integration for Jira Data Center)

[Pull request filters](/git-integration-for-jira-data-center/pull-request-filters-gij-self-managed/) (Git Integration for Jira Data Center)

[Tag filters](/git-integration-for-jira-data-center/tag-filters-gij-self-managed/) (Git Integration for Jira Data Center)

[Indexing queue viewer](/git-integration-for-jira-data-center/indexing-queue-viewer-gij-self-managed/) (Git Integration for Jira Data Center)

[Deep linking feature](/git-integration-for-jira-data-center/deeplinking-feature-gij-self-managed/) (Git Integration for Jira Data Center)

[GitHub App integration](/git-integration-for-jira-data-center/github-app-integration-gij-self-managed/) (Git Integration for Jira Data Center)

[Git Integration + ScriptRunner](/git-integration-for-jira-data-center/gij-plus-scriptrunner-gij-self-managed/) (Git Integration for Jira Data Center)

[Git Integration + Jira Automation](/git-integration-for-jira-data-center/git-integration-plus-jira-automation-gij-self-managed/) (Git Integration for Jira Data Center)

[Enforced git permissions for Jira users – Features](/git-integration-for-jira-data-center/enforced-git-permissions-for-jira-users-gij-self-managed/) (Git Integration for Jira Data Center)

**Shared reindex queue between DC nodes** (this page)

[Smart commits overview](/git-integration-for-jira-data-center/smart-commits-overview-gij-self-managed/) (Git Integration for Jira Data Center)

[Associate Pull/Merge Requests to Issues Based on Commits](/git-integration-for-jira-data-center/associate-pull-merge-requests-to-issues-based-on-commits-gij-self-managed/) (Git Integration for Jira Data Center)

[Creating branches](/git-integration-for-jira-data-center/creating-branches-gij-self-managed/) (Git Integration for Jira Data Center)

[Creating pull/merge requests](/git-integration-for-jira-data-center/creating-pull-merge-requests-gij-self-managed/) (Git Integration for Jira Data Center)

[Issue Git integration panel – Features](/git-integration-for-jira-data-center/issue-git-integration-panel-gij-self-managed/) (Git Integration for Jira Data Center)

