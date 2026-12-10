---

title: Auto-connect self-signed HTTPS repositories to Jira Data Center
description: "Connect a self-hosted git server with a self-signed or expired SSL certificate to Git Integration for Jira Data Center by ignoring certificate errors."
post_date: "2022-05-06 19:14:23"
post_excerpt: "Connect a self-hosted git server with a self-signed or expired SSL certificate to Git Integration for Jira Data Center by ignoring certificate errors."
product: Git Integration for Jira Data Center
feature: Proxy and SSL
content_type: how-to
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [gitlab-self-managed]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [self-signed certificate, ssl errors, https, add new integration, ignore certificate errors]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Automatically connect to HTTPS git repositories with self-signed SSL certificates or other SSL issues"
    nav_order: 10
    nav_parent: "self-signed-https-integration-gij-self-managed"
    page_type: "content"
    card_icon: "shield-lock"
    card_color: "blue"
    card_description: "Connect a self-hosted git server with a self-signed or expired SSL certificate through the Add new integration panel by ignoring certificate errors"
    git_hosts: ["gitlab-self-managed"]
    rank_math_description: "Connect a self-hosted git server with a self-signed or expired SSL certificate to Git Integration for Jira Data Center by ignoring certificate errors."
---

The Add new integration panel in Git Integration for Jira Data Center can connect HTTPS git repositories that have self-signed SSL certificates or other SSL issues by ignoring certificate errors. The steps use GitLab as an example:

1.  On your Jira dashboard, go to menu Git ➜ **Manage repositories**.

2.  On the Add new integration panel, click **GitLab**.

    ![](/wp-content/uploads/gij-gitserver-auto-connect-panel-gitlab-sel-c.png)

3.  For External service, select **GitLab Server (CE/EE) v4**. Support for v3 is deprecated.

4.  Enter the remote URL of the private git server.

5.  Enter Personal access token for this server.

6.  Click **Connect** to continue. If there is an indication of an SSL error, the following screen is displayed.

    ![](/wp-content/uploads/gij-gitserver-gitlab-server-bad-ssl-example-c.png)

7.  Click **Ignore certificate errors and continue connection**. This will ignore SSL verification if it's self-signed or expired.

8.  Import the detected repositories and then click **Finish** to complete the setup.

&nbsp;
* * *

[**Prev:** Self-signed HTTPS integration](/git-integration-for-jira-data-center/self-signed-https-integration-gij-self-managed)

[**Next:** Manually connect to HTTPS git repositories with self-signed SSL certificates or other SSL issues](/git-integration-for-jira-data-center/manually-connect-to-HTTPS-git-repositories-with-self-signed-SSL-certificates-or-other-SSL-issues-gij-self-managed)

