---

title: Get commits for an issue with ScriptRunner in Jira Data Center
description: "In ScriptRunner, GIJFacade.getCommitsForIssue returns the commits that Git Integration for Jira Data Center has linked to a Jira issue."
post_date: "2022-07-14 19:16:27"
post_excerpt: "In ScriptRunner, GIJFacade.getCommitsForIssue returns the commits that Git Integration for Jira Data Center has linked to a Jira issue."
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
tags: [scriptrunner, groovy, gijfacade, commits, jira issue]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "In ScriptRunner, GIJFacade.getCommitsForIssue returns the commits that Git Integration for Jira Data Center has linked to a Jira issue."
---

Pass a Jira issue key to `gijFacade.getCommitsForIssue()` in ScriptRunner to get the commits Git Integration for Jira Data Center has associated with that issue.

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;

@PluginModule
GIJFacade gijFacade;

gijFacade.getCommitsForIssue("TST-2");
```
