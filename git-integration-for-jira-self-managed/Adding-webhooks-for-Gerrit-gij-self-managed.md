---

title: Gerrit Webhooks Plugin and Manual Triggers for Jira Data Center
description: "Gerrit needs its webhooks plugin before it can trigger a reindex in Git Integration for Jira Data Center, and a CI service can also send a manual push webhook."
post_date: "2022-05-06 15:53:52"
post_excerpt: "Gerrit needs its webhooks plugin before it can trigger a reindex in Git Integration for Jira Data Center, and a CI service can also send a manual push webhook."
product: Git Integration for Jira Data Center
feature: Webhooks
content_type: how-to
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [gerrit]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [webhooks, gerrit webhooks plugin, manual webhook trigger, curl, reindexing]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "hooks-and-webhooks-gij-self-managed"
    nav_label: "Adding webhooks for Gerrit"
    nav_order: 80
    nav_parent: "webhooks-gij-self-managed"
    page_type: "content"
    card_icon: "webhook"
    card_color: "green"
    card_description: "Install the Gerrit webhooks plugin and add or manually trigger webhooks so Git Integration for Jira reindexes Gerrit repositories"
    git_hosts: ["gerrit"]
    rank_math_description: "Gerrit needs its webhooks plugin before it can trigger a reindex in Git Integration for Jira Data Center, and a CI service can also send a manual push webhook."
---
<img src='/wp-content/uploads/gij-gerrit-webhook-banner.png' width=510 height=117 style='display:block;margin:25px auto;max-width:!00%' />

&nbsp;

### Introduction

Webhooks are not built into Gerrit the way they are in GitHub and GitLab, so Gerrit webhooks do not trigger a reindex in Git Integration for Jira Data Center until you install and configure the Gerrit webhooks plugin. You can also trigger a webhook manually for any individual repository, for example from a continuous integration service.

&nbsp;

### Installation

To use webhooks with Gerrit, it needs to be configured.

For starters, install Gerrit with the webhook plugin by reading at [https://gerrit.googlesource.com/plugins/webhooks/](https://gerrit.googlesource.com/plugins/webhooks/) and the steps below.

**Project (repository) list:**

```powershell
curl http(s)://your.org.com:8080/projects/?d
```

**Enabled webhooks for the repository, for example, MyTestRepo:**

```powershell
curl http(s)://your.org.com:8080/config/server/webhooks~projects/MyTestRepo/remotes
```

**Add webhook for the repository:**

```powershell
curl --user username:password -H 'Content-Type: application/json' -X PUT -d @webhook.json http(s)://your.org.com:8080/a/config/server/webhooks~projects/MyTestRepo/remotes/bbb-webhook
```

Where `webhook.json`:
```json
{
   "url" : "https://example.com/webhook/url",
   "maxTries" : 3,
   "sslVerify": true
}
```

&nbsp;

### Manually Trigger Webhooks

Create a webhook that can be triggered for any **individual** repository. It can be used with continuous integration service

_**Required headers:**_

*   'x-bbb-webhook-type': `PUSH`

*   'Content-Type': `application/json`


_**Optional headers:**_

*   'x-bbb-webhook-id' -- Can be any string representing the id of the request to be used.

<br>

**Usage examples:**

```powershell
curl -H 'x-bbb-webhook-type: push' -H 'content-type: application/json' -X POST -d @payload.json https://webhook/url
```

```powershell
curl -H 'x-bbb-webhook-type: push' -H 'x-bbb-webhook-id: id-string' -H 'content-type: application/json' -X POST -d @payload.json https://webhook/url
```

<br>

**Payload.json**

```json
{  
    "origin": "repository-origin"
}
```

&nbsp;

### More related articles about webhooks setup

[Creating reindex triggers for a single repository](/git-integration-for-jira-data-center/Creating-reindex-triggers-for-a-single-repository-gij-self-managed)

[Adding webhooks for GitHub](/git-integration-for-jira-data-center/Adding-Webhooks-for-GitHub-gij-self-managed)

[Adding webhooks for GitLab](/git-integration-for-jira-data-center/Adding-Webhooks-for-GitLab-gij-self-managed)

[Webhooks GitHub Organization support](/git-integration-for-jira-data-center/Webhooks-GitHub-Organization-Support-gij-self-managed)

[Adding webhooks for Azure DevOps Repos \| VSTS](/git-integration-for-jira-data-center/Adding-Webhooks-for-Azure-DevOps-Repos-VSTS-gij-self-managed)

[Adding webhooks for Azure DevOps Server \| TFS](/git-integration-for-jira-data-center/Adding-Webhooks-for-Azure-DevOps-Server-TFS-gij-self-managed)

[Adding webhooks for Bitbucket](/git-integration-for-jira-data-center/Adding-Webhooks-for-Bitbucket-gij-self-managed)

**Adding webhooks for Gerrit** (this page)

