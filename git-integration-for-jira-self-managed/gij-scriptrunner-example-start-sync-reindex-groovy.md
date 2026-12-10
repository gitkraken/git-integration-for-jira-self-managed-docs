---

title: Start sync reindex of a repository with ScriptRunner in Jira Data Center
description: "When a ScriptRunner script must wait for a reindex to finish, GIJFacade.doReindexSynchronized reindexes a Git Integration for Jira Data Center repository."
post_date: "2022-07-14 19:16:27"
post_excerpt: "When a ScriptRunner script must wait for a reindex to finish, GIJFacade.doReindexSynchronized reindexes a Git Integration for Jira Data Center repository."
product: Git Integration for Jira Data Center
feature: ScriptRunner
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2022-08
llms_include: false
tags: [scriptrunner, groovy, gijfacade, reindex, synchronous reindex]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "When a ScriptRunner script must wait for a reindex to finish, GIJFacade.doReindexSynchronized reindexes a Git Integration for Jira Data Center repository."
---

Unlike `doReindex()`, `gijFacade.doReindexSynchronized()` waits until Git Integration for Jira Data Center finishes reindexing the repository before the ScriptRunner script continues.

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.rest.publicmodels.IndexStatusResponse;

@PluginModule
GIJFacade gijFacade;

int REPO_ID = 1;
gijFacade.doReindexSynchronized(REPO_ID);
```
