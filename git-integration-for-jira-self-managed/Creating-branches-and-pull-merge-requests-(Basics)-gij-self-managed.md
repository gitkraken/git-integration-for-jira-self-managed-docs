---

title: Creating branches and pull/merge requests from Jira Data Center issues
description: "Create branches and pull or merge requests from the developer panel of a Jira Data Center issue, and see how the app picks up each repository's default branch."
post_date: "2022-05-06 14:54:52"
post_excerpt: "Create branches and pull or merge requests from the developer panel of a Jira Data Center issue, and see how the app picks up each repository's default branch."
product: Git Integration for Jira Data Center
feature: Branches and Pull Requests
content_type: how-to
audience: developer
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [create branch, pull requests, merge requests, developer panel, default branch]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "integration-guides-gij-self-managed"
    nav_label: "Creating branches and pull/merge requests (Integration basics)"
    nav_order: 70
    nav_parent: "integration-basics-gij-self-managed"
    page_type: "content"
    card_icon: "git-pull-request"
    card_color: "green"
    card_description: "Create branches and pull or merge requests from the Jira issue developer panel, and learn how the default branch is picked up"
    rank_math_description: "Create branches and pull or merge requests from the developer panel of a Jira Data Center issue, and see how the app picks up each repository's default branch."
---

The Git Integration for Jira app adds two features on the Jira issue developer panel – **Create Branch**, and **Create Pull/Merge Request**. For more information about the developer panel, see the [Jira Git Integration Developer Panel](/git-integration-for-jira-data-center/jira-git-integration-development-panel-gij-self-managed) documentation.

&nbsp;

### Default branch

Most git integrations allow changing of the default branch of the repository/project other than `master`. This change is reflected in the  Repository Settings of the Git Integration for Jira app on the next reindex. Auto-connected integrations support this feature where Git Integration for Jira app gets the default branch from almost all integrations and apply this setting at repository level. For the case with Gerrit, the default main branch is always `master`.

> **Warning:** Main branch for repositories within an integration can only be changed on the git server.

&nbsp;

### Creating branches

Open a Jira issue then on the developer panel, click **Create Branch** label to create a branch for the selected repository.

For detailed information on this feature, see [Creating branches from Jira](/git-integration-for-jira-data-center/creating-branches-gij-self-managed)).

&nbsp;

### Creating pull/merge requests

Open a Jira issue then on the developer panel, click **Create pull/merge request** label to create a pull/merge request for the selected repository.

For detailed information on this feature, see [Creating pull/merge requests from Jira](/git-integration-for-jira-data-center/creating-pull-merge-requests-gij-self-managed).

&nbsp;

## More related articles on integration basics

[Connecting to a git host account via Add new integration panel](/git-integration-for-jira-data-center/connecting-to-a-git-host-account-via-Add-new-integration-panel-gij-self-managed)

[Connecting to a single git repository (HTTPS | SSH)](/git-integration-for-jira-data-center/connecting-to-a-single-git-repository-(HTTPS-SSH)-gij-self-managed)

[Setting up web links](/git-integration-for-jira-data-center-gij-self-managed/setting-up-web-links-gij-self-managed)

[Link git commits to Jira issues (Basics)](/git-integration-for-jira-data-center/Link-git-commits-to-Jira-issues-(Basics)-gij-self-managed)

[Using smart commits](/git-integration-for-jira-data-center/using-smart-commits-gij-self-managed)

[Using the Repository Browser](/git-integration-for-jira-data-center/using-the-repository-browser-gij-self-managed)

**Creating branches and pull/merge requests** (this page)

