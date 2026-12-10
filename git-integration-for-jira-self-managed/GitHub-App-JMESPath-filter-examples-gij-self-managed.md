---

title: JMESPath Filters for GitHub App Integrations in Jira Data Center
description: "JMESPath filters for GitHub App integrations in Git Integration for Jira Data Center start with repositories[] and also filter repositories added later."
post_date: "2022-10-11 13:04:31"
post_excerpt: "JMESPath filters for GitHub App integrations in Git Integration for Jira Data Center start with repositories[] and also filter repositories added later."
product: Git Integration for Jira Data Center
feature: JMESPath Filters
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [github, github-enterprise]
role_required: [Jira Administrator]
version_required: "4.8"
status: GA
last_verified: 2023-12
llms_include: true
tags: [jmespath, github app, repository filters, all repositories scope]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "how-to-articles-gij-self-managed"
    nav_label: "GitHub App JMESPath filter examples"
    nav_order: 20
    nav_parent: "working-with-jmespath-filters-gij-self-managed"
    page_type: "content"
    card_icon: "brand-github"
    card_color: "amber"
    card_description: "Filter which repositories a GitHub App integration connects using JMESPath expressions that start with repositories[]"
    git_hosts: ["github", "github-enterprise"]
    rank_math_description: "JMESPath filters for GitHub App integrations in Git Integration for Jira Data Center start with repositories[] and also filter repositories added later."
---

![](/wp-content/uploads/gij-github-mobile-logo-dark.png)

&nbsp;

> **Tip:** <b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>VERSION 4.8+</b> We have implemented JMESPath filters supporting GitHub Application integrations.

> **Info:** Do note that the declared string format is case-sensitive.

&nbsp;

In Git Integration for Jira Data Center 4.8 and later, a JMESPath filter lets you connect only the repositories from a GitHub App integration that match the expression.

GitHub applications have two type of scopes:

*   **Selected repositories** &nbsp;&ndash;&nbsp; this type works in the same way JMESPath filter is used in standard GitHub integrations:

    *   the user selects the particular repositories and after that, this set of connected repositories is not changed during reindex of the integration.

*   **All repositories** &nbsp;&ndash;&nbsp; this type works in another way, where, the set of repositories is changing dynamically as the scope includes **all** repositories:

    *   when new repositories appear in the organization, they are added to the scope. 

    *   when some repositories are deleted from the organization, they are removed from the scope.

So if the user selects the **All repositories** scope, it would be more convenient to select repositories using JMESPath. This is in order for the new repositories appearing in the organization to be filtered by JMESPath automatically.

> **Note:** JMESPath expressions can have the same format as GitHub integrations connected using a PAT.

&nbsp;

GitHub Apps have different JMESPath format in comparison with previous GitHub integrations:

*   it must start with `repositories[] |` and then,

*   it should be followed by any valid JMESPath from standard GitHub integration.

&nbsp;

### 1\. Starts with

`repositories[] | [?starts_with(name, 'repo-prefix')]`

This is a filter based on the text in the repository name. It lists repositories with the names that start with the specified word. Do note that the declared string format is case-sensitive.

&nbsp;

### 2\. Contains (include)

`repositories[] | [?contains(name, 'substring')]`

Lists repositories with the names that contain the specified word.

&nbsp;

### 3\. Contains (exclude)

`repositories[] | [?(!contains(name, 'search-phrase'))]`

Lists repositories with the names that do not contain the specified word.

&nbsp;

> **Note:** The <code>!condition</code> must be wrapped in a parenthesis so it won’t invert the whole expression.

&nbsp;

### 4\. Specific (exact)

`repositories[] | [?name == 'exact-repo-name']`

Lists repositories with the exact specified name.

&nbsp;
* * *
&nbsp;

### More articles on JMESPath filter examples

[GitHub.com \| GitHub Enterprise JMESPath filter examples](/git-integration-for-jira-data-center/GitHub-GitHub-Enterprise-JMESPath-filter-examples-gij-self-managed)

**GitHub App JMESPath filter examples** (this page)

[GitLab.com \| GitLab CE/EE JMESPath filter examples](/git-integration-for-jira-data-center/GitLab-GitLab-CE-EE-JMESPath-filter-examples-gij-self-managed)

[Microsoft \| VSTS \| TFS \| Azure Repos JMESPath filter examples](/git-integration-for-jira-data-center/Microsoft-VSTS-TFS-Azure-Repos-JMESPath-filter-examples-gij-self-managed)

[Tracked Folders JMESPath filter examples](/git-integration-for-jira-data-center/Tracked-Folders-JMESPath-filter-examples-gij-self-managed)

[Gerrit JMESPath filter examples](/git-integration-for-jira-data-center/Gerrit-JMESPath-filter-examples-gij-self-managed)

