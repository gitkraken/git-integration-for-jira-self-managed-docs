---

title: Connect a Windows Network or Server Share to Jira Data Center
description: Connect a Git repository hosted on a Windows server or network share to Jira Data Center and set its fetch options.
post_date: "2022-05-06 15:03:21"
post_excerpt: "Connect a Git repository hosted on a Windows server or network share to Jira Data Center and set its fetch options."
product: Git Integration for Jira Data Center
feature: Integrations
content_type: integration
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [windows-network-share]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-08
llms_include: true
tags: [windows network share, network path, enable fetches, access permissions]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "integration-guides-gij-self-managed"
    nav_label: "Windows Network | Server Share"
    nav_order: 130
    nav_parent: "integration-guides-gij-self-managed"
    page_type: "content"
    card_icon: "brand-windows"
    card_color: "green"
    card_description: "Connect a Git repository hosted on a Windows server or network share to Jira Data Center and set its fetch options"
    git_hosts: ["windows-network-share"]
    rank_math_description: "Connect a Git repository hosted on a Windows server or network share to Jira Data Center and set its fetch options."
---

<!-- integration guide -->

<img src='/wp-content/uploads/win-network-server-share-banner-logo.png' width=600 height=80 />

&nbsp;

## Integrate Windows Network/Server Share with Jira Data Center

Git Integration for Jira Data Center can connect a git repository on a Windows server or network share by its network path, provided the user running Jira has at least **read** access to that path.

&nbsp;
* * *
&nbsp;

### Adding a Repository Hosted on Window Servers or Network Share

Obtain the network folder path to the project/collaboration folder.

The Connect wizard will continue without errors if the following conditions are met:

*   The network credentials accessing the git repository must be the same as the user running Jira.
*   The network path is not longer than 255 characters.
*   The user under which Jira is running should at least have **read** access to network path.

Add a new network share or Windows server hosted repository via the Connect to Git Repository wizard.

1. On your Jira dashboard menu, go to **Git** ➜ **Manage repositories**.

2. Click **Connect to Git Repository** to open the Connect Wizard.

3. Paste the network path in the **Repository Location** _field_.

4. Configure the fetches option by clicking the **Advanced setup** label:

    ![](/wp-content/uploads/gij-win-share-repo-same-server-as-jira.png)

5. Continue to the next step by following the screen instructions.

6. Click **Finish** to complete this process.

Make sure that the network folder share name are correct and that the user has at least read access permissions to the network path.

The network/server share folder should now be connected with Jira.

&nbsp;

### Editing Integration/Repository Settings

In the Git Repositories configuration page, edit the repository via **Actions** ➜ **Edit repository/integration settings**.

Under Repository Settings, set **_Enable Fetches_** option to  `Git repository hosted on the same server as Jira`.

&nbsp;

### Verifying Integration Settings

Verify network folder share name by opening the shared folder properties.

For example:

![](/wp-content/uploads/gij-win-share-folder-properties-dlg.png)

Make sure that the user has read access permissions to the network path.

For example:

![](/wp-content/uploads/gij-win-share-access-rights-check.png)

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

[Bonobo](/git-integration-for-jira-data-center/bonobo-gij-self-managed) (Git Integration for Jira Data Center/Server)

**Windows Network \| Server Share** (this page)

[Tracked Folders](/git-integration-for-jira-data-center/tracked-Folders-gij-self-managed) (Git Integration for Jira Data Center/Server)

[**Back to:** Integration basics](/git-integration-for-jira-data-center/Integration-Basics-gij-self-managed) (Git Integration for Jira Data Center/Server)


