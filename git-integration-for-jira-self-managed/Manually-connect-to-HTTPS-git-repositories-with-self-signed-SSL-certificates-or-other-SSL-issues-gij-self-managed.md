---

title: Manually connect self-signed HTTPS repositories to Jira Data Center
description: "Clone a repository that has a self-signed certificate, turn off http.sslVerify, and connect it to Git Integration for Jira Data Center via Advanced setup."
post_date: "2022-05-06 19:14:23"
post_excerpt: "Clone a repository that has a self-signed certificate, turn off http.sslVerify, and connect it to Git Integration for Jira Data Center via Advanced setup."
product: Git Integration for Jira Data Center
feature: Proxy and SSL
content_type: how-to
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [self-signed certificate, sslverify, manual clone, advanced setup, java]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Manually connect to HTTPS git repositories with self-signed SSL certificates or other SSL issues"
    nav_order: 20
    nav_parent: "self-signed-https-integration-gij-self-managed"
    page_type: "content"
    card_icon: "shield-lock"
    card_color: "blue"
    card_description: "Work around self-signed SSL certificate errors by cloning the repository manually, disabling http.sslVerify and connecting it via Advanced setup"
    rank_math_description: "Clone a repository that has a self-signed certificate, turn off http.sslVerify, and connect it to Git Integration for Jira Data Center via Advanced setup."
---

A custom (self-signed) certificate may cause a problem when Git Integration for Jira Data Center connects to a private HTTPS git repository. Make sure to install the latest JRE and then change the `JAVA_HOME` of Jira server.

If the solution does not work, see below for the steps to workaround this issue:

1.  From your Jira Server, clone the repository manually using the git client.

    **Example:**

    ```powershell
    cd /jira/home
    cd data/git-plugin
    git clone --mirror https://my-self-signed-repo/project.git
    ```

2.  Make sure the Jira user has access to the folder above.

3.  Configure the repository to disable verification of the SSL certificate:

    Run `git config http.sslVerify false` in the repository folder.

    **Example:**

    ```powershell
    cd project.git
    git config http.sslVerify false
    ```

4.  Add repository via Connect wizard ➜ **Advanced Setup**.

5.  Set **Repository root** to the folder that was used in **step 1**.

6.  The clone will be kept up-to-date and the SSL verification issues will be ignored.

<br>
There are alternative solutions to make Java trust this certificate. Refer to the good articles from Atlassian which focuses on helping to resolve SSL Verification Issues:

<ol>
    <li>
        <a href='https://confluence.atlassian.com/kb/unable-to-connect-to-ssl-services-due-to-pkix-path-building-failed-779355358.html' target='_blank'><b>Unable to Connect to SSL Services due to PKIX Path Building Failed</b></a>
    </li>
    <li>
        <a href='https://confluence.atlassian.com/jira/connecting-to-ssl-services-117455.html' target='_blank'><b>Connecting to SSL services</b></a>
    </li>
</ol>

&nbsp;

> **Info:** For related topics on connecting repositories from other git hosts, see <a href='/git-integration-for-jira-data-center/integration-guides-gij-self-managed'>Integration Guides</a>.

&nbsp;
* * *

[**Prev:** Automatically connect to HTTPS git repositories with self-signed SSL certificates or other SSL issues](/git-integration-for-jira-data-center/automatically-connect-to-HTTPS-git-repositories-with-self-signed-SSL-certificates-or-other-SSL-issues-gij-self-managed)

[**Next:** Managing repository or integration configuration](/git-integration-for-jira-data-center/managing-repository-or-integration-configuration-gij-self-managed)

