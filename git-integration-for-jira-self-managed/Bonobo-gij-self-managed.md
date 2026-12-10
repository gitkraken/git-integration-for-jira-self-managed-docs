---

title: Bonobo with Git Integration for Jira Data Center
description: "Connect a Bonobo Git Server repository to Jira Data Center, configure Bonobo web links, and view linked commits in Jira issues."
post_date: "2022-05-06 15:03:21"
post_excerpt: "Connect a Bonobo Git Server repository to Jira Data Center, configure Bonobo web links, and view linked commits in Jira issues."
product: Git Integration for Jira Data Center
feature: Integrations
content_type: integration
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [bonobo]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [bonobo, single repository, web links, git commits tab]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "integration-guides-gij-self-managed"
    nav_label: "Bonobo"
    nav_order: 120
    nav_parent: "integration-guides-gij-self-managed"
    page_type: "content"
    card_icon: "plug-connected"
    card_color: "green"
    card_description: "Connect a Bonobo Git Server repository to Jira Data Center, configure Bonobo web links, and view linked commits in Jira issues"
    git_hosts: ["bonobo"]
    rank_math_description: "Connect a Bonobo Git Server repository to Jira Data Center, configure Bonobo web links, and view linked commits in Jira issues."
---
<img src=''/wp-content/uploads/gij-bonobo-banner-logo.png' width=545 height=84 />

&nbsp;

## Integrate Bonobo with Jira Data Center/Server

A Bonobo repository connects to Git Integration for Jira Data Center through the Connect Wizard, using the repository URL from its Bonobo project page.

&nbsp;

### Single repository integration

Obtain the repository URL from the Bonobo repository project page.

1.  On your Jira dashboard menu, go to Git ➜ **Manage repositories**.

2.  Click **Connect to Git Repository** to open the Connect Wizard.

3.  Paste the URL from Bonobo web portal in the provided box.

4.  Continue to the next step by following the screen instructions.

5.  Click **Finish** to complete this process.

The repository is now connected to Jira Data Center.

&nbsp;

### Setting up weblinks

Setting up Bonobo web links is optional.

Configure web links from either of the following locations:

*   **Advanced setup** in Connect Wizard

*   Git ➜ Manage repositories ➜ **Edit repository/integration** settings.

Select the Bonobo git host from the **Web Link** dropdown list.

Set the variables to the actual URL settings of the git host. In this case, replace **\<host\>** and **\<project\>** with actual path names.

Save the changes.

&nbsp;

### Viewing Git Commits in Jira Data Center

1.  Perform a git commit by adding the Jira issue key in the commit message. This will associate the commit to the mentioned Jira issue.

2.  Open the Jira issue.

3.  Scroll down to the **_Activity_** panel then click the **Git Commits** tab.

4.  Click **View Full Commit** to view the code diff.

&nbsp;

### More Integration Guides

[GitHub.com](/git-integration-for-jira-data-center/gitHub-gij-self-managed) (Git Integration for Jira Data Center/Server)

[GitHub Enterprise Server](/git-integration-for-jira-data-center/gitHub-Enterprise-Server-gij-self-managed) (Git Integration for Jira Data Center/Server)

[GitHub App integration](/git-integration-for-jira-data-center/github-app-integration-gij-self-managed) (Git Integration for Jira Data Center/Server)

[GitLab.com](/git-integration-for-jira-data-center/gitLab-gij-self-managed) (Git Integration for Jira Data Center/Server)

[GitLab CE/EE](/git-integration-for-jira-data-center/gitLab-com-CE-EE-gijsm-gij-self-managed) (Git Integration for Jira Data Center/Server)

[Azure DevOps \| Visual Studio Team Services (VSTS)](/git-integration-for-jira-data-center/azure-DevOps-Visual-Studio-Team-Services-(VSTS)-gij-self-managed) (Git Integration for Data Center/Jira Server)

[Azure DevOps Server \| Team Foundation Services (TFS)](/git-integration-for-jira-data-center/azure-DevOps-Server-Team-Foundation-Services-(TFS)-gij-self-managed) (Git Integration for Jira Data Center/Server)

[AWS CodeCommit](/git-integration-for-jira-data-center/aws-codecommit-gij-self-managed) (Git Integration for Jira Data Center/Server)

[Gerrit](/git-integration-for-jira-data-center/gerrit-gij-self-managed) (Git Integration for Jira Data Center/Server)

[Bitbucket Server](/git-integration-for-jira-data-center/Bitbucket-Server-gij-self-managed) (Git Integration for Jira Data Center/Server)

**Bonobo integration** (this page)

[Windows Network \| Server Share](/git-integration-for-jira-data-center/Windows-Network-Server-Share-gij-self-managed)

[Tracked Folders](/git-integration-for-jira-data-center/tracked-Folders-gij-self-managed) (Git Integration for Jira Data Center/Server)

[**Back to:** Integration basics](/git-integration-for-jira-data-center/Integration-Basics-gij-self-managed) (Git Integration for Jira Data Center/Server)


