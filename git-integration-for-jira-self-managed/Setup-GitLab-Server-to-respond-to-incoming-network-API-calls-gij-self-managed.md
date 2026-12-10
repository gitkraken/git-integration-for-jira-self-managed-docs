---

title: Set up GitLab Server to respond to API calls from Jira Data Center
description: "Set external_url in gitlab.rb and reconfigure GitLab Server so it shows correct clone links before you connect it to Git Integration for Jira Data Center."
post_date: "2022-05-06 18:45:27"
post_excerpt: "Set external_url in gitlab.rb and reconfigure GitLab Server so it shows correct clone links before you connect it to Git Integration for Jira Data Center."
product: Git Integration for Jira Data Center
feature: Integrations
content_type: integration
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [gitlab-self-managed]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [gitlab server, external url, gitlab.rb, reconfigure, clone links]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Setup GitLab Server to respond to incoming network API calls"
    nav_order: 10
    nav_parent: "getting-started-for-git-administrators-gij-self-managed"
    page_type: "content"
    card_icon: "brand-gitlab"
    card_color: "blue"
    card_description: "Set the external_url in GitLab Server so it returns correct clone links, then connect GitLab repositories to Git Integration for Jira"
    git_hosts: ["gitlab-self-managed"]
    rank_math_description: "Set external_url in gitlab.rb and reconfigure GitLab Server so it shows correct clone links before you connect it to Git Integration for Jira Data Center."
---

Before you add GitLab Server repositories to Git Integration for Jira Data Center, set `external_url` in the GitLab configuration file to the URL your users reach GitLab at (for example, `http://gitlab.example.com`). GitLab needs this URL to display correct repository clone links.

To reconfigure:

1. Access the GitLab configuration file in `/etc/gitlab/gitlab.rb`.

    ```shell
    sudo vi /etc/gitlab/gitlab.rb
    ```

2. Change the `external_url` value to your GitLab server URL.

    ```shell
    external_url "http://gitlab.example.com" #this is the default URL
    external_url "http://X.X.X.X.local/" #change it to your GitLab Server URL
    ```

3. Run the reconfigure command to make the change take effect.

    ```shell
    sudo gitlab-ctl reconfigure
    ```

&nbsp;

Read this [**GitLab documentation**](https://docs.gitlab.com/omnibus/settings/configuration.html#configuring-the-external-url-for-gitlab) to know more about configuring the external URL for GitLab.

You should be able to add the GitLab repositories via Git Integration for Jira app ➜ Manage git repositories:

*   [**Add new integration panel**](/git-integration-for-jira-data-center/using-the-add-new-integration-wizard-gij-self-managed) (recommended for multiple repository integration)

*   [**Connect to Git Repository**](/git-integration-for-jira-data-center/using-the-connect-repository-wizard-gij-self-managed) (single repository or ssh repository integration)

&nbsp;
* * *
&nbsp;

[**Prev:** Getting started for Git administrators (index)](/git-integration-for-jira-data-center/Getting-started-for-Git-administrators-gij-self-managed)

[**Next:** New GitLab v10+ authentication](/git-integration-for-jira-data-center/New-GitLab-v10-authentication-gij-self-managed)

&nbsp;

### More related articles on Git for Jira administrators

**Setup GitLab Server to respond to incoming network API calls** (this page)

[New GitLab v10+ authentication](/git-integration-for-jira-data-center/New-GitLab-v10-authentication-gij-self-managed)

[General settings: Improving Jira performance](/git-integration-for-jira-data-center/general-settings-Improving-Jira-performance-gij-self-managed)

[Adding a repository hosted on Windows Servers or Windows Network Share (Admins)](/git-integration-for-jira-data-center/adding-a-repository-hosted-on-windows-servers-or-windows-network-share-(admins)-gij-self-managed)

[Setting up repository root not located in Jira Home directory (Admins)](/git-integration-for-jira-data-center/setting-up-repository-root-not-located-in-Jira-Home-directory-(admins)-gij-self-managed)

[Reindex API to trigger indexing](/git-integration-for-jira-data-center/reindex-API-to-trigger-indexing-gij-self-managed)

[Recommended reindex interval setting](/git-integration-for-jira-data-center/recommended-reindex-interval-setting-gij-self-managed)

[Setting up web linking](/git-integration-for-jira-data-center/setting-up-web-linking-gij-self-managed)

[Setting up webhooks](/git-integration-for-jira-data-center/setting-up-webhooks-gij-self-managed)

[Increasing timeout threshold for large repositories while doing a Git pull](/git-integration-for-jira-data-center/increasing-timeout-threshold-for-large-repositories-while-doing-a-git-pull-gij-self-managed)

[Working with Tracked folders](/git-integration-for-jira-data-center/working-with-Tracked-folders-gij-self-managed)

[Recommended upgrade method for Git Integration for Jira](/git-integration-for-jira-data-center/recommended-upgrade-method-for-git-integration-for-jira-gij-self-managed)

[Discard cloned files in Jira Home directory (General setting)](/git-integration-for-jira-data-center/discard-cloned-files-in-Jira-Home-directory-(general-setting)-gij-self-managed)


