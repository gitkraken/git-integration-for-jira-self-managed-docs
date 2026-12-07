---

title: Require User PAT general setting in Jira Data Center
description: "Require Jira users to add personal access tokens in Git Integration for Jira Data Center before they can create branches or pull and merge requests from Jira."
post_date: "2022-05-05 18:46:09"
post_excerpt: "Require Jira users to add personal access tokens in Git Integration for Jira Data Center before they can create branches or pull and merge requests from Jira."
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
tags: [personal access tokens, require user pat, branch creation, pull requests, general settings]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "administration-gij-self-managed"
    nav_label: "Require User PAT general setting"
    nav_order: 40
    nav_parent: "general-settings-gij-self-managed"
    page_type: "content"
    card_icon: "settings"
    card_color: "amber"
    card_description: "Require Jira users to add personal access tokens before they can create branches or pull and merge requests from Jira"
    rank_math_description: "Require Jira users to add personal access tokens in Git Integration for Jira Data Center before they can create branches or pull and merge requests from Jira."
---

> **Info:** This setting is part of the <a href='/git-integration-for-jira-data-center/general-settings-gij-self-managed'><b>General Settings</b></a> configuration page.

> **Info:** For detailed information on this feature, see <a href='/git-integration-for-jira-data-center/require-personal-access-tokens-for-user-actions-create-branch-pull-request-gij-self-managed'>Documentation: Require user personal access tokens for branch and PR/MR creation</a>.

> **Tip:** <b style='background-color:#DEEAFE; padding:1px 5px; color:#0C42A3; border-radius:3px; margin: 0 5px; font-size: small;'>VERSION 3.8.1</b><br>
> Git Integration for Jira adds three new settings in the General settings configuration page:
> <ul style='margin-bottom:0px;'>
> <li>Repository Browser</li>
> <li>Source Code Diff Viewing</li>
> <li>Require user personal access tokens for branch and PR/MR creation (this page)</li>
> </ul>

<img src='/wp-content/uploads/gij-gitserver-gencfg-req-pat-tokens.png' style='margin:25px auto;max-width:100%;display:block;' />

When enabled, the Require User PAT setting in Git Integration for Jira Data Center requires Jira users to configure personal access tokens to allow them to create branches or pull requests from Jira.

<img src='/wp-content/uploads/gij-gitserver-create-pullreq-dlg-reqPAT.png' style='margin:25px auto;max-width:100%;display:block;' />

<img src='/wp-content/uploads/gij-gitserver-create-branch-req-user-pat-enabled-aws.png' style='margin:25px auto;max-width:100%;display:block;' />

The default setting is `Disabled` for new and existing Git Integration for Jira app installations. This setting is retained on restore/upgrade of the app.

If this setting is enabled (_checked_) in General settings, the users are required to setup personal access tokens for the connected repository and to be able to create branches and PR/MR from Jira. This general setting will override the repository and integration settings, regardless if they were set to `OFF`.

&nbsp;

### More on general settings

[Repository Browser general setting](/git-integration-for-jira-data-center/repository-Browser-general-setting-gij-self-managed)

[Source Code Diff Viewing general setting](/git-integration-for-jira-data-center/source-Code-Diff-Viewing-general-setting-gij-self-managed)

**Require User PAT general setting** (this page)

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

