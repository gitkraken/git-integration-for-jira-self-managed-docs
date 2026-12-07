---

title: Azure Repos, VSTS, and TFS JMESPath Filters in Jira Data Center
description: "A JMESPath filter on an Azure Repos integration in Git Integration for Jira Data Center selects repositories by name, project, project state, or visibility."
post_date: "2022-05-06 15:23:08"
post_excerpt: "A JMESPath filter on an Azure Repos integration in Git Integration for Jira Data Center selects repositories by name, project, project state, or visibility."
product: Git Integration for Jira Data Center
feature: JMESPath Filters
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [azure-devops, azure-devops-server]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-10
llms_include: true
tags: [jmespath, azure repos, vsts, tfs, repository filters]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "how-to-articles-gij-self-managed"
    nav_label: "Microsoft | VSTS | TFS | Azure Repos JMESPath filter examples"
    nav_order: 40
    nav_parent: "working-with-jmespath-filters-gij-self-managed"
    page_type: "content"
    card_icon: "brand-azure"
    card_color: "amber"
    card_description: "Use example JMESPath expressions to filter Azure Repos, VSTS and TFS repositories by name, project state or visibility"
    git_hosts: ["azure-devops", "azure-devops-server"]
    rank_math_description: "A JMESPath filter on an Azure Repos integration in Git Integration for Jira Data Center selects repositories by name, project, project state, or visibility."
---

![](/wp-content/uploads/azure2-logo.png)

&nbsp;

An optional JMESPath filter can be configured when adding Azure Repos integrations to Git Integration for Jira Data Center.

&nbsp;

### 1\. Contains (include)

`{value:value[?contains(name, 'example')]}`

This is a filter based on the text in the repository name. It lists repositories with the names that contain the word `'example'`. Do note that the declared string format is case-sensitive.

&nbsp;

### 2\. Contains (exclude)

`{value:value[?(!contains(name, 'Test'))]}`

Lists repositories with the names that do not contain the word `'test'`.

> **Note:** The <code>!condition</code> must be wrapped in a parenthesis so it won’t invert the whole expression.

&nbsp;

### 3\. Starts with or ends with

`{value:value[?(starts_with(name, 'git')||(ends_with(name, 'test')))]}`

`{value:value[?(starts_with(name, 'git') || (ends_with(name, 'test')))]}`

Lists repositories with the names that start with `'git'` or end with `'test'`.

&nbsp;

### Other examples

`{value:value[?contains(project.state, 'wellFormed')]}`

`{value:value[?contains(project.name, 'test2')]}`

`{value:value[?contains(project.visibility, 'private')]}`

`{value:value[?contains(project.visibility, 'public')]}`

1.  Lists repositories from projects where their state is _completely created and ready to use_.

2.  Lists all repositories from the project named "_**test2**_".

3.  Lists all private repositories.

4.  Lists all public repositories.

&nbsp;

> **Info:** Do note that the declared string format is case-sensitive.

&nbsp;
<hr>
&nbsp;

### More articles on JMESPath filter examples

[GitHub.com \| GitHub Enterprise JMESPath filter examples](/git-integration-for-jira-data-center/GitHub-GitHub-Enterprise-JMESPath-filter-examples-gij-self-managed)

[GitHub App JMESPath filter examples](/git-integration-for-jira-data-center/GitHub-App-JMESPath-filter-examples-gij-self-managed)

[GitLab.com \| GitLab CE/EE JMESPath filter examples](/git-integration-for-jira-data-center/GitLab-GitLab-CE-EE-JMESPath-filter-examples-gij-self-managed)

**Microsoft \| VSTS \| TFS \| Azure Repos JMESPath filter examples** (this page)

[Tracked Folders JMESPath filter examples](/git-integration-for-jira-data-center/Tracked-Folders-JMESPath-filter-examples-gij-self-managed)

[Gerrit JMESPath filter examples](/git-integration-for-jira-data-center/Gerrit-JMESPath-filter-examples-gij-self-managed)

