---

title: Pull request timeline in Team Insights for Jira Data Center
description: Set the GitHub and GitLab token permissions needed to show pull request timeline data from Git Integration for Jira in Team Insights for Jira.
post_date: "2024-12-31 07:27:18"
post_excerpt: "Set the GitHub and GitLab token permissions needed to show pull request timeline data from Git Integration for Jira in Team Insights for Jira."
product: Git Integration for Jira Data Center
feature: Team Insights
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [github, gitlab, gitlab-self-managed]
role_required: [all]
version_required: all
status: GA
last_verified: 2025-01
llms_include: true
tags: [pull request timeline, token scopes, permissions, github app, reindex errors]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "team-insights-for-jira-datacenter-gij-self-managed"
    nav_label: "Pull request timeline – TIJ DC"
    nav_order: 20
    nav_parent: "team-insights-for-jira-datacenter-gij-self-managed"
    page_type: "content"
    card_icon: "chart-bar"
    card_color: "blue"
    card_description: "Set the GitHub and GitLab token permissions needed to show pull request timeline data from Git Integration for Jira in Team Insights for Jira"
    git_hosts: ["github", "gitlab", "gitlab-self-managed"]
    rank_math_description: "Set the GitHub and GitLab token permissions needed to show pull request timeline data from Git Integration for Jira in Team Insights for Jira."
---

> **Warning:** This feature requires Git Integration for Jira DC app installed to be able to see pull request data in Team Insights for Jira.

The pull request timeline in Team Insights for Jira (TIJ) shows pull/merge request (PR/MR) event history, projected from Git Integration for Jira Data Center reindex data. The Git Integration for Jira app should be installed to be able to see more details in TIJ tasks and backlog view.

For now, only GitHub and GitLab git services are currently supported.

&nbsp;

### What happens if these extended permissions are not set?

Without the extended token permissions, errors on the reindex will occur. The git host will generate the logs detailing the cause of the error.

Example GitHub generated error log:

```json
{
  "locations":[{"line":1,"column":1615}],
  "type":"INSUFFICIENT_SCOPES",
  "message":"Your token has not been granted the required scopes to execute this query. The 'email' field requires one of the following scopes: ['user:email', 'read:user'], but your token has only been granted the: ['admin:org_hook', 'admin:public_key', 'admin:repo_hook', 'read:org', 'repo'] scopes. Please modify your token's scopes at: https://github.com/settings/tokens."
}
```

&nbsp;

### Permission requirements for project access token

It is important that Git administrators must set the minimum permission requirements in an organization/group as follows:

#### GitHub org

| Permissions | Description |
|:------------|:------------|
| admin:org ➜ **read:org** | Under **admin:org** scope group, enable the **read:org** setting. This grants permission to read org and team membership as well as read org projects. This is required to read information about users with the organization type.<br><img src='/wp-content/uploads/tij-gitcloud-pull-req-timeline-reindex-github-org-setting.png' style='margin:15px auto 0px auto;max-width:100%;display:block;' /> |
| user ➜ **user:email** | Under **user** scope group, enable the **user:email** setting. This grants read-only access to user email addresses. This is required to read the user's email address information which is then used to match with users from Jira. |
| user ➜ **read:user** | _Optional_. This grants read access to all user profile data. |
| **_read:discussion_** | _Optional_. This grants read access to team discussions. |

&nbsp;

#### GitLab group

| Permissions | Description |
|:------------|:------------|
| **_Role_** | At least **Reporter** role. |
| **_Scope_** | At least **read_api** scope. |

&nbsp;

### Which permission scopes should be set for GitHub App integration?

Only these two scopes are required for GitHub App integration:

*   **read:org** – Read org and team membership, read org projects, and 

*   **user:email** – Access user email addresses (read-only).

&nbsp;

### More on Team Insights for Jira Data Center features

[Main TIJ page](/git-integration-for-jira-data-center/Team-insights-for-jira-datacenter-gij-self-managed)

[Issues View](/git-integration-for-jira-data-center/Team-insights-for-jira-datacenter-issues-view-gij-self-managed)

_Epics View (Coming soon)_

**Pull request timeline for Team Insights for Jira DC** (this page)

