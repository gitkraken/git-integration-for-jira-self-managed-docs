---

title: Viewing the list of commits in the Jira Data Center Repository Browser
description: "Browse a repository's commits by branch in the Git Integration for Jira Data Center Repository Browser, open commit diffs, and change commit issues."
post_date: "2022-05-06 18:58:06"
post_excerpt: "Browse a repository's commits by branch in the Git Integration for Jira Data Center Repository Browser, open commit diffs, and change commit issues."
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
last_verified: 2023-08
llms_include: true
tags: [repository browser, commits list, branches, change commit issues, pagination]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Viewing list of commits in Repository Browser"
    nav_order: 10
    nav_parent: "repository-browser-gij-self-managed"
    page_type: "content"
    card_icon: "folder-open"
    card_color: "blue"
    card_description: "Browse a repository's commits by branch in the Repository Browser, open commit diffs, change commit issues and page through the list"
    rank_math_description: "Browse a repository's commits by branch in the Git Integration for Jira Data Center Repository Browser, open commit diffs, and change commit issues."
---

In the Git Integration for Jira Repository Browser, select a repository then click the **Commits** tab.

The list of commits for the currently selected project is displayed in descending order:

![](/wp-content/uploads/gij-gitserver-repo-browser-commits-view.png)

*   Select a branch from the dropdown list to browse commits for that branch _(the default view is master branch)_. The branches and tags are sorted in reverse alphanumeric order putting the latest tags and branches at the top of the list.

*   Click **Change commit issues** to manage commit association to an issue.

*   Click on a **commit UUID** to view commit information and code diffs related to that commit.

*   Click on the GitKraken icon to view commit information and code diffs related to that commit in GitKraken git client app.

*   <b style='background-color:#DEEAFE; padding:1px 5px; color:#0C42A3; border-radius:3px; margin: 0 5px; font-size: small;'>VERSION 4.0+</b> On the bottom left and top left of the list, the view options control how many rows the list will display. The default view is 15 rows. Larger row view affects page loading time.

*   <b style='background-color:#DEEAFE; padding:1px 5px; color:#0C42A3; border-radius:3px; margin: 0 5px; font-size: small;'>VERSION 4.0+</b> On the right of the view options are the pagination options. Use the controls to navigate through the page list.

<br>

Clicking on the **Repositories** button at the top right of the page returns the view to the Repository Browser.

&nbsp;

<br>
<br>

[**Prev:** Repository browser (index)](/git-integration-for-jira-data-center/repository-browser-gij-self-managed)

[**Next:** Comparing branches/tags in Repository browser](/git-integration-for-jira-data-center/comparing-branches-tags-in-repository-browser-gij-self-managed)


