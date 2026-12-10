---

title: Get branches for an issue with ScriptRunner in Jira Data Center
description: "List the branches associated with a Jira issue from ScriptRunner, using the getBranchesForIssue method of Git Integration for Jira Data Center."
post_date: "2022-07-14 19:47:46"
post_excerpt: "List the branches associated with a Jira issue from ScriptRunner, using the getBranchesForIssue method of Git Integration for Jira Data Center."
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
tags: [scriptrunner, groovy, gijfacade, branches, jira issue]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "List the branches associated with a Jira issue from ScriptRunner, using the getBranchesForIssue method of Git Integration for Jira Data Center."
---

In a ScriptRunner script, `gijFacade.getBranchesForIssue()` returns the branches that Git Integration for Jira Data Center associates with a Jira issue, here `TST-3`.

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;

@PluginModule
GIJFacade gijFacade;

gijFacade.getBranchesForIssue("TST-3");
```
