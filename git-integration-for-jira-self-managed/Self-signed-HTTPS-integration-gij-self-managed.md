---

title: Self-signed HTTPS integration for Jira Data Center
description: "If a private HTTPS git server uses a self-signed certificate, disable SSL verification for that repository in Git Integration for Jira Data Center."
post_date: "2022-05-06 19:14:23"
post_excerpt: "If a private HTTPS git server uses a self-signed certificate, disable SSL verification for that repository in Git Integration for Jira Data Center."
product: Git Integration for Jira Data Center
feature: Proxy and SSL
content_type: overview
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic, github, gitlab]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [self-signed certificate, https, ssl verify, connect wizard, add new integration]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Self-signed HTTPS integration"
    nav_order: 90
    nav_parent: "setting-up-repositories-gij-self-managed"
    page_type: "index"
    card_icon: "shield-lock"
    card_color: "blue"
    card_description: "Connect to privately hosted HTTPS git repositories that use self-signed certificates by disabling SSL verification per repository"
    git_hosts: ["generic", "github", "gitlab"]
    rank_math_description: "If a private HTTPS git server uses a self-signed certificate, disable SSL verification for that repository in Git Integration for Jira Data Center."
---

Jira administrators can disable `sslVerify` for specific repositories inside Git Integration for Jira Data Center. Self-signed certificates are common in privately hosted HTTPS Git repositories, and setting the HTTP `sslVerify` for them is not easy, even for an administrator.

This feature is available in [Connect to Git Repository](/git-integration-for-jira-data-center/using-the-connect-repository-wizard-gij-self-managed) wizard and [Add new integration wizard](/git-integration-for-jira-data-center/using-the-add-new-integration-wizard-gij-self-managed) for GitHub and GitLab.

The self-signed HTTPS integration can be configured automatically or manually.

&nbsp;
* * *

[**Prev:** Tracked folders overview](/git-integration-for-jira-data-center/tracked-folders-overview-gij-self-managed)

[**Next:** Automatically connect to HTTPS git repositories with self-signed SSL certificates or other SSL issues](/git-integration-for-jira-data-center/automatically-connect-to-HTTPS-git-repositories-with-self-signed-SSL-certificates-or-other-SSL-issues-gij-self-managed)

&nbsp;

### More related topics on setting up repositories

[Git integration configuration page](/git-integration-for-jira-data-center/git-integration-configuration-page-gij-self-managed)

[Using the Add new integration wizard](/git-integration-for-jira-data-center/using-the-add-new-integration-wizard-gij-self-managed)

[Using the Connect Repository wizard](/git-integration-for-jira-data-center/using-the-connect-repository-wizard-gij-self-managed)

[Connecting a repository via Advanced setup](/git-integration-for-jira-data-center/connecting-a-repository-via-advanced-setup-gij-self-managed)

[Adding a repository hosted on Windows Server or Windows Network Share](/git-integration-for-jira-data-center/adding-a-repository-hosted-on-windows-server-or-windows-network-share-gij-self-managed)

[Setup repository root not located in Jira HOME directory](/git-integration-for-jira-data-center/setup-repository-root-not-located-in-jira-home-directory-gij-self-managed)

[Tracked folders overview](/git-integration-for-jira-data-center/tracked-folders-overview-gij-self-managed)

**Self-signed HTTPS integration** (this page)

[Managing repository or integration configuration](/git-integration-for-jira-data-center/managing-repository-or-integration-configuration-gij-self-managed)

[Associating project permissions](/git-integration-for-jira-data-center/associating-project-permissions-gij-self-managed)


