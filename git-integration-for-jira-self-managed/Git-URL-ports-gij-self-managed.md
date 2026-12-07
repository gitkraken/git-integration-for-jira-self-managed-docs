---

title: Git URL ports and firewall access for Jira Data Center
description: "Check the default ports for ssh, git, http, and https Git URLs, then test the connection so Jira Data Center can reach your repositories through a firewall."
post_date: "2022-05-06 17:57:56"
post_excerpt: "Check the default ports for ssh, git, http, and https Git URLs, then test the connection so Jira Data Center can reach your repositories through a firewall."
product: Git Integration for Jira Data Center
feature: Repository Setup
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [git url ports, firewall, ssh, https, connection test]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Git URL ports"
    nav_order: 50
    nav_parent: "documentation-gij-self-managed"
    page_type: "content"
    card_icon: "database"
    card_color: "blue"
    card_description: "Check the default ports for ssh, git, http and https Git URLs and test the connection so Jira can reach your repositories through a firewall"
    rank_math_description: "Check the default ports for ssh, git, http, and https Git URLs, then test the connection so Jira Data Center can reach your repositories through a firewall."
---
If your Jira and Git servers are running through a firewall, configure the firewall to allow access using the URL schemes for git repositories so Git Integration for Jira Data Center can reach your repositories. For authentication issues, make sure to check first the correct port for its connection.

Below are the default ports for common git URL protocols:

| Protocol | Default Port |
| :--- | :--- |
| ssh:\/\/ | port 22 |
| git:\/\/ | port 9418 |
| http:\/\/ | port 80 |
| https:\/\/ | port 443 |

<br>

Test git connection and repository URL by doing the following:

1.  Install git client (_or run_ `sudo apt-get install git`)

2.  Place your ssh key into `~/.ssh`

3.  Clone the repository (or run `git clone <your_repository_url>`)

> **Tip:** The Git Integration for Jira app will run successfully if the connection test ran without errors.

&nbsp;
* * *

[**Prev:** Working with SSH keys](/git-integration-for-jira-data-center/working-with-ssh-keys-gij-self-managed)

[**Next:** Setting up repositories](/git-integration-for-jira-data-center/setting-up-repositories-gij-self-managed)


