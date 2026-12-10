---

title: Git Roll Up tab in Git Integration for Jira Data Center
description: "The Git Roll Up tab of Git Integration for Jira Data Center shows commit statistics, base-to-compare diffs, and related issues for a Jira issue."
post_date: "2022-05-06 18:58:06"
post_excerpt: "The Git Roll Up tab of Git Integration for Jira Data Center shows commit statistics, base-to-compare diffs, and related issues for a Jira issue."
product: Git Integration for Jira Data Center
feature: Git Roll Up Tab
content_type: reference
audience: developer
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-08
llms_include: true
tags: [git roll up, compare, code diff, commit statistics, summary, issue navigator]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Git Roll Up tab – Jira issue page"
    nav_order: 10
    nav_parent: "jira-issue-page-gij-self-managed"
    page_type: "content"
    card_icon: "list-details"
    card_color: "blue"
    card_description: "Use the Git Roll Up tab on a Jira issue to view commit statistics, compare base and compare versions, see diffs and list related issues"
    rank_math_description: "The Git Roll Up tab of Git Integration for Jira Data Center shows commit statistics, base-to-compare diffs, and related issues for a Jira issue."
---

<!-- jira issue page - git roll up tab documentation -->

On a Jira issue, the Git Roll Up tab of Git Integration for Jira Data Center lets users view the code diff between the base and the compare versions.

Open an issue then go to the Git Roll Up tab to view commit statistics, diffs and related issues.

<img src='/wp-content/uploads/gij-jira-issue-git-rollup-summary.png' width=680 height=505 style='display:block;margin:25px auto;max-width:100%' />

The **Summary** page shows statistical information of the first and last revision of the commits and the time since the last commit was made. A summary of the files, lines and the developers who made the changes in this range of commits are also displayed.

&nbsp;

### Git Compare

The git commit compare function (_Repository Browser - Compare_) is added into this tab:

*   To view a compare result, set the **base:** and the **compare:** dropdown selectors with different values.

*   The repository dropdown allows switching of context between repositories.<br>
**Example:** `jira-git-plugin`

*   To swap the base and the compare selection, click **…** _(ellipsis button)_.

*   To open the context of the Git Roll Up issue tab to the Compare page in a new browser tab, click the adjacent pop-out icon.

*   To view the code diff of the compare result, click **Diff** on the left panel.

*   To view the commit statistics and summary of changes, click **Summary** on the left panel.

*   To view list of unique Jira issues related to commits, click **Issues** on the left panel.

    ![](/wp-content/uploads/gij-jira-issue-git-rollup-issues-c.png)

*   On the **Issues** tab, clicking the **View in Issue Navigator** text label will open the Search page with passed query of a list of Jira issues found based from the compare criteria.

*   For example, the JQL will look like `issuekey in (GIT-1851, GIT-1159, GITCL-284, GITCL-254)`.

> **Info:** The Git Roll Up issue tab will find the best matching branch name using the Jira issue key to find it. For example, if you have a branch name of <code>v2.1-ABC-123</code>, that branch will be automatically selected when you open the Git Roll Up issue tab.

Sort the code statistics by clicking the respective **Sort** button then selecting the required sorting option.

<img src='/wp-content/uploads/gij-git-rollup-01.png' style='margin:25px auto;max-width:100%;display:block;' />

&nbsp;

Select roll up options by clicking the respective **Rollup** button.

<img src='/wp-content/uploads/gij-git-rollup-02.png' style='margin:25px auto;max-width:100%;display:block;' />

> **Tip:** To view the code diff of the file, click the corresponding  filename on the <b>Files</b> summary table. A dialog will appear displaying the file diff between the first and last revisions of the commit.

&nbsp;
* * *

[**Prev:** Jira issue page](/git-integration-for-jira-data-center/jira-issue-page-gij-self-managed)

[**Next:** Git Commits tab](/git-integration-for-jira-data-center/git-commits-tab-gij-self-managed)


