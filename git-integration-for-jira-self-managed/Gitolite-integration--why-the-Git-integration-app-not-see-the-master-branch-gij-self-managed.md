---

title: Gitolite master branch missing in Git Integration for Jira Data Center
description: "When Gitolite repositories on the Jira server show No commits in Git Integration for Jira Data Center, fix the file permissions and the Gitolite UMASK value."
post_date: "2022-10-05 12:40:01"
post_excerpt: "When Gitolite repositories on the Jira server show No commits in Git Integration for Jira Data Center, fix the file permissions and the Gitolite UMASK value."
product: Git Integration for Jira Data Center
feature: Tracked Folders
content_type: troubleshooting
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [gitolite]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2024-12
llms_include: true
tags: [gitolite, umask, file permissions, tracked folders, missing branch]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "troubleshooting-articles-gij-self-managed"
    nav_label: "Gitolite integration – Why the Git integration app not see the master branch?"
    nav_order: 110
    nav_parent: "troubleshooting-articles-gij-self-managed"
    page_type: "content"
    card_icon: "folder-search"
    card_color: "red"
    card_description: "Fix Gitolite repositories on the Jira server that show No commits or missing branch errors by correcting file permissions and the UMASK setting"
    git_hosts: ["gitolite"]
    rank_math_description: "When Gitolite repositories on the Jira server show No commits in Git Integration for Jira Data Center, fix the file permissions and the Gitolite UMASK value."
---

<!-- TROUBLESHOOTING -->

### Problem

After you create a new bare Gitolite repository and add it to Git Integration for Jira Data Center, the Repository Browser may not show your latest changes, including commits with smart commit tags.

&nbsp;

### Diagnosis

The following criteria are true:

*   Repositories are located on the same Linux machine as Jira.
*   Repositories are connected through the "Tracked folder" feature.
*   A user has made commits locally and pushed them to their Jira + git server.
*   The Git Integration app shows "No commits" message and "Branch does not exists" errors.
Solutions

It appears that the issue is really in the permissions of the files. Check them by manually updating the permissions of the files to proper values and reindex the repository via the Git Integration app.

Set the **UMASK** setting as mentioned in [https://stackoverflow.com/questions/15082590/git-object-folder-permission](https://stackoverflow.com/questions/15082590/git-object-folder-permission).

For gitolite and git repository on the same server as Jira, set the UMASK value in .gitolite.rc file to the following:

```
From UMASK => 0077
To UMASK => 0027
```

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

[Fix performance issues for nested cloned repositories with enabled Git Service Permissions mode](/git-integration-for-jira-data-center/Fix-performance-issues-for-nested-cloned-repositories-with-enabled-secure-mode-gij-self-managed)

[Fixing reindex issues using Indexing Queue Viewer](/git-integration-for-jira-data-center/fixing-reindex-issues-using-indexing-queue-viewer)

**Gitolite integration: Why the Git integration app not see the master branch?** (this page)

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

[Unexpected exception parsing XML document from URL error in log](/git-integration-for-jira-data-center/Unexpected-exception-parsing-XML-document-from-URL-error-in-log-gij-self-managed)

[Why don't I see the Create Branch or Pull Request features?](/git-integration-for-jira-data-center/why-dont-i-see-the-create-branch-or-pull-request-features-gij-self-managed)

[Your token has not been granted the required scopes](/git-integration-for-jira-data-center/Your-token-has-not-been-granted-the-required-scopes-gij-self-managed)

[When a GIJ license expires, it shows up as a session error to the user](/git-integration-for-jira-data-center/when-a-license-expires-a-session-error-is-shown-to-the-user-gij-self-managed)

[edDSA provider not supported WARN in logs](/git-integration-for-jira-data-center/edDSA-provider-not-supported-WARN-in-logs-gij-self-managed)

