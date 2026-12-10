---

title: Associate Pull/Merge Requests to Jira Data Center Issues by Commits
description: "Link pull/merge requests to Jira issues based on their commits with the pull/merge request indexing settings in Git Integration for Jira Data Center."
post_date: "2022-05-05 20:20:56"
post_excerpt: "Link pull/merge requests to Jira issues based on their commits with the pull/merge request indexing settings in Git Integration for Jira Data Center."
product: Git Integration for Jira Data Center
feature: Branches and Pull Requests
content_type: concept
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [github, gitlab, azure-devops, azure-devops-server]
role_required: [Jira Administrator]
version_required: "3.7.2"
status: GA
last_verified: 2024-09
llms_include: true
tags: [pull requests, merge requests, indexing, general settings, rate limits, draft pull requests]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Associate Pull/Merge Requests to Issues Based on Commits"
    nav_order: 130
    nav_parent: "features-gij-self-managed"
    page_type: "content"
    card_icon: "git-pull-request"
    card_color: "purple"
    card_description: "Link pull/merge requests to Jira issues based on their commits and configure the related pull/merge request indexing settings in General settings"
    git_hosts: ["github", "gitlab", "azure-devops", "azure-devops-server"]
    rank_math_description: "Link pull/merge requests to Jira issues based on their commits with the pull/merge request indexing settings in Git Integration for Jira Data Center."
---

<!-- This falls under Features sidenav -->

### Introduction

Git Integration for Jira Data Center can associate pull requests (PR) and merge requests (MR) with Jira issues based on their commits. Starting with **v3.7.2+**, a setting in **General Settings** controls PR/MR indexing via API; in earlier versions, automatic indexing of PR/MRs cannot be avoided for auto-connect integrations.

Pull/merge requests appear automatically in the Git Integration panel based on the commits associated with the pull/merge request. This allows users who did not mention a Jira issue key in the PR/MR title or description, they will still be linked.

> **Warning:** This feature supports integrations such as GitHub, GitLab and Microsoft TFS/VSTS/Azure. However, AWS CodeCommit is not supported because there is no ability to get commits of a pull request via API.

&nbsp;

### Getting Started

The following settings are implemented in the **Manage git repositories** page ➜ **General settings** under **Git pull/merge requests**:

![](/wp-content/uploads/gij-jira-server-general-settings-branch-pull-req-cfgs-c.png)

&nbsp;

#### Enable pull/merge request creation in Jira issues

This setting will show or hide the function for creating pull/merge requests from the Jira developer panel. This setting is `ON` by default.

&nbsp;

#### Enable indexing pull/merge requests via API

This setting will index PR/MRs that are associated to Jira issues _**based on pull/merge request title**_ which includes the Jira issue key. This setting is ON by default.

> **Tip:** Turn off this setting for improved Jira performance. Note that the API calls increase the number of calls to the git server – by one additional API call per each merge/pull request.

There are corresponding API calls to get merge/pull request commits, at least in the below integrations:

*   [GitHub](https://developer.github.com/v3/pulls/#list-commits-on-a-pull-request)

*   [GitLab](https://docs.gitlab.com/ee/api/merge_requests.html#get-single-mr-commits)

*   [Azure/TFS](https://learn.microsoft.com/en-us/rest/api/azure/devops/git/pull-request-commits/get-pull-request-commits?view=azure-devops-rest-7.1)

&nbsp;

#### Enable indexing pull/merge requests by commits

This setting will index PR/MRs that are associated to Jira issues _**based on commits**_ related to pull/merge requests with _**commit message containing**_ a Jira issue key. This setting is `OFF` by default. Users will not be able to toggle this setting to **ON/OFF** if the _**Enable indexing pull/requests via API**_ is switched `OFF`.

Turning this setting `ON` does not call commits on acquiring for existing pull/merge requests in their unchanged state. As a result, the Git Integration app won’t be filling the commit association information for already connected integrations.

> **Tip:** Commits will be indexed for new/changed PR/MRs only. This will significantly reduce the number of calls to the git server. The current implementation automatically detects changes even for Microsoft pull requests which doesn’t have the <b><i>lastUpdateTime</i></b> field.

> **Info:** When switched to <code>ON</code>, the <b><i>Enable indexing pull/merge requests via API</i></b> setting completely activates the feature of indexing of PRs/MRs. This also allows users to use the toggle control for the <b><i>Enable indexing pull/merge requests by commits</i></b> setting, which provides an additional way of indexing when switched to ON.

&nbsp;

### Guidelines

#### What to do with the rate limit issues?

With the index settings, the rate limit issues can be ignored. At least, the user may turn the feature off, connect an integration, wait until the reindexing is completed, and then turn the feature back on.

&nbsp;

#### Do I need to do a Reset index?

The commits for existing PR/MRs are not needed to be retrieved again, so there's no need to do a reset index.

&nbsp;

#### Will this affect repositories with webhooks? Will webhooks trigger reindexing a repository via API to get PRs via commits?

Yes. Any indexing of repo (manually, via API, webhooks) will call reindexing a repository to get PRs via commits

#### Are draft PR/MR supported?

Yes. The pull/merge request drafts can be associated to a Jira issue by having a Jira issue key in the description.

&nbsp;

### Recommendations

> **Tip:** We highly recommend setting the <b>Reindex Interval</b> setting (in General Settings) to no longer than every 24hrs when possible.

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

[Shared reindex queue between DC nodes](/git-integration-for-jira-data-center/shared-reindex-queue-between-dc-nodes-gij-self-managed/) (Git Integration for Jira Data Center)

[Smart commits overview](/git-integration-for-jira-data-center/smart-commits-overview-gij-self-managed/) (Git Integration for Jira Data Center)

**Associate Pull/Merge Requests to Issues Based on Commits** (this page)

[Creating branches](/git-integration-for-jira-data-center/creating-branches-gij-self-managed/) (Git Integration for Jira Data Center)

[Creating pull/merge requests](/git-integration-for-jira-data-center/creating-pull-merge-requests-gij-self-managed/) (Git Integration for Jira Data Center)

[Issue Git integration panel – Features](/git-integration-for-jira-data-center/issue-git-integration-panel-gij-self-managed/) (Git Integration for Jira Data Center)

