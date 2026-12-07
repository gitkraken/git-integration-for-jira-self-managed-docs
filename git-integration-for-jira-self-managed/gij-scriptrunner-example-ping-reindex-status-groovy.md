---

title: Get reindex status with ScriptRunner in Jira Data Center
description: "Start a repository reindex from ScriptRunner and poll GIJFacade.getReindexStatus until Git Integration for Jira Data Center reports it finished."
post_date: "2022-07-14 19:16:27"
post_excerpt: "Start a repository reindex from ScriptRunner and poll GIJFacade.getReindexStatus until Git Integration for Jira Data Center reports it finished."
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
tags: [scriptrunner, groovy, gijfacade, reindex, reindex status]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "Start a repository reindex from ScriptRunner and poll GIJFacade.getReindexStatus until Git Integration for Jira Data Center reports it finished."
---

A ScriptRunner script can start a reindex with `gijFacade.doReindex()` and then poll `gijFacade.getReindexStatus()` with the returned thread ID until Git Integration for Jira Data Center reports the reindex finished.

# Example of a script pinging reindex status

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
String threadId = gijFacade.doReindex(REPO_ID);

boolean isFinished = false;
while (!isFinished) {
    Thread.sleep(200);
    IndexStatusResponse res = gijFacade.getReindexStatus(threadId);
    isFinished = res.finished;
    log.error(res.toString() + " " + res.getMessages().last().toString());
}
```

**Note:**<br>
The `gijFacade.doReindexSynchronized(repoId)` function does the same thing.

