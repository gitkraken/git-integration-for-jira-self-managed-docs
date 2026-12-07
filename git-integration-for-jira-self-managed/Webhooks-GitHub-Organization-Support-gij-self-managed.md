---

title: Using GitHub Organization Webhooks with Jira Data Center
description: "Set up one GitHub organization webhook with the Pushes and Pull requests events instead of a webhook per repository for Git Integration for Jira Data Center."
post_date: "2022-05-06 15:53:52"
post_excerpt: "Set up one GitHub organization webhook with the Pushes and Pull requests events instead of a webhook per repository for Git Integration for Jira Data Center."
product: Git Integration for Jira Data Center
feature: Webhooks
content_type: how-to
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [github]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2024-07
llms_include: true
tags: [github organization webhooks, payload url, secret, pull requests, pushes]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "hooks-and-webhooks-gij-self-managed"
    nav_label: "Webhooks GitHub Organization Support"
    nav_order: 30
    nav_parent: "webhooks-gij-self-managed"
    page_type: "content"
    card_icon: "brand-github"
    card_color: "green"
    card_description: "Configure one webhook at the GitHub organization level so push and pull request events from every repository trigger reindexing"
    git_hosts: ["github"]
    rank_math_description: "Set up one GitHub organization webhook with the Pushes and Pull requests events instead of a webhook per repository for Git Integration for Jira Data Center."
---
Instead of creating a webhook for each repository manually, configure a single webhook for Git Integration for Jira Data Center at the GitHub organization level. The organization webhook automatically registers a webhook for each repository.

![](/wp-content/uploads/gij-gitserver-github-org-webhooks-cfg.png)

To configure GitHub organization webhook:

1.  Login to your GitHub account and go to your GitHub Organization.

2.  Go to **Settings**.

3.  On the sidebar under _Code, planning, and automation_, go to **Webhooks**.

    *   On the Webhooks page, click **Add webhook**.

4.  Paste the webhook URL into the _**Payload URL**_ field. (The webhook URL is acquired from the Git Integration for Jira app [webhook configuration page](/git-integrationn-for-jira-data-center/webhooks-gij-self-managed).)

5.  <b style='background-color:#FFF1B6; padding:1px 5px; color:#172A4C; border-radius:3px; margin: 0 5px; font-size: small;'>IMPORTANT!</b>  For the <b>Content type</b>, choose `applications/json`.

6.  Enter the **Secret key** on the _**Secret**_ field.

7.  Set the webhook trigger to **Let me select individual events (**`Pushes`/`Pull requests`).
   ![](/wp-content/uploads/gij-github-pull-request-event-trigger-webhook.png)

8.  Click **Add webhook** to complete this setup.

&nbsp;

### More related articles about webhooks setup

[Creating reindex triggers for a single repository](/git-integration-for-jira-data-center/Creating-reindex-triggers-for-a-single-repository-gij-self-managed)

[Adding webhooks for GitHub](/git-integration-for-jira-data-center/Adding-Webhooks-for-GitHub-gij-self-managed)

[Adding webhooks for GitLab](/git-integration-for-jira-data-center/Adding-Webhooks-for-GitLab-gij-self-managed)

**Webhooks GitHub Organization support** (this page)

[Adding webhooks for Azure DevOps Repos \| VSTS](/git-integration-for-jira-data-center/Adding-Webhooks-for-Azure-DevOps-Repos-VSTS-gij-self-managed)

[Adding webhooks for Azure DevOps Server \| TFS](/git-integration-for-jira-data-center/Adding-Webhooks-for-Azure-DevOps-Server-TFS-gij-self-managed)

[Adding webhooks for Bitbucket](/git-integration-for-jira-data-center/Adding-Webhooks-for-Bitbucket-gij-self-managed)

[Adding webhooks for Gerrit](/git-integration-for-jira-data-center/adding-webhooks-for-gerrit-gij-self-managed)

