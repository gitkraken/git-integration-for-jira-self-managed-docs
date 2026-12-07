---

title: Git commits issue and project tabs in Jira Data Center
description: "Choose which Jira Data Center projects show the Git Commits issue and project tabs, set the commit sort order, and limit how many commits are displayed."
post_date: "2022-05-05 18:46:09"
post_excerpt: "Choose which Jira Data Center projects show the Git Commits issue and project tabs, set the commit sort order, and limit how many commits are displayed."
product: Git Integration for Jira Data Center
feature: General Settings
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [n/a]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [git commits tab, project tab, sort order, commits limit, performance]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "administration-gij-self-managed"
    nav_label: "Git commits issue and project tabs"
    nav_order: 60
    nav_parent: "general-settings-gij-self-managed"
    page_type: "content"
    card_icon: "settings"
    card_color: "amber"
    card_description: "Choose which projects show the Git Commits issue and project tabs, set the commit sort order, and limit how many commits are displayed"
    rank_math_description: "Choose which Jira Data Center projects show the Git Commits issue and project tabs, set the commit sort order, and limit how many commits are displayed."
---

<!-- GENERAL SETTINGS -->

> **Info:** This setting is part of the <a href='/git-integration-for-jira-data-center/general-settings-gij-self-managed'><b>General Settings</b></a> configuration page.

This Git Integration for Jira Data Center setting affects how the information is displayed in the **Git commits issue** and **Project** tabs on the Jira issue.

<img src='/wp-content/uploads/gij-gitserver-gencfg-git-commits-issue-and-proj-tabs.png' style='display:block;margin:25px auto;max-width:100%;' />

**Do not display**<br>
This tab is not displayed on the **Issue** and **Project** screens for all Jira projects.

**Show for all projects**<br>
This tab will be displayed on the issue and project screens for all Jira projects.

**Show for selected projects**<br>
This tab will only be displayed on the issue and project screens on selected projects. Define one or more required projects into the textbox.

&nbsp;

### Reverse commit tab sort order

Turn this setting to `ON` to sort commits in the Git Commits tab from newest (top) to oldest (bottom). Set this to off to sort commits from oldest (top) to newest (bottom). This setting is `ON` by default. On app upgrade, it defaults to `ON`.

> **Info:** This only sets the default sorting of commits when opening/loading the Git Commits tab.

&nbsp;

### Commits limit

_Required_. Set the maximum number of commits to display on the Jira issue Git Commits tab. The default setting is **20**.

> **Warning:** Increasing this value impacts Jira display performance.

&nbsp;

### More on General settings

[Repository Browser general setting](/git-integration-for-jira-data-center/repository-Browser-general-setting-gij-self-managed)

[Source Code Diff Viewing general setting](/git-integration-for-jira-data-center/source-Code-Diff-Viewing-general-setting-gij-self-managed)

[Require User PAT general setting](/git-integration-for-jira-data-center/require-User-PAT-general-setting-gij-self-managed)

[Enforce Git service permissions setting](/git-integration-for-jira-data-center/enforce-Git-service-permissions-gij-self-managed)

[Git roll up issue tab setting](/git-integration-for-jira-data-center/git-roll-up-tab-setting-gij-self-managed)

**Git commits issue and project tabs setting** (this page)

[Git integration features settings](/git-integration-for-jira-data-center/git-integration-features-gij-self-managed)

[Enable Automation for Jira general setting](/git-integration-for-jira-data-center/enable-Automation-for-Jira-general-setting-gij-self-managed)

[Audit log settings](/git-integration-for-jira-data-center/audit-log-settings-gij-self-managed)

[Branch and pull request settings (formerly Git Integration Options)](/git-integration-for-jira-data-center/branch-and-pull-request-settings-(formerly-Git-Integration-Options)-gij-self-managed)

[Email settings](/git-integration-for-jira-data-center/email-settings-gij-self-managed)

[Scheduled jobs settings](/git-integration-for-jira-data-center/scheduled-jobs-gij-self-managed)

[Per node repository indexing setting](/git-integration-for-jira-data-center/Per-Node-Repository-Indexing-gij-self-managed)

[Repositories garbage collection checker settings](/git-integration-for-jira-data-center/Repositories-garbage-collection-checker-gij-self-managed)

[Diff settings](/git-integration-for-jira-data-center/Diff-Settings-gij-self-managed)

[Discard cloned files in Jira HOME directory setting](/git-integration-for-jira-data-center/Discard-cloned-files-in-Jira-home-directory-gij-self-managed)

[Git operations timeout](/git-integration-fpr-jira-data-center/git-operations-timeout-gij-self-managed)

[Cache sizes settings](/git-integration-for-jira-data-center/cache-sizes-settings-gij-self-managed)

