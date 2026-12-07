---

title: Git triggers for Jira Automation in Jira Data Center
description: "Set up project or global Jira Automation rules in Jira Data Center that run on Git Integration for Jira triggers for branches, commits, and pull requests."
post_date: "2022-06-21 16:00:18"
post_excerpt: "Set up project or global Jira Automation rules in Jira Data Center that run on Git Integration for Jira triggers for branches, commits, and pull requests."
product: Git Integration for Jira Data Center
feature: Jira Automation
content_type: how-to
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: "4.3"
status: GA
last_verified: 2024-09
llms_include: true
tags: [jira automation, automation rules, triggers, project rules, global rules, automation for jira]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Git Integration + Jira Automation"
    nav_order: 90
    nav_parent: "features-gij-self-managed"
    page_type: "index"
    card_icon: "robot"
    card_color: "purple"
    card_description: "Set up Jira Automation rules that trigger on Git branch, commit and pull request events, at project or global level"
    rank_math_description: "Set up project or global Jira Automation rules in Jira Data Center that run on Git Integration for Jira triggers for branches, commits, and pull requests."
---

<b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>VERSION 4.3+</b><br>
<b style='background-color:#DEEAFE; padding:1px 5px; color:#0C42A3; border-radius:3px; margin: 0 5px; font-size: small;'>JIRA SERVER / DATA CENTER</b> &mdash; <b>AVAILABLE!</b><br>
<b style='background-color:#E2FCEF; padding:1px 5px; color:#006745; border-radius:3px; margin: 0 5px; font-size: small;'>JIRA CLOUD</b> &mdash; <b>AVAILABLE!</b>

&nbsp;

With Git Integration for Jira Data Center, Jira automation rules can start from Git events: a branch or commit created, or a pull request created, merged, or declined. Jira automation allows teams and groups to control processes and workflows using a rule to automate actions within Jira based on criteria.

The automation rules have 3 parts:

*   **Triggers** - Listens for events and starts the execution of a rule when a set condition is met.

*   **Conditions** - Set the scope of a rule with specific events tailored for your team.

*   **Actions** - Set automated tasks to perform when a condition is met.

&nbsp;

### Permissions

Any user with Browser Project permissions can create a rule.

&nbsp;

### Git Integration for Jira app supported triggers

We currently support the following triggers:

*   Branch created

*   Commit created

*   Pull request created

*   Pull request merged

*   Pull request declined


![](/wp-content/uploads/gij-jira-automation-supported-rules-triggers.jpg)

And thus, we will support all of these triggers in the coming releases. The presence of these triggers extends the automation capabilities of Jira by providing additional conditions.

&nbsp;

### Getting started with Automation for Jira

On Jira Cloud, the Automation for Jira app has been completely integrated into Jira Cloud and no longer exists as a standalone app in the Atlassian Marketplace.

For Jira Data Center 9.0 and later, there is no need to download Automation for Jira app separately as the functionality is already included in this version of Jira.

#### Downloading the app

