---

title: Get repositories for a project with ScriptRunner in Jira Data Center
description: "Given a Jira project key, GIJFacade.getRepositories returns that project's Git Integration for Jira Data Center repositories to a ScriptRunner script."
post_date: "2022-07-27 11:01:57"
post_excerpt: "Given a Jira project key, GIJFacade.getRepositories returns that project's Git Integration for Jira Data Center repositories to a ScriptRunner script."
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
tags: [scriptrunner, groovy, gijfacade, repositories, project key]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "Given a Jira project key, GIJFacade.getRepositories returns that project's Git Integration for Jira Data Center repositories to a ScriptRunner script."
---

When a ScriptRunner script passes a Jira project key such as `TST` to `gijFacade.getRepositories()`, Git Integration for Jira Data Center returns the repositories for that project.

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;

@PluginModule
GIJFacade gijFacade;

gijFacade.getRepositories("TST");
```
