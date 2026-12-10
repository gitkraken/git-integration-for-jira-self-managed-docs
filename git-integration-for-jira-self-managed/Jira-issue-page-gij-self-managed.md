---

title: Git features on the Jira Data Center issue page
description: "See the Git Roll Up and Git Commits tabs, development panel, branches, pull requests, and tags that Git Integration for Jira Data Center adds to Jira issues."
post_date: "2022-05-06 17:49:39"
post_excerpt: "See the Git Roll Up and Git Commits tabs, development panel, branches, pull requests, and tags that Git Integration for Jira Data Center adds to Jira issues."
product: Git Integration for Jira Data Center
feature: Development Panel
content_type: overview
audience: developer
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [jira issue page, git roll up, git commits tab, development panel, branches, tags]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Jira issue page"
    nav_order: 180
    nav_parent: "documentation-gij-self-managed"
    page_type: "index"
    card_icon: "layout-sidebar-right"
    card_color: "blue"
    card_description: "See the Git tabs and panel features added to each Jira issue page, including Git Roll Up, Git Commits, branches, pull requests and tags"
    rank_math_description: "See the Git Roll Up and Git Commits tabs, development panel, branches, pull requests, and tags that Git Integration for Jira Data Center adds to Jira issues."
---

If the Git Integration for Jira app is configured and licensed successfully, new tabs are added to each Jira issue.

> **Tip:** Some features can be switched on and off via <a href='/git-integration-for-jira-data-center/general-settings-docs-gij-self-managed'>General settings</a>:
> <ul style='margin-bottom:0px;'>
> <li>Jira dashboard menu Git ➜ Manage repositories ➜ <i>Git Integration for Jira (sidebar)</i> ➜ <b>General settings</b>.</li>
> </ul>

Also, users should be able to see available features in the Jira issue page.

![](/wp-content/uploads/gij-gitserver-jira-issue-page-sample-419.png)

<br>

---

| Label | Description |
| :--- | :--- |
| **1** | **Git Roll Up** <br>In this tab, service users will be able to see commit statistics, <br>In this tab, service users will be able to see commit information such as commit author, changes to source files, as well as viewing the full commit that are associated to the current issue. |
| **2** | **Git Commits tab** <br>In this tab, service users will be able to see commit information such as commit author, changes to source files, as well as viewing the full commit that are associated to the current issue. |
| **3** | **Jira Development Panel** <br>The Jira Development Panel is located on the right panel of the Jira issue page under **Git integration** section. In most cases, this panel is intended for developers. |
| **4** | **Compare Code** <br>Click the label link to open the Compare Code dialog and allows service users to do a branch-to-branch or branch-to-master code comparison from a specific repository. |
| **5** | **Branches** <br>This feature allows service users to create git branches against the specified repository from inside Jira. The created branches are also displayed as a list. The "main" branch can also be displayed under this list if enabled in the General settings.|
| **6** | **Ahead and Behind** <br>Represents the number of commits that are ahead/behind the main branch. |
| **7** | **Pull/Merge Request** <br>This feature allows service users to create pull/merge request against the specified repository from inside Jira. The created pull/merge requests are also displayed as a list. |
| **8** | **Tags** <br>Git tags are read from the associated repository and are displayed as a list. |

&nbsp;
* * *

[**Prev:** Jira user information card](/git-integration-for-jira-data-center/jira-user-information-card-gij-self-managed)

[**Next:** Git Roll Up tab](/git-integration-for-jira-data-center/git-roll-up-tab-docs-gij-self-managed)


