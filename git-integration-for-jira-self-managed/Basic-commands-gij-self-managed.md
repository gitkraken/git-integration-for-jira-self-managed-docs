---

title: Basic smart commit commands in Git Integration for Jira Data Center
description: "Write #comment, #time, #assign, #fixversion, #label, and transition smart commits in Git Integration for Jira Data Center, with syntax and examples for each."
post_date: "2022-05-06 19:07:04"
post_excerpt: "Write #comment, #time, #assign, #fixversion, #label, and transition smart commits in Git Integration for Jira Data Center, with syntax and examples for each."
product: Git Integration for Jira Data Center
feature: Smart Commits
content_type: reference
audience: developer
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [smart commits, comment, time, transitions, assign, fixversion, label]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Smart commits — Basic commands"
    nav_order: 10
    nav_parent: "smart-commits-gij-self-managed"
    page_type: "content"
    card_icon: "git-commit"
    card_color: "blue"
    card_description: "Learn the smart commit commands for comments, time logging, transitions, assignment, fix and affects versions and labels, with syntax and examples"
    rank_math_description: "Write #comment, #time, #assign, #fixversion, #label, and transition smart commits in Git Integration for Jira Data Center, with syntax and examples for each."
---

Smart commit commands in your commit messages let Git Integration for Jira Data Center comment on Jira issues, log time, transition and assign issues, and add fix versions, affects versions, and labels.

## \#comment

> **Info:** This command works both in Jira Server/Cloud.

The `#comment` command will add a comment to a Jira issue.

**Syntax: ISSUE\_KEY** **#comment** `[your comment text]`

Examples:<br>
`GIT-264 #comment Resolved conflicts.`<br>
`GIT-1720 #comment Plugin version change from 2.8.2 to 2.8.3. Build number change from 69 to 70.`

The examples will add the specified comment text against the Jira issues.

> **Warning:** The committers’ email address in the git configuration must match with the email address of the corresponding Jira user (or vice versa) to comment on issues.

&nbsp;

## \#time

> **Info:** This command works both in Jira Server/Cloud.

The `#time` command will record time tracking information against a Jira issue.

**Syntax:** **ISSUE\_KEY** **\#time** \[Some amount in Jira time syntax\] `[Your worklog comment text]`

Examples:<br>
`GIT-264 #time 1w 6d 13h 52m Total work logged.`<br>
`GIT-1720 #time 1h 20m `Merged to master. Released to marketplace.`

The examples will add the respective time and worklog comment text against the Jira issues.

> **Tip:** The Jira time tracking feature allows users to log the length of time spent working on issues. Jira administrators must have enabled this feature for this smart commit to work.

&nbsp;

## \#\<transition-name\>

> **Info:** This command works both in Jira Server/Cloud.

> **Warning:** The Jira user must have the appropriate project permissions to be able to transition issues.

The `#<transition-name>` command will move the Jira issue to a particular workflow state.

**Syntax:** **ISSUE\_KEY** **\#\<transition-name\>** `[Your commit comment text]`

Examples:<br>
`GIT-264 #code-review For review.`<br>
`GIT-1720 #close Closing ticket. #comment Tasks completed.`

**1** - The first example will transition the Jira issue to the specified workflow state and adds the comment message to the commit.

**2** - The second example will transition the Jira issue to the specified workflow state, adds the comment "_**Closing ticket**_" to the Comment tab and adds the specified comment, "_**Task completed**_", to the mentioned Jira issue.

> **Info:** <b>With Example #2</b><br>
> For Jira Server/DC, only the mentioned <code>#comment</code> text is added to the <b>Commits</b> tab.

For more information on transitions and workflow names and how they work, see [Workflow Transitions](/git-integration-for-jira-data-center/workflow-transitions-gij-self-managed).

&nbsp;

## \#assign

> **Info:** This command works both in Jira Server/Cloud.

The `#assign` command will assign the particular issue to the specified Jira user.

**Syntax:** **ISSUE\_KEY** **\#assign** `[Jira username or email of Jira user]`

Examples:<br>
`GIT-1925 #assign johnsmith`<br>
`GIT-1961 #assign johnsmith@example.com`

&nbsp;

## \#fixversion

> **Info:** This command only works in Jira Server. It does not work in Jira Cloud.

The `#fixversion` command will add a Fix Version/s details tag to the specified issue.

**Syntax: ISSUE\_KEY \#fixversion** `[project version]`

Examples:<br>
`GIT-1628 #fixversion 2.9.6`<br>
`GIT-1628 #fixversion 2.9.5 #fixversion 2.9.6`

*   The first example adds fix version tag **2.9.6** to the issue, `GIT-1628`.

*   The second example adds fix version tags **2.9.5** and **2.9.6** to the issue, `GIT-1628`.

    If there was an initial Fix Version tag on the specified issue, a `#fixversion` command will append the new Fix Version tag to it.

    **For instance:**<br>
    The Fix Version tag, `2.9.4`, already exists in issue **GIT-1254**.

    Performing the smart commit, **GIT-1254** **\#fixversion** `2.9.5`, will give a result of: &nbsp; `Fix Version/s: 2.9.4, 2.9.5`

<br>

## \#affectsversion

> **Info:** This command only works in Jira Server. It does not work in Jira Cloud

The `#affectsversion` command will add an Affect Version/s details tag to the specified issue.

**Syntax: ISSUE\_KEY \#affectsversion** `[project version]`

Example:<br>
`GIT-1582 #affectsversion 2.9.6`

The `#affectsversion` command works the same way as `#fixversion`. However, it appends Affect Version/s tag instead to the specified issue.

&nbsp;

## \#label

> **Info:** This command works both in Jira Server/Cloud.

> **Tip:** Already available in Jira Cloud<br>
> <b>v3.5+</b> Available in Jira Server

The `#label` command will add a new label to a Jira issue. If more than one Jira issue is referenced, the labels are added to all mentioned Jira issues. Multiple labels can be created by putting spaces between words.

**Syntax: ISSUE\_KEY(S) \#label** `[label1] .. [labeln]`

Examples:<br>
`GITCL-443 #label bucketbreakfix bucketenhancement`<br>
`GITCL-443 GITCL-247 GITCL-214 #label admin@example.com user1@example.com requested-feature new-feature #comment Return email when implemented`

&nbsp;
* * *

[**Prev:** Smart commits (index)](/git-integration-for-jira-data-center/smart-commits-gij-self-managed)

[**Next:** Smart commits - Advanced examples](/git-integration-for-jira-data-center/Advanced-examples-gij-self-managed)


