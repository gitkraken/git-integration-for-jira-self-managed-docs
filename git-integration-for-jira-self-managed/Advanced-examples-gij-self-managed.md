---

title: Advanced smart commit examples for Jira Data Center
description: "Combine several smart commit actions and Jira issues in one commit message for Git Integration for Jira Data Center, including multi-line messages."
post_date: "2022-05-06 19:07:04"
post_excerpt: "Combine several smart commit actions and Jira issues in one commit message for Git Integration for Jira Data Center, including multi-line messages."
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
tags: [smart commits, examples, time tracking, comments, resolve, multi-line commits]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Smart commits – Advanced examples"
    nav_order: 20
    nav_parent: "smart-commits-gij-self-managed"
    page_type: "content"
    card_icon: "git-commit"
    card_color: "blue"
    card_description: "See smart commit examples that combine actions and issues, including time logging, comments, resolving and multi-line commit messages"
    rank_math_description: "Combine several smart commit actions and Jira issues in one commit message for Git Integration for Jira Data Center, including multi-line messages."
---

A single smart commit in Git Integration for Jira Data Center can run several actions on several Jira issues, and a smart commit message can span multiple lines.

<!-- smart commits advanced examples -->

### A single action on a single issue

**TEST-100** **#time** 2w 1d 4h 30m _This is a time log comment_

Records the specified worklog `#time` of **2 weeks, 1 day, 4 hours and 30 minutes** and adds worklog comment "_This is a time log comment_" to the issue, TEST-100.

* * *

### Multiple actions on a single issue

**TEST-100** **#time** 4h 30m _Fix null pointers_ **#comment** _Fixed code_ **#resolve**

Logs specified `#time` of **4 hours and 30 minutes** and add worklog comment "_Fixed null pointers_" to the issue, TEST-100; adds the `#comment` "Fixed code" and resolves the issue.

* * *

### A single action on multiple issues

**TEST-100 TEST-101 TEST-102** **#resolve**

Resolves specified issues.

* * *

### Multiple actions on multiple issues

**TEST-100 TEST-101 TEST-102** **#resolve** **#time** 2d 4h **#comment** _Fixed code_

Resolves specified issues; logs specified `#time` of **2 days and 4 hours** and adds `#comment` "Fixed code" against the issues.

> **Info:** Support is already implemented for multi-line commit messages with smart commits.

* * *

### Multi-line examples

The following examples show correct usage of the smart commit message (multi-line):

```bash
TST-1 implemented feature 1
TST-1 \#comment some comment
in Jira
on several lines
TST-1 \#resolve
TST-2 \#time 1h 30m
```

_In this example, an issue key that is present on every line is a valid multi-line commit message._

* * *

```bash
TST-1 implemented feature 1
\#comment some comment
in Jira on several lines
\#resolve TST-2
\#time 1h 30m
```

_This is the equivalent smart commit message based from the example._

* * *

```bash
TEST-3 Background color of settings should be lighter
TEST-3 \#in-progress \#time 1h
TEST-4 resolve TEST-2 \#resolve
```

_This example, containing several issue keys, is also a valid multi-line smart commit message._

&nbsp;
* * *

[**Prev:** Smart commit - Basic commands](/git-integration-for-jira-data-center/)

[**Next:** Workflow transitions](/git-integration-for-jira-data-center/workflow-transitions-gij-self-managed)


