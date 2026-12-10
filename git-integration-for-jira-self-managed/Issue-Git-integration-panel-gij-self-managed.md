---

title: Issue Git integration panel in Jira Data Center
description: "On each Jira Data Center issue, the Git integration panel lists commits, branches, pull/merge requests, and tags, and a Jira administrator can turn it off."
post_date: "2022-05-05 20:20:56"
post_excerpt: "On each Jira Data Center issue, the Git integration panel lists commits, branches, pull/merge requests, and tags, and a Jira administrator can turn it off."
product: Git Integration for Jira Data Center
feature: Development Panel
content_type: concept
audience: developer
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2024-09
llms_include: true
tags: [git integration panel, development panel, commits, branches, pull requests, tags]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Issue Git integration panel – Features"
    nav_order: 160
    nav_parent: "features-gij-self-managed"
    page_type: "content"
    card_icon: "layout-sidebar-right"
    card_color: "purple"
    card_description: "Learn what the Git integration panel on a Jira issue shows and how a Jira administrator enables or disables it"
    rank_math_description: "On each Jira Data Center issue, the Git integration panel lists commits, branches, pull/merge requests, and tags, and a Jira administrator can turn it off."
---

> **Note:** By default, <a href='https://marketplace.atlassian.com/4984'>Git Integration for Jira</a> has the Git integration panel enabled. (<a href='#how-can-a-jira-administrator-enable-or-disable-the-issue-git-integration-development-panel'>How to disable?</a>)

> **Warning:** The <b>View developer tools</b> <i>permission</i> is required to view the Issue Git integration panel. Jira users must also have the <b>Browse Project</b> <i>permissions</i> to a project associated with a repository to view.

&nbsp;

### Overview

The Issue Git integration panel in Git Integration for Jira Data Center displays:

<ul>
    <li>
        <b>Git Commits:</b> number of commits and link to <a href='/git-integration-for-jira-data-center/git-commits-tab-gij-self-managed'>Git Commits Issue Tab</a>, link to <a href='/git-integration-for-jira-data-center/git-roll-up-tab-docs-gij-self-managed'>Git Roll Up Issue Tab</a>.
    </li>
    <li>
        <b>Branches:</b> Create branch function, list of branches associated to Jira issue (Jira issue key must be in branch title).<br><b style='background-color:#E2FCEF; padding:1px 5px; color:#006745; border-radius:3px; margin: 0 5px; font-size: small;'>NEW v4.17+</b> The main branch can now be displayed in the Branches list. This is controlled by <a href='/git-integration-for-jira-data-center/git-integration-features-gij-self-managed/#issue-git-integration-panel'>enabling/disabling this General setting</a> under Issue Git integration panel.
    </li>
    <li>
        <b>Pull/Merge Requests:</b> Create pull/merge request function, list of pull/merge requests associated to Jira issue (Jira issue key must be in PR/MR title), status of pull/merge request
    </li>
    <li>
        <b>Tags:</b> git tags associated to Jira issue (via associated commit). Tags are sometimes referred to as Releases in some products.
    </li>
</ul>

![](/wp-content/uploads/gij-gitserver-git-integration-panel-view-417.png)

&nbsp;

### How can a Jira administrator enable or disable the Issue Git integration development panel?

1.  Install the [Git Integration for Jira](https://marketplace.atlassian.com/4984) app.

2.  Navigate to the [**General settings**](/git-integration-for-jira-data-center/general-settings-docs-gij-self-managed) page of the application.

3.  Enable or disable the setting: `Show Git integration panel on issue pages`.

4.  Click **Update** button.

&nbsp;

![](/wp-content/uploads/gij-gitserver-gencfg-dev-panel-sel-417.png)

> **Info:** <b>Contact us</b><br>
> If you still have a question - reach out to our <a href='https://help.gitkraken.com/git-integration-for-jira-data-center/gij-self-hosted-contact-support/'>Support Desk</a> or email us at <a href='mailto:gijsupport@gitkraken.com'>gijsupport@gitkraken.com</a>.

&nbsp;

### See more Git Integration for Jira app features

[Manager permissions](/git-integration-for-jira-data-center/manager-permissions-gij-self-managed) (Git Integration for Jira Data Center)

[Cancel indexing](/git-integration-for-jira-data-center/cancel-indexing-revision-indexing-gij-self-managed/) (Git Integration for Jira Data Center)

[Pull request filters](/git-integration-for-jira-data-center/pull-request-filters-gij-self-managed/) (Git Integration for Jira Data Center)

[Tag filters](/git-integration-for-jira-data-center/tag-filters-gij-self-managed/) (Git Integration for Jira Data Center)

[Indexing queue viewer](/git-integration-for-jira-data-center/indexing-queue-viewer-gij-self-managed/) (Git Integration for Jira Data Center)

[Deep linking feature](/git-integration-for-jira-data-center/deeplinking-feature-gij-self-managed/) (Git Integration for Jira Data Center)

[GitHub App integration](/git-integration-for-jira-data-center/github-app-integration-gij-self-managed/) (Git Integration for Jira Data Center)

[Git Integration + ScriptRunner](/git-integration-for-jira-data-center/gij-plus-scriptrunner-gij-self-managed/) (Git Integration for Jira Data Center)

[Git Integration + Jira Automation](/git-integration-for-jira-data-center/git-integration-plus-jira-automation-gij-self-managed/) (Git Integration for Jira Data Center)

[Enforced git permissions for Jira users – Features](/git-integration-for-jira-data-center/enforced-git-permissions-for-jira-users-gij-self-managed/) (Git Integration for Jira Data Center)

[Shared reindex queue between DC nodes](/git-integration-for-jira-data-center/shared-reindex-queue-between-dc-nodes-gij-self-managed/) (Git Integration for Jira Data Center)

[Smart commits overview](/git-integration-for-jira-data-center/smart-commits-overview-gij-self-managed/) (Git Integration for Jira Data Center)

[Associate Pull/Merge Requests to Issues Based on Commits](/git-integration-for-jira-data-center/associate-pull-merge-requests-to-issues-based-on-commits-gij-self-managed/) (Git Integration for Jira Data Center)

[Creating branches](/git-integration-for-jira-data-center/creating-branches-gij-self-managed/) (Git Integration for Jira Data Center)

[Creating pull/merge requests](/git-integration-for-jira-data-center/creating-pull-merge-requests-gij-self-managed/) (Git Integration for Jira Data Center)

**Issue Git integration panel – Features** (this page)

