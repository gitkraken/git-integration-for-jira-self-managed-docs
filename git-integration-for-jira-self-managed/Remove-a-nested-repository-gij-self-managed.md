---

title: Removing a nested repository in Jira Data Center
description: "If a nested repository is a standalone integration, you can remove it from Git Integration for Jira Data Center and choose whether to keep its cloned files."
post_date: "2025-04-09 11:24:22"
post_excerpt: "If a nested repository is a standalone integration, you can remove it from Git Integration for Jira Data Center and choose whether to keep its cloned files."
product: Git Integration for Jira Data Center
feature: Nested Repositories
content_type: how-to
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2025-04
llms_include: true
tags: [nested repositories, remove repository, disconnect integration, cloned files, version 5]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Removing a nested repository"
    nav_order: 110
    nav_parent: "managing-repository-or-integration-configuration-gij-self-managed"
    page_type: "content"
    card_icon: "folders"
    card_color: "blue"
    card_description: "Remove a standalone nested repository integration in GIJ 5.x and earlier, and choose whether to keep its cloned files on the Jira server"
    rank_math_description: "If a nested repository is a standalone integration, you can remove it from Git Integration for Jira Data Center and choose whether to keep its cloned files."
---

Removing a standalone nested repository integration deletes its settings from the Git Integration for Jira Data Center integration list, and optionally its cloned files on the Jira server.

> **Note:** You can only remove a nested git repository settings if it’s a standalone integration.

## Pre-GIJ version 5.x.x

Go to the Manage integrations configuration page and choose an integration with the nested repository to remove.

1.  Click &nbsp;<img src='/wp-content/uploads/actions-icon.png' /> Actions ➜ **Remove repository**.

    ![](/wp-content/uploads/gij-datacenter-pre-5x-actions-remove-nested-repo.png)

2.  The following screen is displayed.

    ![](/wp-content/uploads/gij-datacenter-pre-5x-remove-nested-repo-prompt.png)

    Leave the option as is to also remove cloned repository files from the Jira server.

    Uncheck this option if you want to keep the cloned git repository files in the Jira server.

3.  To finish this process, click **Remove** to delete the git repository settings from the Manage integration list.

&nbsp;

## GIJ version 5.x

Go to the Manage repositories configuration page and navigate to the nested repository you want to manage.

1.  For that nested repository, Click &nbsp;<img src='/wp-content/uploads/actions-icon.png' /> Actions ➜ **Disconnect integration**.

    ![](/wp-conent/uploads/gij-datacenter-5x-disconnect-nested-repo.png)

2.  The following screen is displayed.

    ![](/wp-contgent/uploads/gij-datacenter-5x-disconnect-nested-repo-prompt.png)

    Leave the option as is to also remove cloned repository files from the Jira server.

    Uncheck this option if you want to keep the cloned git repository files in the Jira server.

3.  To complete this process, click **Disconnect integration** to remove the git repository settings from the Manage integration list.


&nbsp;
* * *

[**Prev:** Edit nested repository settings](/git-integration-for-jira-data-center/edit-nested-repository-settings-gij-self-managed)

[**Next:** SSL verify](/git-integration-for-jira-data-center/ssl-verify-gij-self-managed)


