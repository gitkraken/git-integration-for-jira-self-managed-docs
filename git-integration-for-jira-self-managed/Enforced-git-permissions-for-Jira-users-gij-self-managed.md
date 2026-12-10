---

title: Enforced Git permissions for Jira Data Center users
description: "When Git service permissions are enforced in Git Integration for Jira Data Center, Jira users enter a personal access token to view Git data."
post_date: "2022-05-05 20:20:56"
post_excerpt: "When Git service permissions are enforced in Git Integration for Jira Data Center, Jira users enter a personal access token to view Git data."
product: Git Integration for Jira Data Center
feature: Permissions
content_type: concept
audience: developer
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: "4.1.4"
status: GA
last_verified: 2024-09
llms_include: true
tags: [enforced permissions, secure mode, personal access tokens, user profile, view development tools]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Enforced git permissions for Jira users – Features"
    nav_order: 100
    nav_parent: "features-gij-self-managed"
    page_type: "content"
    card_icon: "lock"
    card_color: "purple"
    card_description: "See what Jira users experience when Git service permissions are enforced and how to enter a personal access token to view Git data"
    rank_math_description: "When Git service permissions are enforced in Git Integration for Jira Data Center, Jira users enter a personal access token to view Git data."
---

<!-- features -->

> **Tip:** Available in Git Integration for Jira Data Center/Server <b>v4.1.4+</b>.

> **Info:** This page is intended for Jira users with limited access. If you are a Jira administrator, please <a href='/git-integration-for-jira-data-center/enforce-git-service-permissions-gij-self-managed'>go to this page</a> instead.

When the **Enforce Git service permissions** setting is enabled by your administrator, Git Integration for Jira Data Center honors the Git service permissions when presenting any Git data to Jira users.

This state is called secure mode – where a Jira user is limited from viewing git data, unless they have been authenticated to the Git server to view this specific data.

> **Warning:** <b>Requirements</b><br>
> When "Enforce Git service permissions" is enabled, Jira users with the <i><b>View development tools</b></i> Jira permission will be prompted to provide a <b>Personal Access Token</b> in the Jira user profile page.

&nbsp;

### What a Jira user will see while in this mode and has not yet provided a Personal Access Token:

![](/wp-content/uploads/gij-gitserver-secure-mode-users-01-new.png)

<div style='text-align:center;font-style:italic;margin-top:10px'>
    Click the <img src='/wp-content/uploads/gij-blue-key-icon.png' style='margin:0 3px' /> icon in the Git Commits tab or the <b>Set up</b> label under Git Integration panel and <br>
enter your personal access token to view git data (if permitted via your Git service).
</div>

&nbsp;

### Jira user profile: Entering the Personal Access Token

From the Jira user profile page, the Jira user can enter their Git service Personal Access Token (PAT). For instructions on creating the appropriate token, see article [Creating Personal Access Tokens](/git-integration-for-jira-data-center/creating-personal-access-tokens-gij-self-managed).

<img src='/wp-content/uploads/gij-gitserver-secure-mode-users-02-new.png' style='margin:25px auto;max-width:100%;display:block;' />

<div style='text-align:center;font-style:italic;margin-top:10px'>
    Connected integration are displayed in your user profile. Enter your personal <br>
access token to gain access to git data (if permitted by your git service).
</div>

&nbsp;

### Jira issue view: Git service permissions setting is enabled and a Jira user has provided a Personal Access Token

![](/wp-content/uploads/gij-gitserver-secure-mode-users-03-new.png)

<div style='text-align:center;font-style:italic;margin-top:10px'>
    Git commits are displayed for users who entered a PAT and has <br>git service permission to view git data.
</div>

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

**Enforced git permissions for Jira users – Features** (this page)

[Shared reindex queue between DC nodes](/git-integration-for-jira-data-center/shared-reindex-queue-between-dc-nodes-gij-self-managed/) (Git Integration for Jira Data Center)

[Smart commits overview](/git-integration-for-jira-data-center/smart-commits-overview-gij-self-managed/) (Git Integration for Jira Data Center)

[Associate Pull/Merge Requests to Issues Based on Commits](/git-integration-for-jira-data-center/associate-pull-merge-requests-to-issues-based-on-commits-gij-self-managed/) (Git Integration for Jira Data Center)

[Creating branches](/git-integration-for-jira-data-center/creating-branches-gij-self-managed/) (Git Integration for Jira Data Center)

[Creating pull/merge requests](/git-integration-for-jira-data-center/creating-pull-merge-requests-gij-self-managed/) (Git Integration for Jira Data Center)

[Issue Git integration panel – Features](/git-integration-for-jira-data-center/issue-git-integration-panel-gij-self-managed/) (Git Integration for Jira Data Center)

