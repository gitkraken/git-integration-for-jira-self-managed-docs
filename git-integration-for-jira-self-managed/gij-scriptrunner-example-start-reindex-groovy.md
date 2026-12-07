---

title: Start reindex of a repository with ScriptRunner in Jira Data Center
description: "Start an asynchronous repository reindex in Git Integration for Jira Data Center from a ScriptRunner Groovy script with GIJFacade.doReindex."
post_date: "2022-07-14 19:16:27"
post_excerpt: "Start an asynchronous repository reindex in Git Integration for Jira Data Center from a ScriptRunner Groovy script with GIJFacade.doReindex."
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
tags: [scriptrunner, groovy, gijfacade, reindex, indexing]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "Start an asynchronous repository reindex in Git Integration for Jira Data Center from a ScriptRunner Groovy script with GIJFacade.doReindex."
---

In this example, `gijFacade.doReindex()` starts a reindex of repository `1` in Git Integration for Jira Data Center without the ScriptRunner script waiting for it to finish.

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
gijFacade.doReindex(REPO_ID);
```
