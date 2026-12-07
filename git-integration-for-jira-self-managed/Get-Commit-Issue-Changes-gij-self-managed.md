---

title: Get Commit Issue Changes API for Jira Data Center
description: "List the Jira issues associated with a commit in a repository using the Get Commit Issue Changes REST API in Git Integration for Jira Data Center."
post_date: "2022-05-06 14:46:22"
post_excerpt: "List the Jira issues associated with a commit in a repository using the Get Commit Issue Changes REST API in Git Integration for Jira Data Center."
product: Git Integration for Jira Data Center
feature: REST API
content_type: reference
audience: developer
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2024-06
llms_include: true
tags: [rest api, commits api, commit issue association, issue keys, get request]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "rest-api-gij-self-managed"
    nav_label: "Get Commit Issue Changes API"
    nav_order: 20
    nav_parent: "commits-api-gij-self-managed"
    page_type: "content"
    card_icon: "api"
    card_color: "blue"
    card_description: "List the Jira issues associated with a specific commit in a repository using the Get Commit Issue Changes REST API"
    rank_math_description: "List the Jira issues associated with a commit in a repository using the Get Commit Issue Changes REST API in Git Integration for Jira Data Center."
---

<!-- commits REST API -->

The Get Commit Issue Changes API in Git Integration for Jira Data Center returns the list of issues associated with the commit from the specified repository.

> **Info:** There are two types of users who can perform the Get Commit Issue Changes API call:
> <ol style='margin-bottom:-20px'>
> <li>Jira <b>administrators</b></li>
> <li>Jira user who has <b>all</b> of the following:
> <ul>
> <li><b>View/browse permissions</b> to the project;</li>
> <li><b>View Development Tools permissions</b> to the same project; and</li>
> <li>The repository is <b>associated</b> to the project.</li>
> </ul>
> </li>
> </ol>

&nbsp;

### url
`{JiraBaseURL}/rest/gitplugin/1.0/repository/{repoId}/commits/{commitHash}/issues`

### method
GET

### Parameters

| Field | Description |
| :--- | :--- |
| _**jira-host**_ | _String_. Required.<br><br>This is the default url location where you host your Jira.<br><br>For example:<br>`http://local-host-jira.com:2990`<br>`https://jira.your-organization.com` |
| _**repoId**_ | _Integer_. Required.<br><br>Substitute `{repoId}` with the actual repository ID.<br><br>Use the Repository REST API to obtain the connected repositories' IDs. |
| _**commitHash**_ | _String_. Required.<br><br>This is the hash of the commit that you want the results from.<br><br>**Example:**  `e012663bf9bd968388faa510cb5b310e4798c512` |

### Response

Returns the result for the example below.

### Examples

`http://jira.yourorg.com:2990/rest/gitplugin/1.0/repository/1/commit/e012663bf9bd968388faa510cb5b310e4798c512/issues`

**Result:**
```json
{
 "success": true,
 "issueKeys":[
     "TEST-999",
     "NEXT-3",
     "TEST-6",
     "TEST-2",
     "TEST-1"
 ]
}
```

The resulting _**issueKeys**_ are the existing Jira issues that are currently associated with the commit that has the specified commit hash.

**Example for GET queries:**

```powershell
GET /jira/rest/gitplugin/1.0/repository/1/commits/e012663bf9bd968388faa510cb5b310e4798c512/issues HTTP/1.1

Host: local-host-jira.com:2990
Content-Type: application/json
```

&nbsp;

### Commits REST APIs

[Get Commits](/git-integration-for-jira-data-center/get-Commits-gij-self-managed)

**Get Commit Issue Changes** (this page)

[Update Commit Issue Changes](/git-integration-for-jira-data-center/update-commit-issue-changes-gij-self-managed)

