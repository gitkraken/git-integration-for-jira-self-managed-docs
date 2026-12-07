---

title: Create a new branch with ScriptRunner in Jira Data Center
description: "Create a new branch in a repository connected to Git Integration for Jira Data Center from a ScriptRunner Groovy script with GIJFacade.createBranch."
post_date: "2022-07-14 19:47:46"
post_excerpt: "Create a new branch in a repository connected to Git Integration for Jira Data Center from a ScriptRunner Groovy script with GIJFacade.createBranch."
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
tags: [scriptrunner, groovy, gijfacade, create branch, branches]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "Create a new branch in a repository connected to Git Integration for Jira Data Center from a ScriptRunner Groovy script with GIJFacade.createBranch."
---

With `gijFacade.createBranch()`, a ScriptRunner script creates a branch in a repository connected to Git Integration for Jira Data Center, here `newBranch` forked from `master`.

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;

@PluginModule
GIJFacade gijFacade;

int REPO_ID = 1;
gijFacade.createBranch(REPO_ID, "newBranch", "master");
```
