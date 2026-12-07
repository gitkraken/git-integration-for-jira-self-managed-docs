---

title: Integration webhooks for reindexing in Jira Data Center
description: "When Reindex via webhooks is enabled in Git Integration for Jira Data Center, remote Git hosts can trigger an immediate reindex through a webhook URL."
post_date: "2022-05-06 17:57:56"
post_excerpt: "When Reindex via webhooks is enabled in Git Integration for Jira Data Center, remote Git hosts can trigger an immediate reindex through a webhook URL."
product: Git Integration for Jira Data Center
feature: Webhooks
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
tags: [webhooks, reindex, webhook url, secret key, ignore unmatching webhooks]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Integration webhooks"
    nav_order: 240
    nav_parent: "documentation-gij-self-managed"
    page_type: "content"
    card_icon: "webhook"
    card_color: "blue"
    card_description: "Enable webhooks and use the webhook URL and secret key so remote Git hosts can trigger an immediate reindex of your repositories in Jira"
    rank_math_description: "When Reindex via webhooks is enabled in Git Integration for Jira Data Center, remote Git hosts can trigger an immediate reindex through a webhook URL."
---

Trigger an immediate reindex of your repositories in Git Integration for Jira Data Center from remote systems via webhooks. For more information about this topic, see [About GitLab Webhooks](https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/web_hooks/web_hooks.md).

&nbsp;

### Getting started

Setup webhooks for your configured integration/repositories from remote systems by enabling the feature first.

![](/wp-content/uploads/gij-gitserver-gitmgr-manage-webhooks.png)

1.  From your Jira dashboard, go to the **Git** menu.

2.  Click **Manage repositories**.

3.  Click **Webhooks** on the sidebar to open the Webhooks configuration page.

4.  Turn on the webhook feature by setting **Reindex via webhooks** to `Enabled`.


![](/wp-content/uploads/gij-gitserver-gitmgr-webhooks-cfg-page.png)

Use the **Webhook URL** to setup webhook for your remote git host. For detailed information on webhook configuration, see [Webhooks](/git-integration-for-jira-data-center/webhooks-gij-self-managed).

The **Secret Key** is a secure random-generated alphanumeric string at the time of the Git Integration for Jira app installation. The user can change this to a different value by generating another secret token according to your Git host.

Use this key in the form of:

```powershell
<JIRA_BASE_URL>/git/webhook/reindex/<SECRET_KEY>
```

**Assign your Jira base URL and Secret Key to the sample URL structure:**

```powershell
https://your.jira.com/rest/gitplugin/webhook/1.0/reindex/sdf34tGdfgGDG345g3y0045TYG23te37
```

> **Info:** All the repositories will be reindexed if the URL specified above is activated through <code>GET</code>, <code>POST</code>, or <code>PUT</code> and the webhooks are enabled.
> <div class='nextpara' style='margin-bottom:-10px;'>
> There is no support for other HTTP methods such as <code>DELETE</code> or <code>HEAD</code>.
> </div>

For more information about triggers and event types, see [Creating reindex triggers for a single repository](/git-integration-for-jira-data-center/creating-reindex-triggers-for-a-single-repository-gij-self-managed).

&nbsp;

### Advanced settings

The advanced options provide a couple of settings for webhook indexing performance improvements.

![](/wp-content/uploads/gij-gitserver-webhooks-ignore-dups-and-min-ridx-adv.png)

**Ignore unmatching webhooks** – Continuous reindexing of all repositories may cause significant performance issues if unmatching webhooks are not ignored. When set to `Enabled` (default), this setting filters out incoming webhooks without a matching repository. This setting is `Enabled` by default for new and upgrading users.

**Min. repository reindex interval** – The frequency of reindexing is set to a maximum of this value (in minutes). Default value is 5 minutes. Set this value to 0 (zero) to disable this setting.

&nbsp;
* * *

[**Prev:** JQL searching](/git-integration-for-jira-data-center/jql-searching-gij-self-managed)

[**Next:** Jira Data Center (High availability and clustering)](/git-integration-for-jira-data-center/jira-data-center-(high-availability-and-clustering)-gij-self-managed)


