---

title: TFS Not authorized exception when Jira Data Center is behind a proxy
description: "Fix TFS Not authorized errors in Git Integration for Jira Data Center when Jira runs behind a proxy by adding your Git server to JVM nonProxyHosts."
post_date: "2022-05-05 20:27:23"
post_excerpt: "Fix TFS Not authorized errors in Git Integration for Jira Data Center when Jira runs behind a proxy by adding your Git server to JVM nonProxyHosts."
product: Git Integration for Jira Data Center
feature: Proxy and SSL
content_type: troubleshooting
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [azure-devops-server]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2024-12
llms_include: true
tags: [proxy, tfs, not authorized, nonproxyhosts, jvm parameters]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "troubleshooting-articles-gij-self-managed"
    nav_label: "TFS – Not authorized exception when Jira works thru proxy"
    nav_order: 240
    nav_parent: "troubleshooting-articles-gij-self-managed"
    page_type: "content"
    card_icon: "shield-lock"
    card_color: "red"
    card_description: "Fix TFS Not authorized errors when Jira runs behind a proxy by configuring JVM proxy settings and adding the Git server to nonProxyHosts"
    git_hosts: ["azure-devops-server"]
    rank_math_description: "Fix TFS Not authorized errors in Git Integration for Jira Data Center when Jira runs behind a proxy by adding your Git server to JVM nonProxyHosts."
---

When Jira runs behind a proxy, Git Integration for Jira Data Center can fail to reach Azure DevOps Server (TFS) repositories over the Git protocol and report a `not authorized` exception. Adding your Git server host to the JVM `nonProxyHosts` parameters lets Jira reach it without the proxy.

### Problem

Technical error reported from the git client:

```java
org.eclipse.jgit.errors.TransportException
http://127.0.0.1:8080/tfs/DefaultCollection/_git/console-app/: not authorized
```

Attempt to connect to the Git server failed. This may be because of invalid username and password or may be because of a network error.


### Diagnosis

The error is similar to _**"service=git-upload pack not found"**_ type errors and happens when the credentials being used by the Git Integration app do not have access to clone the specified Git repositories. There's the possibility to see the repositories from the TFS API (they are actually listed) but unable to access them via the Git protocol.



### Solution

If you are using proxy, configure your Jira with the following parameter format:

```python
Dhttp.proxyHost=<your-proxy-host>
Dhttps.proxyHost=<your-proxy-host>
Dhttp.proxyPort=<your-proxy-port>
Dhttps.proxyPort=<your-proxy-port>
Dhttp.proxyUser=*****
Dhttps.proxyUser=*****
Dhttp.proxyPassword=*****
Dhttps.proxyPassword=*****
Dhttp.nonProxyHosts=*.some.mask|localhost|1.1.1.1<someIP>
Dhttps.nonProxyHosts=*.some.mask|localhost|1.1.1.1<someIP>
```

Enter **`<your-git-server-host>`** to **`nonProxyHosts`** entries.

Usually, the **nonProxyHosts** are the list of servers that the JVM should **not** send through the proxy. This is because they are in the same data center and a private address.

Wildcards are supported:

```python
-Dhttp.nonProxyHosts=*.git.server.host
-Dhttps.nonProxyHosts=*.git.server.host
```

Or instead, use pipe and quotes for multiple hosts:

```python
-Dhttp.nonProxyHosts="your.git.server.host1|your.git.server.host2"
-Dhttps.nonProxyHosts="your.git.server.host1|your.git.server.host2"
```

> **Info:** <b>Contact Us</b><br>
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

**TFS - Not authorized exception when Jira works thru proxy** (this page)

[Unexpected exception parsing XML document from URL error in log](/git-integration-for-jira-data-center/Unexpected-exception-parsing-XML-document-from-URL-error-in-log-gij-self-managed)

[Why don't I see the Create Branch or Pull Request features?](/git-integration-for-jira-data-center/why-dont-i-see-the-create-branch-or-pull-request-features-gij-self-managed)

[Your token has not been granted the required scopes](/git-integration-for-jira-data-center/Your-token-has-not-been-granted-the-required-scopes-gij-self-managed)

[When a GIJ license expires, it shows up as a session error to the user](/git-integration-for-jira-data-center/when-a-license-expires-a-session-error-is-shown-to-the-user-gij-self-managed)

[edDSA provider not supported WARN in logs](/git-integration-for-jira-data-center/edDSA-provider-not-supported-WARN-in-logs-gij-self-managed)

