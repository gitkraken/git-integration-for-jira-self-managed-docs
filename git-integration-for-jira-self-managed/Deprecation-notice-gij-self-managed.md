---

title: Deprecation Notice for Git Integration for Jira Data Center
description: "See which Git Integration for Jira Data Center features, settings, APIs and integrations are deprecated or removed, and when support ends."
post_date: "2022-05-05 15:37:47"
post_excerpt: "See which Git Integration for Jira Data Center features, settings, APIs and integrations are deprecated or removed, and when support ends."
product: Git Integration for Jira Data Center
feature: Policies (EOL / SLA)
content_type: policy
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [n/a]
role_required: [all]
version_required: all
status: GA
last_verified: 2024-09
llms_include: true
tags: [deprecation, end of support, gitlab legacy, java 8, reindex api, webhooks]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "deprecation-notice-gij-self-managed"
    nav_label: "Deprecation notice"
    nav_order: 190
    nav_parent: ""
    page_type: "content"
    rank_math_description: "See which Git Integration for Jira Data Center features, settings, APIs and integrations are deprecated or removed, and when support ends."
---

Deprecated or removed parts of Git Integration for Jira Data Center include the Limit commits setting, the `${username}` branch name template variable, GitLab legacy integrations, and Java 8 support. The table gives the date and details for each.

| Feature | Date | Details of ending support, removal or obsolescence |
| :--- | :--- | :--- |
| **Integrations feature settings: Limit commits** | After 1 January 2021 | The 'Limit commits...' setting is deprecated and will be removed. Thenceforth, all commits will be limited by project permissions.<br><br>![](/wp-content/uploads/gij-limit-commit-deprecation-notice.png) |
| **Personal access tokens** | Dependent on which Git service | Some Git services such as GitLab and GitHub are enforcing authentication access for users to use personal access tokens in accessing git resources and services. |
| **`${username}`** | Effective 29 April 2019 | The `${username}` is used when logging into Jira and in the branch name template to generate a default name for newly-created branches. This template variable is deprecated as Atlassian is no longer making usernames available. |
| **Ignore unmatching webhooks** | 14 September 2021 | Starting v3.8+<br>We will no longer reindex all repositories by default when a webhook arrives without a matching repository. There will be a setting in the Webhooks setting page where the previous functionality can be restored.<br><br>The advanced options provide a couple of settings for webhook indexing performance improvements.<br><br>![](/wp-content/uploads/gij-gitserver-webhooks-ignore-dups-and-min-ridx-adv.png) |
| **StartReindexGitRepositories**<br>**ReindexRepositories** | 2024 May | Starting v4.16+<br>These actions are deprecated since these are no longer in use by GIJ.<br><br>For example: <ul><li>http://your-Jira-host/secure/StartReindexGitRepositories.jspa</li><li>http://your-Jira-host/secure/ReindexGitRepositories!progress.jspa</li><li>http://your-Jira-host/wiki/p/GIT/view/progress.jspa</li></ul><br>By v4.27+, these actions are deprecated and removed from the GIJ Server/DC product. |
| Reindex POST API<br>**/jira/rest/gitplugin/1.0/index** | 04 May 2023 | Starting v4.17+<br>**Contet-type: multipart/form-data** is also deprecated.for Reindex POST API.<br><br>The v2.0 API with JSON body is more improved and users are advised to update to v4.17+ for better security. |
| **GitLab legacy** | 06 June 2023 | Starting v4.19+<br>We will be dropping support for GitLab legacy integrations.<br><br>The removal of legacy routes in the recent Gitlab update is breaking links from our apps -- as the URL structure has changed. More details regarding the change [here](https://gitlab.com/gitlab-org/gitlab/-/issues/28848). |
| **GitLab Legacy integrations** | March 2024 | GitLab Legacy integrations support feature will be fully dropped from our apps by March 2024. Please upgrade your GitLab server, disconnect the legacy integration and connect a new GitLab EE integration.<br><br> To prevent any integration issues:<br><ul><li>Please upgrade your GitLab server;</li><li>Remove legacy integrations; and</li><li>Connect a new GitLab integration to your GitLab CE/EE.</li><ul> |
| **Java 8** | End of Q2 2024 | Git Integration for Jira (GIJ) will be ending support for Java 8 at the end of Q2 2024 with GIJ version 5.0. We recommend to upgrade to newer versions of Java especially for security reasons. Check your Java version using "java -version" in terminal or command line. |
| _(more to come)_ |     |     |

