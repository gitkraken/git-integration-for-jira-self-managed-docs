---

title: Fix nested repository performance issues in Jira Data Center
description: "When Enforce Git service permissions is on in Git Integration for Jira Data Center 4.19 or earlier, nested repositories that fail to clone slow each reindex."
post_date: "2022-05-05 15:37:47"
post_excerpt: "When Enforce Git service permissions is on in Git Integration for Jira Data Center 4.19 or earlier, nested repositories that fail to clone slow each reindex."
product: Git Integration for Jira Data Center
feature: Performance and Memory
content_type: troubleshooting
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: legacy
last_verified: 2024-12
llms_include: true
tags: [performance, nested repositories, git service permissions, jmespath filters, upgrade]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "troubleshooting-articles-gij-self-managed"
    nav_label: "Fix performance issues for nested cloned repositories with enabled Git Service Permissions mode"
    nav_order: 10
    nav_parent: "troubleshooting-articles-gij-self-managed"
    page_type: "content"
    card_icon: "gauge"
    card_color: "red"
    card_description: "Fix slow performance and high CPU on GIJ 4.19 and earlier when Git Service Permissions mode is on and nested repositories fail to clone during reindex"
    rank_math_description: "When Enforce Git service permissions is on in Git Integration for Jira Data Center 4.19 or earlier, nested repositories that fail to clone slow each reindex."
---

Git Integration for Jira Data Center 4.19 and earlier can slow down, with high CPU usage, when **Enforce Git service permissions** is on and each reindex keeps trying to clone nested repositories that fail. Upgrade to version 4.20 or later, or exclude those repositories with a JMESPath filter.

<!-- TROUBLESHOOTING -->

### Problem

There will be some performance issues when the following conditions are met:

*   you are using GIJ 4.19 or earlier

*   you have enabled “Enforced git permissions” in General settings

*   with each reindex of some of your integration, GIJ also tries to detect new nested repositories, which for some reason, can't be cloned. The root cause could be one or some of the following:

    *   Corrupt pack file errors

    *   Max object size error

    *   Git -upload pack errors for multiple repositories

    *   Timeout errors

    *   401 error with a different user

    *   Error getting repository permissions for user XXXXXXXX – 401 unauthorized error

&nbsp;

### Diagnosis

With each reindex of the integration, permissions for all the users PATs are recalculated. It’s a heavy calculation degrading performance, high CPU usage and increasing a possibility of exceeding GitService rate limit.

&nbsp;

### Solution

Upgrade to GIJ 4.20 or later.

![](/wp-content/uploads/gij-gitserver-setup-jmespath-exclude-example.png)

If you can’t upgrade due to production workflow policies for now, then setup a JMESPath filter for the integration to exclude the affected nested repositories.

![](/wp-content/uploads/gij-gitserver-manage-apps-app-update.png)

> **Info:** <b>Contact us</b><br>
> If you still have a question - reach out to our <a href='https://help.gitkraken.com/git-integration-for-jira-data-center/gij-self-hosted-contact-support/'>Support Desk</a> or email us at <a href='mailto:gijsupport@gitkraken.com'>gijsupport@gitkraken.com</a>.

&nbsp;

### More articles about troubleshooting, workarounds and solutions

[Why I am getting the error, “git-upload-pack not permitted”?](/git-integration-for-jira-data-center/why-i-am-getting-the-error-git-upload-pack-not-permitted-gij-self-managed/)

[Avoid OutOfMemory exceptions by configuring or memory allocation with Jira to accommodate large repositories](/git-integration-for-jira-data-center/avoid-outofmemory-exceptions-by-configuring-or-memory-allocation-with-jira-to-accommodate-large-repositories-gij-self-managed)

[Cannot auto-deploy some tracked repositories: Specified origin is incorrect or not supported](/git-integration-for-jira-data-center/Cannot-auto-deploy-some-tracked-repositories-gij-self-managed)

[Connection Reset when Accessing the Database](/git-integration-for-jira-data-center/Connection-reset-when-accessing-the-database-gij-self-managed)

