---

title: Delete a branch with ScriptRunner in Jira Data Center
description: "A ScriptRunner script can delete a branch from a repository connected to Git Integration for Jira Data Center by calling GIJFacade.deleteBranch."
post_date: "2022-07-14 19:47:46"
post_excerpt: "A ScriptRunner script can delete a branch from a repository connected to Git Integration for Jira Data Center by calling GIJFacade.deleteBranch."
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
tags: [scriptrunner, groovy, gijfacade, delete branch, branches]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "A ScriptRunner script can delete a branch from a repository connected to Git Integration for Jira Data Center by calling GIJFacade.deleteBranch."
---

This ScriptRunner script deletes the branch `someBranch` from repository `1` in Git Integration for Jira Data Center by passing the repository ID and the branch name to `gijFacade.deleteBranch()`.

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;

@PluginModule
GIJFacade gijFacade;

int REPO_ID = 1;
gijFacade.deleteBranch(REPO_ID, "someBranch");
```
