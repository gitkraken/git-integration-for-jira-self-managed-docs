---

title: Get all connected repositories with ScriptRunner in Jira Data Center
description: "This Groovy example lists all repositories connected to Git Integration for Jira Data Center from ScriptRunner with GIJFacade.getRepositories."
post_date: "2022-07-27 11:01:57"
post_excerpt: "This Groovy example lists all repositories connected to Git Integration for Jira Data Center from ScriptRunner with GIJFacade.getRepositories."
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
tags: [scriptrunner, groovy, gijfacade, repositories, list repositories]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "This Groovy example lists all repositories connected to Git Integration for Jira Data Center from ScriptRunner with GIJFacade.getRepositories."
---

Called with no arguments in ScriptRunner, `gijFacade.getRepositories()` returns every repository connected to Git Integration for Jira Data Center.

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;

@PluginModule
GIJFacade gijFacade;

gijFacade.getRepositories();
```
