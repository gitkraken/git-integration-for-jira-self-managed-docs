---

title: Connect Bitbucket Server to Jira Data Center
description: "Connect a Bitbucket Server repository to Jira Data Center over HTTPS or SSH, set up web links, and view linked commits in Jira issues."
post_date: "2022-05-06 15:03:21"
post_excerpt: "Connect a Bitbucket Server repository to Jira Data Center over HTTPS or SSH, set up web links, and view linked commits in Jira issues."
product: Git Integration for Jira Data Center
feature: Integrations
content_type: integration
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [bitbucket-data-center]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [bitbucket server, single repository, web links, git commits tab]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "integration-guides-gij-self-managed"
    nav_label: "Bitbucket Server"
    nav_order: 100
    nav_parent: "integration-guides-gij-self-managed"
    page_type: "content"
    card_icon: "brand-bitbucket"
    card_color: "green"
    card_description: "Connect a Bitbucket Server repository to Jira Data Center over HTTPS or SSH, set up web links, and view linked commits in Jira issues"
    git_hosts: ["bitbucket-data-center"]
    rank_math_description: "Connect a Bitbucket Server repository to Jira Data Center over HTTPS or SSH, set up web links, and view linked commits in Jira issues."
---

> **Info:** Using <B>Jira Cloud</b>? <a href='/git-integration-for-jira-cloud/bitbucket-cloud-gij-cloud'>See the corresponding article</a>.

&nbsp;

![](https://bigbrassband.com/confluence/images/bitbucket-banner-logo.png)

&nbsp;

## Integrate Bitbucket with Jira Data Center/Server

To connect a Bitbucket Server repository to Jira Data Center, paste its SSH or HTTPS URL into the Connect Wizard of Git Integration for Jira.

- [Integrate Bitbucket with Jira Data Center/Server](#integrate-bitbucket-with-jira-data-centerserver)
  - [Single repository integration](#single-repository-integration)
  - [Setting up weblinks](#setting-up-weblinks)
  - [Viewing git commits in Jira Data Center/Server](#viewing-git-commits-in-jiradata-centerserver)
  - [More Integration Guides](#more-integration-guides)

&nbsp;
* * *
&nbsp;

### Single repository integration

Obtain the repository URL from the Bitbucket Server repository project page. Choose between SSH or HTTPS.

1.  On your Jira dashboard menu, go to **Git** ➜ **Manage repositories**.

2.  Click **Connect to Git Repository** to open the Connect Wizard.

3.  Paste the URL from BitBucket web portal in the provided box.

4.  Continue to the next step by following the screen instructions.

5.  Click **Finish** to complete this process. 

The repository is now connected to Jira Data Center/Server.

&nbsp;

### Setting up weblinks

Setting up web links is optional.

Configure web links from either of the following locations:

*   **Advanced setup** in Connect Wizard

*   Git ➜ Manage repositories ➜ **Edit repository/integration** settings

Set git paths and customize options for the git host.

Save the changes.

## Viewing git commits in Jira Data Center/Server

1.  Perform a git commit by adding the Jira issue key in the commit message. This will associate the commit to the mentioned Jira issue.

2.  Open the Jira issue.

3.  Scroll down to the **_Activity_** panel then click the **Git Commits** tab.

4.  Click **View Full Commit** to view the code diff.

&nbsp;
* * *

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

[Windows Network \| Server Share](/git-integration-for-jira-data-center/Windows-Network-Server-Share-gij-self-managed)

[Tracked Folders](/git-integration-for-jira-data-center/tracked-Folders-gij-self-managed) (Git Integration for Jira Data Center/Server)

**Bitbucket Server** (this page)

[Bonobo](/git-integration-for-jira-data-center/bonobo-gij-self-managed) (Git Integration for Jira Data Center/Server)

[Integration basics](/git-integration-for-jira-data-center/Integration-Basics-gij-self-managed) (Git Integration for Jira Data Center/Server)


