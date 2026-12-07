---

title: Enable/Disable Existing Repository API in Jira Data Center
description: "Enable or disable a repository connected to Git Integration for Jira Data Center by its ID with a PUT call to the Repository REST API."
post_date: "2025-01-17 10:38:06"
post_excerpt: "Enable or disable a repository connected to Git Integration for Jira Data Center by its ID with a PUT call to the Repository REST API."
product: Git Integration for Jira Data Center
feature: REST API
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2025-01
llms_include: true
tags: [rest api, repository api, enable repository, disable repository, put request]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "rest-api-gij-self-managed"
    nav_label: "Enable/Disable Existing Repository API"
    nav_order: 30
    nav_parent: "repository-api-gij-self-managed"
    page_type: "content"
    card_icon: "api"
    card_color: "blue"
    card_description: "Enable or disable a connected repository by its ID with a PUT call to the Repository REST API"
    rank_math_description: "Enable or disable a repository connected to Git Integration for Jira Data Center by its ID with a PUT call to the Repository REST API."
---

With `disable=true`, the Enable/Disable Existing Repository API marks a Git Integration for Jira Data Center repository as DISABLED in the repository configuration list, and `disable=false` enables it again.

> **Warning:** Only Jira admins can perform the Enable/Disable Existing Repository API call.

### URL format
`\{JIRA\_BASE\_URL\}/rest/gitplugin/1.0/repository/\{repoId\}/disable?disable=true|false`

### method
**PUT**

Utilize the following parameters to control the field values in the URL format:

### parameters

| Field | Description |
| :---- | :---- |
| _**JIRA\_BASE\_URL**_ | _String_. Required.<br><br>This is your organization’s Jira base URL. For example, `https://acmecorp.jira.com`. |
| _**repoId**_ | _Integer_. Required.<br><br> This is the repository ID that your are targeting to enable/disable. |
| _**disable**_ | _Boolean_. Required.<br><br>When set to **disable=true**, the status of the target repository in the Manage git repository/integration configuration list becomes <b style='background-color:#6E5DC6; padding:1px 5px; color:#FFFFFF; border-radius:3px; margin: 0 5px; font-size: small;'>DISABLED</b>. Set to **disable=false**, to enable it again. |

&nbsp;

### example

`https://acmecorp.jira.com/rest/gitplugin/1.0/repository/2/disable?disable=true`

**RESULT:**
```json
{
  "success": true
}
```

![](/wp-content/uploads/gij-datacenter-repo-api-disable-true.png)

&nbsp;

### Repository REST APIs

[Retrieve Repository List](/git-integration-for-jira-data-center/retrieve-repository-list-gij-self-managed)

[Add New Repository](/git-integration-for-jira-data-center/add-new-repository-gij-self-managed)

**Enable/disable Existing Repository** (this page)

[Update Existing Repository](/git-integration-for-jira-data-center/update-existing-repository-gij-self-managed)

[Delete Existing Repository](/git-integration-for-jira-data-center/delete-existing-repository-gij-self-managed)

