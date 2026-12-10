---

title: Increasing the timeout for large repositories in Jira Data Center
description: "When large repositories time out in Git Integration for Jira Data Center, clone them on the Jira server and raise the Git operations timeout."
post_date: "2022-05-06 18:45:27"
post_excerpt: "When large repositories time out in Git Integration for Jira Data Center, clone them on the Jira server and raise the Git operations timeout."
product: Git Integration for Jira Data Center
feature: Performance and Memory
content_type: how-to
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-09
llms_include: true
tags: [timeout, large repositories, git clone, local path, git operations timeout]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Increasing timeout threshold for large repositories while doing a Git pull"
    nav_order: 100
    nav_parent: "getting-started-for-git-administrators-gij-self-managed"
    page_type: "content"
    card_icon: "gauge"
    card_color: "blue"
    card_description: "Avoid timeouts on large repositories by cloning them manually on the Jira server, connecting by local path and raising the Git operations timeout"
    rank_math_description: "When large repositories time out in Git Integration for Jira Data Center, clone them on the Jira server and raise the Git operations timeout."
---

When Git Integration for Jira Data Center times out while cloning a large repository, clone it manually on the Jira server and connect it by its local path. For this workaround to work, the user must have access to the Jira hosting instance:

1.  Login to the hosting server.

2.  Create a new directory in the path different from the `JIRA HOME` directory. For example, `~/Image-repo/`

3.  Go to a directory and perform a clone of a repository:

    ```powershell
    git clone --mirror git@gitserver.com:repo/url.git  \*\*1
    ```

    Or use the generic clone:

    ```powershell
    git clone git@gitserver.com:repo/url.git  \*\*2
    ```

    <sup><b>1</b></sup> Modify the git repository URL to the correct one.<br>
    <sup><b>2</b></sup> Using the generic clone may take a bit longer and requires more disk space to store.

4.  For `~/Image-repo/` directory, give read and write permissions to the same user running Jira.
    For example, to make the user named _user_ be an owner of a folder, perform the following command:

    ```powershell
    sudo chown user ~/Image-repo
    ```

5.  Using the local path, connect the repository via the [Git Integration for Jira app Advanced setup wizard](/git-integration-for-jira-data-center/connecting-a-repository-via-advanced-setup-gij-self-managed). Use the correct local path for the Git for Jira app to successfully detect the repository.

    ![](/wp-content/uploads/gij-connect-git-repo-advanced-local-path-c.png)

6.  Click **Detect** to specify the origin value.

7.  Configure other settings if required. Click **Add** to proceed.


The repository is added and indexing should work.

&nbsp;

### Git operations timeout

<img src='/wp-content/uploads/gij-git-serverdc-repo-cfg-git-operations-timeout.png' style='display:block;margin:25px auto;max-width:100%' />

The Git operations timeout setting affects how long the Git Integration for Jira app waits for connections performed during git clone and git fetch. We recommend to increase the time value if you have large repositories, and in some cases, when connecting to them mostly results in timeout.

> **Tip:** If you have several large repositories and have a problem with exceeded timeout, we recommend that you use our <a href='/git-integration-for-jira-data-center/working-with-tracked-folders'>Tracked folders</a> feature to scan local folders at once and import repositories automatically.

&nbsp;
* * *

[**Prev:** Setting up webhooks](/git-integration-for-jira-data-center/setting-up-webhooks-gij-self-managed)

[**Next:** Working with Tracked folders](/git-integration-for-jira-data-center/working-with-tracked-folders-gij-self-managed)

&nbsp;

### More related articles on Git for Jira administrators

[Setup GitLab Server to respond to incoming network API calls](/git-integration-for-jira-data-center/setup-gitLab-server-to-respond-to-incoming-network-API-calls-gij-self-managed)

[New GitLab v10+ authentication](/git-integration-for-jira-data-center/New-GitLab-v10-authentication-gij-self-managed)

[General settings: Improving Jira performance](/git-integration-for-jira-data-center/general-settings-Improving-Jira-performance-gij-self-managed)

[Adding a repository hosted on Windows Servers or Windows Network Share (Admins)](/git-integration-for-jira-data-center/adding-a-repository-hosted-on-windows-servers-or-windows-network-share-(admins)-gij-self-managed)

[Setting up repository root not located in Jira Home directory (Admins)](/git-integration-for-jira-data-center/setting-up-repository-root-not-located-in-Jira-Home-directory-(admins)-gij-self-managed)

[Reindex API to trigger indexing](/git-integration-for-jira-data-center/reindex-API-to-trigger-indexing-gij-self-managed)

[Recommended reindex interval setting](/git-integration-for-jira-data-center/recommended-reindex-interval-setting-gij-self-managed)

[Setting up web linking](/git-integration-for-jira-data-center/setting-up-web-linking-gij-self-managed)

[Setting up webhooks](/git-integration-for-jira-data-center/setting-up-webhooks-gij-self-managed)

**Increasing timeout threshold for large repositories while doing a Git pull** (this page)

[Working with Tracked folders](/git-integration-for-jira-data-center/working-with-Tracked-folders-gij-self-managed)

[Recommended upgrade method for Git Integration for Jira](/git-integration-for-jira-data-center/recommended-upgrade-method-for-git-integration-for-jira-gij-self-managed)

[Discard cloned files in Jira Home directory (General setting)](/git-integration-for-jira-data-center/discard-cloned-files-in-Jira-Home-directory-(general-setting)-gij-self-managed)

