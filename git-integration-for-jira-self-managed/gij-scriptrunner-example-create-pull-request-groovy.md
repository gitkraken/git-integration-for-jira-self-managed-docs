---

title: Create a new pull/merge request with ScriptRunner in Jira Data Center
description: "With GIJFacade.createPullRequest, a ScriptRunner script opens a pull or merge request linked to a Jira issue in Git Integration for Jira Data Center."
post_date: "2022-07-18 09:13:24"
post_excerpt: "With GIJFacade.createPullRequest, a ScriptRunner script opens a pull or merge request linked to a Jira issue in Git Integration for Jira Data Center."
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
tags: [scriptrunner, groovy, gijfacade, create pull request, pull requests]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "With GIJFacade.createPullRequest, a ScriptRunner script opens a pull or merge request linked to a Jira issue in Git Integration for Jira Data Center."
---

ScriptRunner scripts open pull or merge requests in Git Integration for Jira Data Center with `gijFacade.createPullRequest()`, which takes the repository ID, the source and target branches, a title, and a Jira issue key.

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.scriptrunner.models.PullRequest;


@PluginModule
GIJFacade gijFacade;

int REPO_ID = 2;
gijFacade.createPullRequest(REPO_ID, "TST-4-branch", "main", "Title - Test PR to be closed", "TST-4");
```
