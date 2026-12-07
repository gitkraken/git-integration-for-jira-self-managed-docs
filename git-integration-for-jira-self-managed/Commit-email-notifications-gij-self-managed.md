---

title: Git commit email notifications in Jira Data Center
description: "Turn commit email notifications in Git Integration for Jira Data Center on or off in General settings, repository settings, or a user's profile."
post_date: "2022-05-06 17:57:56"
post_excerpt: "Turn commit email notifications in Git Integration for Jira Data Center on or off in General settings, repository settings, or a user's profile."
product: Git Integration for Jira Data Center
feature: Commit Email Notifications
content_type: overview
audience: all
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [commit email notifications, permissions, general settings, user profile, repository settings]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Commit email notifications"
    nav_order: 80
    nav_parent: "documentation-gij-self-managed"
    page_type: "index"
    card_icon: "mail"
    card_color: "blue"
    card_description: "See the permissions needed to receive commit email notifications and where to configure them in General settings, repository settings and your user profile"
    rank_math_description: "Turn commit email notifications in Git Integration for Jira Data Center on or off in General settings, repository settings, or a user's profile."
---

The commit email notifications setting in Git Integration for Jira Data Center lets an individual user receive or stop receiving any of the notification emails.

&nbsp;

---

## Permissions

The user must have the following permissions to get notifications:

*   developer access to the project

*   developer access to at least one project which is mapped to the repository

*   developer access to at least one project and the repository is mapped to all projects.

&nbsp;

### Settings

Access the settings for this feature via:

1. Git for Jira app **General Settings.**

    ![](/wp-content/uploads/gij-general-cfg-commit-notification.png)

2. Connect to Git Repository ➜ **Advanced Setup** and Git Repositories (sidebar) ➜ **Edit Repository** screens.

    ![](/wp-content/uploads/gij-commit-email-notification-cfg.png)

3. Jira User Profile ➜ Git Integration for Jira preferences ➜ **Git Commit Emails**.

    ![](/wp-content/uploads/gij-user-profile-git-commit-emails.png)

&nbsp;
* * *

[**Prev:** Bulk change](/git-integration-for-jira-data-center/bulk-change-gij-self-managed)

[**Next:** Watching email notifications](/git-integration-for-jira-data-center/watching-email-notifications-gij-self-managed)

