---

title: General FAQ for Git Integration for Jira Data Center
description: "Get answers about Git Integration for Jira Data Center, how Git and Jira work together, Jira version compatibility, and finding the correct Jira user name."
post_date: "2022-06-11 13:57:28"
post_excerpt: "Get answers about Git Integration for Jira Data Center, how Git and Jira work together, Jira version compatibility, and finding the correct Jira user name."
product: Git Integration for Jira Data Center
feature: FAQ
content_type: faq
audience: all
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [git basics, product features, jira compatibility, version history]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "frequently-asked-questions-gij-self-managed"
    nav_label: "FAQ – General"
    nav_order: 30
    nav_parent: "frequently-asked-questions-gij-self-managed"
    page_type: "content"
    card_icon: "help-circle"
    card_color: "purple"
    card_description: "Learn what Git and Git Integration for Jira are, how Git and Jira work together, Jira version compatibility and how to find the Jira user name"
    rank_math_description: "Get answers about Git Integration for Jira Data Center, how Git and Jira work together, Jira version compatibility, and finding the correct Jira user name."
---

Git Integration for Jira Data Center shows the commits, branches, pull/merge requests, and tags from your Git server in Jira issues.

 Feel free to contact our support team ([gijsupport@gitkraken.com](mailto:gijsupport@gitkraken.com?subject=General%20question%20-)) or visit our [support portal](https://help.gitkraken.com/git-integration-for-jira-data-center/gij-self-hosted-contact-support/) if you don't see what you're looking for.

- [What is git?](#what-is-git)
- [What is Git Integration for Jira app?](#what-is-git-integration-for-jira-app)
- [Why would I want to see Git in my Jira?](#why-would-i-want-to-see-git-in-my-jira)
- [How do Git and Jira work together?](#how-do-git-and-jira-work-together)
- [Is this safe? Will it cause trouble?](#is-this-safe-will-it-cause-trouble)
- [Which version of Jira is compatible with Git Integration for Jira app?](#which-version-of-jira-is-compatible-with-git-integration-for-jira-app)
- [How to obtain the correct Jira user name?](#how-to-obtain-the-correct-jira-user-name)

&nbsp;
* * *
&nbsp;

#### What is git?

Git is a source code repository. Developers keep track of their source code using Git.

Git relies heavily on branching and merging. Branching is making a temporary copy of source code for a single purpose like adding a particular feature or fixing a bug. Merging is safely moving the changes from one branch back to another.

#### What is Git Integration for Jira app?

Git Integration for Jira is an app for Jira that mashes together data from a Git server with your Jira instance. It let's people see code in Git in context with Jira issues.

As time goes on, a lot interesting features are added to improve your git experience:

*   instant integration
*   view commits in Jira
*   view branches in Jira
*   view pull/merge requests in Jira
*   view tags in Jira
*   create branches and pull/merge requests inside Jira
*   compare code inside Jira
*   smart commits
*   project permissions
*   webhook support
*   git roll up commit and issues summary tab
*   JQL searching
*   Repository browser
*   _and more…_


For more information on each feature, see [**Git Integration for Jira: Product Features**](https://www.gitkraken.com/git-integration-for-jira/features).

#### Why would I want to see Git in my Jira?

Git can be complicated and daunting – especially for non-developers. Jira users want this app so they can work with Git in the familiar Jira interface.

#### How do Git and Jira work together?

In organizations with Git and Jira, it is common to have a branch for each Jira issue and branches for every version.

When developers put their work in Git, they can include a Jira issue ID in the comments. With the Git Integration for Jira app installed, Jira will then show the changes in the issue.

#### Is this safe? Will it cause trouble?

It is a safe and well-tested plugin.

We test this on huge Git repositories in large Jira instances. Over 5000 organizations in 70 countries use the Git Integration for Jira app.

#### Which version of Jira is compatible with Git Integration for Jira app?

Some versions of the Git Integration for Jira app are compatible with specific versions of Jira. For example, VERSION 3.8.1 is compatible with Jira Server versions 7.13.0 to 8.19.1.

> **Info:** As of <b>v4.0+</b>, support for Jira 7+ is dropped.

For a more comprehensive view, see [**Git Integration for Jira app: Version History »**](https://marketplace.atlassian.com/apps/4984/git-integration-for-jira?hosting=datacenter&tab=versions).

In the Version History page, you can try or buy the Git Integration for Jira app or download it for use with [**manual installation**](/git-integration-for-jira-data-center/manual-installation-gij-self-managed).

#### How to obtain the correct Jira user name?

1.  From your Jira dashboard menu, go to &nbsp;![](/wp-content/uploads/actions-icon.png) JIRA Administration ➜ **System**.

2.  On the sidebar, click **System Info**.

3.  Look for the **User Name** row in the table.

![](/wp-content/uploads/gij-gitserver-jira-admin-system-username-info.png)

