---

title: Smart commits in Git Integration for Jira Data Center
description: "Use smart commits in Git Integration for Jira Data Center to log time or close Jira issues from a commit message, and check the setup they need."
post_date: "2022-05-06 17:49:39"
post_excerpt: "Use smart commits in Git Integration for Jira Data Center to log time or close Jira issues from a commit message, and check the setup they need."
product: Git Integration for Jira Data Center
feature: Smart Commits
content_type: how-to
audience: developer
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2024-09
llms_include: true
tags: [smart commits, commit messages, email matching, syntax, workflow]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Smart commits – Documentation"
    nav_order: 130
    nav_parent: "documentation-gij-self-managed"
    page_type: "index"
    card_icon: "git-commit"
    card_color: "blue"
    card_description: "Use smart commits to log time, comment on and transition Jira issues from a commit message, and check the setup requirements to make them work"
    rank_math_description: "Use smart commits in Git Integration for Jira Data Center to log time or close Jira issues from a commit message, and check the setup they need."
---

Git Integration for Jira Data Center supports smart commits, which let your team perform actions on Jira issues from a single commit. Users can enter the issue key and the desired action such as time tracking or closing an issue.

### Getting started

The smart commit processing is **active by default** and can be enabled/disabled via the git configuration page &nbsp;<img src='/wp-content/uploads/actions-icon.png' /> Actions ➜ **Edit integration/repository settings**:

<img src='/wp-content/uploads/gij-smart-commit-setting.png' width=374 height=80 style='display:block;margin:25px auto;max-width:100%' />

<div align='center'>
    <i>In Jira Server, Smart Commits is a setting toggle in the **Connect wizard** or the git<br>
    configuration page under <img src='/wp-content/uploads/actions-icon.png' /> Actions ➜ <b>Edit integration/repository settings</b>.<br>
    In Jira Cloud, this setting is always enabled.</i>
</div>

> **Info:** Smart commits support for project keys that has an underscore "_" character.<br>
> Smart commits support for all alphabet characters.<br>
> Smart commits support for case insensitive smart commits.

Smart commits configuration checklist:

*   **The Jira DVCS Connector Plugin is not required.**
    The Git Integration for Jira app has the functions of the connector plugin plus more integration support and features.

*   **Your Jira e-mail address and Git commit e-mail address matches.**
    The commit author's email should match exactly with a user's email in Jira. If they do not match, the application will add the commit as the app.

*   **E-mail address is not shared by other Jira users.**
    Verify that this email address is used by only one Jira user.

*   **Advanced:** Verify that the workflow conditions and validators are able to process successfully.

The Git Integration app supports smart commit by adding a simple syntax to a commit message.

The basic syntax for a Smart commit message is:

```java
<ISSUE_KEY> <ignored text> #<command> <optional command_params>
```

To know more about syntax, commands and examples on Smart Commits, see <a href='https://confluence.atlassian.com/bitbucket/processing-jira-software-issues-with-smart-commit-messages-298979931.html' target='_blank'><b>Processing Jira Software Issues with Smart Commit Messages</b></a> at the Atlassian website or proceed to the next page.

&nbsp;
* * *

[**Prev:** Linking git commits to Jira issues](/git-integration-for-jira-data-center/linking-git-commits-to-jira-issues-gij-self-managed)

[**Next:** Smart commit - Basic commands](/git-integration-for-jira-data-center/basic-commands-gij-self-managed)

&nbsp;

### More articles on Smart commits

[Basic commands](/git-integration-for-jira-data-center/basic-commands-gij-self-managed)

[Advanced examples](/git-integration-for-jira-data-center/advanced-examples-gij-self-managed)

[Workflow transitions](/git-integration-for-jira-data-center/workflow-transitions-gij-self-managed)

[Viewing workflows](/git-integration-for-jira-data-center/viewing-workflows-gij-self-managed/)

[Smart commit helper](/git-integration-for-jira-data-center/smart-commits-helper-gij-self-managed)

[Smart commits general setting](/git-integration-for-jira-data-center/smart-commits-general-setting-gij-self-managed)

[Jira workflow hooks (scripting)](/git-integration-for-jira-data-center/scripting-(jira-git-workflow-hooks)-gij-self-managed)