1.  Go to [Automation for Jira - Data Center and Server](https://marketplace.atlassian.com/apps/1215460/automation-for-jira-data-center-and-server?hosting=datacenter&tab=overview) and start the free trial or buy it now.

2.  Login to your Atlassian account when prompted and generate a new license for the trial.

3.  <b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>IMPORTANT!</b> Make sure to copy your license and save it.

4.  Click **Download** to download the app to your local system.

> **Tip:** The Automation for Jira plugin is also available to install via the Manage apps page on your Jira instance. Click <b>Update</b> to try it out.

#### Installing the app

<b style='background-color:#EAE5FE; padding:1px 5px; color:#412C92; border-radius:3px; margin: 0 5px 0 0; font-size: small;'>REQUIRES ADMIN ACCESS</b>

1.  On your Jira Server/Data Center instance, navigate to Manage apps (Jira settings ➜ Apps ➜ **Manage apps**).

    ![](/wp-content/uploads/gij-jira-admin-cfg-manage-apps-upload-app-sel-c.png)

2.  Click **Upload app** and locate the downloaded A4J JAR file.

3.  After the installation, look under the User-installed apps and open the **Automation for Jira** tab.

4.  Paste the license key into the provided box then click **Update**.

&nbsp;

### General settings for Automation for Jira (A4J)

<b style='background-color:#EAE5FE; padding:1px 5px; color:#412C92; border-radius:3px; margin: 0 5px 0 0; font-size: small;'>ADMINS</b>

Before you can use the full extent of the Jira Automation feature, make sure that it is enabled in the Git Integration for Jira app General settings.

<img src='/wp-content/uploads/gij-jira-server-gen-cfg-jira-automation-setting.png' style='margin:25px auto;max-width:100%;display:block;' />

&nbsp;

### How to set up automation templates

Create a rule to configure triggers and actions for automating tasks. There are two levels:

#### Project level (projects)

Project rules only apply within specific projects.

![](/wp-content/uploads/gij-gitserverdc-jira-automation-project-level-loc.png)

1.  Open a project to work on, then go to ![](/wp-content/uploads/gij-jira-sys-admin-icon.png) **Project settings**.

2.  On the Project settings sidebar, click **Automation**.

3.  On the Automation screen, click **Project rules.**

    *   <b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>OPTIONAL</b> Click **Add template rules** to add built-in preset automation rules generated by Git Integration for Jira app to the current project.

4.  Click **Create rule** (adjacent to **...**) to manually create a new automation rule for the current project. Skip the tour, if prompted, then proceed to start creating the new rule.

5.  Configure triggers, conditions and actions for this rule.

    ![](/wp-content/uploads/gij-gitserverdc-create-automation-rule-example-422.png)

6.  For the above example:

    *   **TRIGGER** – This rule will trigger when a pull request is created.

    *   **CONDITION** – When the status of the Jira issue is IN PROGRESS, it will perform the actions below.

    *   **ACTIONS** – If the condition(s) are met, the rule will fire up the action(s) -- assigns the issue to a specific group REVIEWERS and transitions the Jira issue to <b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>IN REVIEW</b>.

7.  Enter a descriptive name for this rule in the provided box.

8.  Click **Turn it on** to publish and activate it. The new rule is added to the automation list.


![](/wp-content/uploads/gij-gitserverdc-create-automation-rule-list-422.png)

&nbsp;

#### Global administration level (system)

Global rules apply to all projects. If there are similar automation rule triggers from one or more projects, the global rule is executed first.

The steps for creating automation rules for global level is exactly the same as the Project level instructions.

1.  Access the global automation rules via ![](/wp-content/uploads/actions-icon.png) Jira settings ➜ **System**.

    ![](/wp-content/uploads/gij-gitserverdc-system-menu-sidebar-automation-sel.png)

2.  On the sidebar under Automation for Jira, click **Automation rules**.

3.  Click **Create rules**.

4.  Configure triggers, conditions and actions for this rule.

    ![](/wp-content/uploads/gij-gitserverdc-create-automation-rule-example-global-422.png)

    *   **TRIGGER** – This rule will trigger when a commit is created.

    *   **CONDITION** – When the ASSIGNEE is the commit author, it will perform the action(s) below.

    *   **ACTIONS** – If the condition(s) are met, the rule will fire up the actions – assign the issue to a specific group TESTERS and transitions the Jira issue to IN TESTING.

5.  Enter a descriptive name for this rule in the provided box.

6.  Click **Turn it on** to publish and activate it. The new rule is added to the automation list.


![](/wp-content/uploads/gij-gitserverdc-create-automation-rule-list-global-422.png)

&nbsp;

### Known issue

> **Info:** The limitation of Git Integration for Jira (GIJ) app not working with Automation for Jira (A4J) Lite is not a GIJ limitation but an Atlassian limitation.

&nbsp;

### Advanced Examples

For advanced examples, see sub-page [Automation Advanced Examples](/git-integration-for-jira-data-center/git-integration-plus-jira-automation-advanced-examples-gij-self-managed/).

&nbsp;

### More related topics about Jira automation

*   [A4J advanced examples](/git-integration-for-jira-data-center/Git-integration-plus-Jira-automation-advanced-examples-gij-self-managed/)

*   [A4J library templates](/git-integration-for-jira-data-center/Git-Integration-for-Jira-automation-template-library/)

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

**Git Integration + Jira Automation** (this page)

[Enforced git permissions for Jira users – Features](/git-integration-for-jira-data-center/enforced-git-permissions-for-jira-users-gij-self-managed/) (Git Integration for Jira Data Center)

[Shared reindex queue between DC nodes](/git-integration-for-jira-data-center/shared-reindex-queue-between-dc-nodes-gij-self-managed/) (Git Integration for Jira Data Center)

[Smart commits overview](/git-integration-for-jira-data-center/smart-commits-overview-gij-self-managed/) (Git Integration for Jira Data Center)

[Associate Pull/Merge Requests to Issues Based on Commits](/git-integration-for-jira-data-center/associate-pull-merge-requests-to-issues-based-on-commits-gij-self-managed/) (Git Integration for Jira Data Center)

[Creating branches](/git-integration-for-jira-data-center/creating-branches-gij-self-managed/) (Git Integration for Jira Data Center)

[Creating pull/merge requests](/git-integration-for-jira-data-center/creating-pull-merge-requests-gij-self-managed/) (Git Integration for Jira Data Center)

[Issue Git integration panel – Features](/git-integration-for-jira-data-center/issue-git-integration-panel-gij-self-managed/) (Git Integration for Jira Data Center)

