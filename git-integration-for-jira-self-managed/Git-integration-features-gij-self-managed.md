---

title: Git integration features settings in Jira Data Center
description: "Git Integration for Jira Data Center lets admins turn GitKraken and GitLens deep links, Git tags, JQL search, and activity stream commits on or off."
post_date: "2022-05-05 18:46:09"
post_excerpt: "Git Integration for Jira Data Center lets admins turn GitKraken and GitLens deep links, Git tags, JQL search, and activity stream commits on or off."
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
tags: [deep linking, gitkraken, gitlens, jql searching, activity stream, git tags, development panel]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "administration-gij-self-managed"
    nav_label: "Git integration features"
    nav_order: 70
    nav_parent: "general-settings-gij-self-managed"
    page_type: "content"
    card_icon: "settings"
    card_color: "amber"
    card_description: "Enable or disable GitKraken and GitLens deep links, Last Updated changes, the development panel, Git tags, JQL search and the activity stream"
    rank_math_description: "Git Integration for Jira Data Center lets admins turn GitKraken and GitLens deep links, Git tags, JQL search, and activity stream commits on or off."
---

> **Info:** This setting is part of the <a href='/git-integration-for-jira-data-center/general-settings-gij-self-managed'><b>General Settings</b></a> configuration page.

The Git integration features settings turn Git Integration for Jira Data Center features on or off: GitKraken and GitLens deep links, the Git integration panel and its Git tags on issue pages, JQL searching, and commits in the Jira activity stream. They also set whether new commits change the _Last Updated_ field of Jira issues.

<img src='/wp-content/uploads/gij-gitserver-gencfg-git-integration-options-417.png' style='display:block;margin:25px auto;max-width:100%;' />

<br>

**Settings index:**
- [GitKraken integration](#gitkraken-integration)
- [Jira issue updates](#jira-issue-updates)
- [Issue git integration panel](#issue-git-integration-panel)
- [JQL searching](#jql-searching)
- [Git activity stream](#git-activity-stream)
- [More on general settings](#more-on-general-settings)

&nbsp;
* * *
&nbsp;

### GitKraken integration

<b style='background-color:#DEEAFE; padding:1px 5px; color:#0C42A3; border-radius:3px; margin: 0 5px; font-size: small;'>VERSION 3.9+</b>

On the General settings page, enable/disable the GitKraken deep linking feature for Jira issue development panel and Git Commits tab. This will allow access to the deep links at these locations which opens the respective commit, branches and repositories with GitKraken git client. For more information on this feature, see [Deep linking to the GitKraken client](/git-integration-for-jira-data-center/deep-linking-to-the-gitkraken-git-client-gij-self-managed).

&nbsp;

### GitLens integration

<b style='background-color:#DEEAFE; padding:1px 5px; color:#0C42A3; border-radius:3px; margin: 0 5px; font-size: small;'>VERSION 4.15+</b>

On the General settings page, enable/disable the GitLens deep linking feature for Jira issue development panel and Git Commits tab. This will allow access to the GitLens deep links at these locations which opens the respective commit, branches and repositories with GitKraken git client. For more information on this feature, see [Deep linking to the GitLens client](/git-integration-for-jira-data-center/deep-linking-into-gitlens-gij-self-managed).

&nbsp;

### Jira issue updates

Enable/disable the setting to allow new commits to change the _Last Updated_ field.  Default is _**enabled**_.  For more information about this setting, see section [Reindexing – Reindex and updatedDate Filter](/git-integration-for-jira-data-center/reindexing-gij-self-managed).

> **Tip:** Disabling this setting will improve Jira performance.

&nbsp;

### Issue git integration panel

<img src='/wp-content/uploads/gij-jira-issue-dev-panel.png' style='display:block;margin:25px auto;max-width:100%' />

**Show Git integration panel on issue pages**<br>
Enable/disable this setting to have Git Integration for Jira app show/hide the _Git Integration_ section on the Jira issue developer panel.

For more information, see [Jira git integration development panel](/git-integration-for-jira-data-center/jira-git-integration-development-panel-gij-self-managed).

**Show main branch under the Branches section in Git Integration panel**<br>
Enable/disable this setting to show/hide the "main" branch under the Branches list on the Jira issue Git development integration panel.

**Calculate and show Git tags in the Git integration panel**<br>
Enable/disable the setting to have Git Integration for Jira app calculate and show the Git tags in the Git Integration panel.

For more information, see [Git Tags](/git-integration-for-jira-data-center/git-tags-gij-self-managed).

> **Tip:** Disabling this setting will improve Jira performance.

&nbsp;

### JQL searching

Enables/disables the ability to use the JQL functions within the Git Integration for Jira app.

The default state for new Git for Jira app installation is **Enabled**. This setting will be automatically enabled when doing an upgrade from previous versions of the Git Integration for Jira app.

For more information, see [JQL searching](/git-integration-for-jira-data-center/jql-searching-gij-self-managed).

> **Tip:** Disabling this setting will improve Jira performance.

&nbsp;

### Git activity stream

Enable/disable the setting whether to show git commits in the Jira activity stream (Issue page or dashboard widget) or not.

For in-place upgrade of the Git Integration for Jira app, this setting is turned _off_ by default.  For new installation, the default state is enabled.

> **Note:** Only the commits that are <a href='/git-integration-for-jira-data-center/linking-git-commits-to-jira-issues-gij-self-managed'>linked to Jira issues</a> will show on the Jira Activity Stream (not all commits in repositories).

> **Tip:** Disabling this setting will improve Jira performance.

&nbsp;

### More on general settings

[Repository Browser general setting](/git-integration-for-jira-data-center/repository-Browser-general-setting-gij-self-managed)

[Source Code Diff Viewing general setting](/git-integration-for-jira-data-center/source-Code-Diff-Viewing-general-setting-gij-self-managed)

[Require User PAT general setting](/git-integration-for-jira-data-center/require-User-PAT-general-setting-gij-self-managed)

[Enforce Git service permissions setting](/git-integration-for-jira-data-center/enforce-Git-service-permissions-gij-self-managed)

[Git roll up issue tab setting](/git-integration-for-jira-data-center/git-roll-up-tab-setting-gij-self-managed)

[Git commits issue and project tabs setting](/git-integration-for-jira-data-center/git-commits-issue-and-project-tabs-gij-self-managed)

**Git integration features settings** (this page)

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