["Dangerous use of multiple connections" error on local database](/git-integration-for-jira-data-center/Dangerous-use-of-multiple-connections-error-on-local-database-gij-self-managed)

[Duplicate entry 0 for key PRIMARY exceptions in log](/git-integration-for-jira-data-center/Duplicate-entry-0-for-key-PRIMARY-exceptions-in-log-gij-self-managed)

[Error while reindexing – Java heap space / Object too large, rejecting the pack](/git-integration-for-jira-data-center/Error-while-reindexing-Java-heap-space-Object-too-large,-rejecting-the-pack-gij-self-managed)

[Error creating git branches and also using NFS](/git-integration-for-jira-data-center/error-creating-git-branches-gitlabpropertiesnotinitializedexception-and-using-nfs-gij-self-managed)

**Fix performance issues for nested cloned repositories with enabled Git Service Permissions mode** (this page)

[Fixing reindex issues using Indexing Queue Viewer](/git-integration-for-jira-data-center/fixing-reindex-issues-using-indexing-queue-viewer)

[Gitolite integration: Why the Git integration app not see the master branch?](/git-integration-for-jira-data-center/Gitolite-integration--why-the-Git-integration-app-not-see-the-master-branch-gij-self-managed)

[Health Check: Database Collation](/git-integration-for-jira-data-center/Health-check--database-collation-gij-self-managed)

[Indexing error – Too many open files](/git-integration-for-jira-data-center/Indexing-error-Too-many-open-files-gij-self-managed)

[Installation fails when installing manually](/git-integration-for-jira-data-center/Installation-fails-when-installing-manually-gij-self-managed)

[Jira index error: IndexNotFoundException: no segments* file found](/git-integration-for-jira-data-center/Jira-index-error--IndexNotFoundException--no-segments-file-found)

[Malformed input or input contains unmappable characters](/git-integration-for-jira-data-center/Malformed-input-or-input-contains-unmappable-characters-gij-self-managed)

[Personal access token failing Azure DevOps integration with Not Authorized error](/git-integration-for-jira-data-center/Personal-access-token-failing-azure-devops-integration-with-Not-Authorized-error-gij-self-managed)

[Problems with shared home on Azure Storage](/git-integration-for-jira-data-center/Problems-with-shared-home-on-azure-storage-gij-self-managed)

[Pull request index error: org.json.JSONException](/git-integration-for-jira-data-center/Pull-request-index-error--JSONException-gij-self-managed)

[Repositories missing from Azure DevOps integration](/git-integration-for-jira-data-center/Repositories-missing-from-azure-devops-integration-gij-self-managed)

["Service proxy has been destroyed" exceptions in log](/git-integration-for-jira-data-center/service-proxy-has-been-destroyed-exceptions-in-log-gij-self-managed)

[SQLException 'Incorrect string value' in merge requests](/git-integration-for-jira-data-center/sqlexception-incorrect-string-value-in-merge-requests-gij-self-managed)

[SSH key file format is invalid](/git-integration-for-jira-data-center/ssh-key-file-format-is-invalid-gij-self-managed)

[TFS - Not authorized exception when Jira works thru proxy](/git-integration-for-jira-data-center/tfs-not-authorized-exception-when-jira-works-thru-proxy-gij-self-managed)

[Unexpected exception parsing XML document from URL error in log](/git-integration-for-jira-data-center/unexpected-exception-parsing-xml-document-from-url-error-in-log-gij-self-managed)

[Why don't I see the Create Branch or Pull Request features?](/git-integration-for-jira-data-center/why-dont-i-see-the-create-branch-or-pull-request-features-gij-self-managed)

[Your token has not been granted the required scopes](/git-integration-for-jira-data-center/Your-token-has-not-been-granted-the-required-scopes-gij-self-managed)

[When a GIJ license expires, it shows up as a session error to the user](/git-integration-for-jira-data-center/when-a-license-expires-a-session-error-is-shown-to-the-user-gij-self-managed)

[edDSA provider not supported WARN in logs](/git-integration-for-jira-data-center/edDSA-provider-not-supported-WARN-in-logs-gij-self-managed)

