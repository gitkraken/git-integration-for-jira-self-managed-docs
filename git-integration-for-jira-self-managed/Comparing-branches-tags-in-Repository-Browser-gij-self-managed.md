---

title: Comparing branches/tags in the Repository Browser for Jira Data Center
description: "Compare 2 branches or tags in the Git Integration for Jira Data Center Repository Browser to see their commits, code diffs, developer line counts, and issues."
post_date: "2022-05-06 18:58:06"
post_excerpt: "Compare 2 branches or tags in the Git Integration for Jira Data Center Repository Browser to see their commits, code diffs, developer line counts, and issues."
product: Git Integration for Jira Data Center
feature: Repository Browser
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
tags: [repository browser, compare, branches, tags, code diff, issue navigator]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Comparing branches/tags in Repository Browser"
    nav_order: 20
    nav_parent: "repository-browser-gij-self-managed"
    page_type: "content"
    card_icon: "folder-open"
    card_color: "blue"
    card_description: "Compare two branches or tags in the Repository Browser to see the commits, code diffs, developer line counts and Jira issues between them"
    rank_math_description: "Compare 2 branches or tags in the Git Integration for Jira Data Center Repository Browser to see their commits, code diffs, developer line counts, and issues."
---

<b style='background-color:#DEEAFE; padding:1px 5px; color:#0C42A3; border-radius:3px; margin: 0 5px; font-size: small;'>ALSO IN JIRA CLOUD</b>

On the Git Integration for Jira Repository Browser, click the **Compare** page tab.

![](/wp-content/uploads/gij-gitserver-repo-browser-compare-issues.png)

<Br>

On this page, two branches from the current repository can be compared.

A diff between the _**base**_ branch and the _**compare**_ branch is displayed:

To view desired results, use the following selection scenarios:

*   select **master** as compare; select the most recent branch as compare.

*   select **master** as compare; select a tag with a version release.

*   select different branches as base and compare. (Example: `TYT-212` against `TYT-316`)

&nbsp;

### Functions

Click **…** to swap the base and the compare selection.

The **Summary** page displays the _**Commits**_, _**Aggregated Lines by Developers**_ and _**Files**_. Click on a file to view its code diff.

Click **Commits** on the sidebar to view the list of commits resulting from this compare. The adjacent figure indicates the number of commits associated to this compare.

Click **Diff** on the sidebar to view code diffs of the selected range of commits with the path and name of the affected files.

Click **Issues** on the sidebar to view list of unique Jira issues related to commits.

On the **Issues** page, clicking the **View in Issue Navigator** text label will open the Search page with passed query of a list of Jira issues found based from the compare criteria.

*   For example, the JQL will look like `issuekey in (GIT-1851, GIT-1159, GITCL-284, GITCL-254)`.

&nbsp;
* * *

[Viewing list of commits in Repository Browser](/git-integration-for-jira-data-center/viewing-list-of-commits-in-repository-browser-gij-self-managed)

[Enable/disable Repository Browser via git repository configuration page](/git-integration-for-jira-data-center/enable-disable-repository-browser-via-git-repository-configuration-page-gij-self-managed)


