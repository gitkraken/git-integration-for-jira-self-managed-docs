---

title: Getting started for Git administrators with Jira Data Center
description: "Give Git Integration for Jira Data Center access to your Git server over HTTP(S), SSH, Git protocol, a local path, or a network share."
post_date: "2022-05-06 17:57:56"
post_excerpt: "Give Git Integration for Jira Data Center access to your Git server over HTTP(S), SSH, Git protocol, a local path, or a network share."
product: Git Integration for Jira Data Center
feature: Getting Started
content_type: overview
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [git administrators, repository access, ssh, https, network share, rest api]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Getting started for Git administrators"
    nav_order: 30
    nav_parent: "documentation-gij-self-managed"
    page_type: "index"
    card_icon: "rocket"
    card_color: "blue"
    card_description: "Learn what a Git administrator must provide so Jira can clone and pull repositories over HTTP(S), SSH, Git protocol, local paths or network shares"
    rank_math_description: "Give Git Integration for Jira Data Center access to your Git server over HTTP(S), SSH, Git protocol, a local path, or a network share."
---

Git Integration for Jira Data Center clones and pulls from your Git repositories like a regular Git client, so the Jira administrator needs access to your Git server. What you send the Jira administrator depends on how the repositories are reached: HTTP/HTTPS, SSH, Git protocol, a local path, or a network share.

<img src='/wp-content/uploads/gij-docs-introduction-bbb-overview_708.png' style='margin:25px auto;max-width:100%;display:block;' />

&nbsp;

---

### Welcome Git Admin!

A Jira administrator has installed the Git Integration for Jira app and has requested access to the Git server.

### What is the Git Integration for Jira app?

The Git Integration for Jira app pulls data from a Git source code control repository. Jira users will be able to see code in Git in context with Jira projects and issues. Even non-technical users will be able to see Git in the familiar Jira interface.

Jira users will be able to securely browse content in Git without requiring you to create IDs for every user.

### How does Jira interact with the Git server?

The Git Integration for Jira app acts as a regular Git client. It performs a scheduled pull from the repository.

### What does the Jira administrator need?

The Jira administrator needs the ability to clone the repository and pull from it just like a regular developer workstation would do.

We recommend that you create a new user identity specifically for this Jira server.

#### For Git repositories with HTTP\/HTTPS access

Please do the following:

1.  Create a new user for the Jira server.
2.  Send the Jira administrator:
    *   The URL to the Git server
    *   _For example:_  `https://gitserver/repo/timetrackingproject.git`
    *   The username and password for the user you created

#### For Git repositories with SSH access

Please do the following:
1.  Define a new SSH public/private key pair for the Jira server
2.  Install the public key on the Git server
3.  Send the Jira administrator:
    *   The URL to the Git server
    *   _For example:_  `git@gitserver:repo/timetrackingproject.git`
    *   The private key you created

#### For Git repositories with Git protocol access

Send the Jira administrator the URL to the Git server.<br>
For example: `git://gitserver/repo/timetrackingproject.git`

#### For Git repositories on the same host as Jira

Send the Jira administrator the full path to the Git repository.<br>
For example: `/home/git/repo/timetrackingproject.git`

#### For Git repositories across network file shares

If you have users access the Git repository over a network file share using Windows file sharing or NFS, the network share will need to be mounted on the Jira server. Assist the Jira administrator in mounting the network share. Then, provide the Jira administrator with the path to the Git repository over the network share.

Linux example: `/mnt/gitserver/home/git/repo/timetracking.git`<br>
Windows example: `\\gitserver\git\repo\timetracking.git`

#### For Git repositories hosted on Windows servers

For cases when git repositories are hosted at Windows servers (Windows Server network drive) – while it is using the Windows server networking, the network credentials accessing the git repository must be the same as the user running Jira.

The repository setting for _**Enable Fetches**_ of the configured network path must be `Git Repository hosted on same server as Jira`.

#### For Jira hosted on Windows

When using Active Directory accounts for repository access, changing the password of the AD account running Jira can cause repository authentication issues.

Restart Jira to regain access to repositories.

### Does the Git Integration for Jira app have API commands that allow addition/removal of a Git project?

Yes, the **REST API** for add, update, and delete repository is available. The documentation for this feature is available at [Git Integration for Jira: Hook and API Reference - Repository REST API](/git-integration-for-jira-data-center/repository-api-gij-self-managed).

### Troubleshooting issues

For information on troubleshooting known errors and issues, see [Git Integration for Jira - Knowledge Base/FAQ](/git-integration-for-jira-data-center/frequently-asked-questions-gij-self-managed) and [Troubleshooting guides](/git-integration-for-jira-data-center/troubleshooting-articles-gij-self-managed).

&nbsp;
* * *
&nbsp;

| Get new product notifications and feature updates from GitKraken. |
| :---: |
| [Click here to subscribe to our mailing list](http://eepurl.com/hhfbwz) |

&nbsp;

> **Tip:** Need to know more features? Read next: <a href='/git-integration-for-jira-data-center/tips-for-jira-admins-gij-self-managed'>Helpful Tips for Jira Administrators</a>.

&nbsp;
<hr>
&nbsp;

[**Prev:** Managing license key](/git-integration-for-jira-data-center/managing-license-key-gij-self-managed)

[**Next:** Setup GitLab Server to respond to incoming network API calls](/git-integration-for-jira-data-center/setup-gitLab-server-to-respond-to-incoming-network-API-calls-gij-self-managed)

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

[Increasing timeout threshold for large repositories while doing a Git pull](/git-integration-for-jira-data-center/increasing-timeout-threshold-for-large-repositories-while-doing-a-git-pull-gij-self-managed)

[Working with Tracked folders](/git-integration-for-jira-data-center/working-with-Tracked-folders-gij-self-managed)

[Recommended upgrade method for Git Integration for Jira](/git-integration-for-jira-data-center/recommended-upgrade-method-for-git-integration-for-jira-gij-self-managed)

[Discard cloned files in Jira Home directory (General setting)](/git-integration-for-jira-data-center/discard-cloned-files-in-Jira-Home-directory-(general-setting)-gij-self-managed)

