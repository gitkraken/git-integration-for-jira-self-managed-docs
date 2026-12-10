---

title: Repository Browser general setting in Jira Data Center
description: "A general setting turns the Repository Browser in Git Integration for Jira Data Center on or off for all users and overrides repository settings."
post_date: "2022-05-05 18:46:09"
post_excerpt: "A general setting turns the Repository Browser in Git Integration for Jira Data Center on or off for all users and overrides repository settings."
product: Git Integration for Jira Data Center
feature: General Settings
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [n/a]
role_required: [Jira Administrator]
version_required: "3.8.1"
status: GA
last_verified: 2023-08
llms_include: true
tags: [repository browser, git menu, general settings, integration settings]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "administration-gij-self-managed"
    nav_label: "Repository Browser general setting"
    nav_order: 10
    nav_parent: "general-settings-gij-self-managed"
    page_type: "content"
    card_icon: "settings"
    card_color: "amber"
    card_description: "Enable or disable the Repository Browser for all users, overriding repository and integration level settings"
    rank_math_description: "A general setting turns the Repository Browser in Git Integration for Jira Data Center on or off for all users and overrides repository settings."
---

> **Info:** This setting is part of the <a href='/git-integration-for-jira-data-center/general-settings-gij-self-managed'><b>General Settings</b></a> configuration page.

> **Info:** For detailed information on this feature, see <a href='/git-integration-for-jira-data-center/repository-browser-gij-self-managed'>Documentation: Repository Browser</a>.

> **Tip:** <b style='background-color:#DEEAFE; padding:1px 5px; color:#0C42A3; border-radius:3px; margin: 0 5px; font-size: small;'>VERSION 3.8.1</b><br>
> Git Integration for Jira adds three new settings in the General settings configuration page:
> <ul>
> <li>Repository Browser (this page)</li>
> <li>Source Code Diff Viewing</li>
> <li>Require user personal access tokens for branch and PR/MR creation</li>
> </ul>

<img src='/wp-content/uploads/gij-gitserver-gencfg-repo-browser.png' alt='Repository browser setting in General settings (enabled checked)' style='margin:25px auto;max-width:100%;display:block;' />

In Git Integration for Jira Data Center, the [Repository Browser](/git-integration-for-jira-data-center/repository-browser-gij-self-managed) allows users to view git repositories of configured projects.

The default setting is `Enabled` for new and existing Git Integration for Jira app installations. This setting is retained on restore/upgrade of the app.

If this setting is disabled (_unchecked_) in General settings, the **Git** dashboard menu will not be available for any user except administrators (to have access to the Manage repositories shortcut). When set to `Disabled`, it also overrides repository and integration settings, thereby, setting them also to `Disabled`.

* * *

&nbsp;

### More on general settings

**Repository Browser general setting** (this page)

[Source Code Diff Viewing general setting](/git-integration-for-jira-data-center/source-Code-Diff-Viewing-general-setting-gij-self-managed)

[Require User PAT general setting](/git-integration-for-jira-data-center/require-User-PAT-general-setting-gij-self-managed)

[Enforce Git service permissions setting](/git-integration-for-jira-data-center/enforce-Git-service-permissions-gij-self-managed)

[Git roll up issue tab setting](/git-integration-for-jira-data-center/git-roll-up-tab-setting-gij-self-managed)

[Git commits issue and project tabs setting](/git-integration-for-jira-data-center/git-commits-issue-and-project-tabs-gij-self-managed)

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

[Git data processing age limit general setting](/git-integration-for-jira-data-center/Git-data-processing-age-limit-general-settings-gij-self-managed)

[Cache sizes settings](/git-integration-for-jira-data-center/cache-sizes-settings-gij-self-managed)

