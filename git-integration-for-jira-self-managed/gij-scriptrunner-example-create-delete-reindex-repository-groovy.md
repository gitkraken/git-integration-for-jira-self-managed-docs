---

title: Create and reindex a repository with ScriptRunner in Jira Data Center
description: "A ScriptRunner Groovy script connects a public GitHub repository to Git Integration for Jira Data Center, reindexes it synchronously, and can then delete it."
post_date: "2022-07-13 11:45:23"
post_excerpt: "A ScriptRunner Groovy script connects a public GitHub repository to Git Integration for Jira Data Center, reindexes it synchronously, and can then delete it."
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
tags: [scriptrunner, groovy, gijfacade, create repository, delete repository, reindex]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "A ScriptRunner Groovy script connects a public GitHub repository to Git Integration for Jira Data Center, reindexes it synchronously, and can then delete it."
---

After `gijFacade.createRepository()` connects a public GitHub repository to Git Integration for Jira Data Center, this ScriptRunner script reindexes it with `gijFacade.doReindexSynchronized()` and logs whether the reindex succeeded.

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.rest.publicmodels.Repository;

String SMALL_PUBLIC_REPO_HTTP_ORIGIN = "https://github.com/githubtraining/hellogitworld.git";

@PluginModule
GIJFacade gijFacade;

Repository newRepoParams = new Repository();
newRepoParams.setOrigin(SMALL_PUBLIC_REPO_HTTP_ORIGIN);
newRepoParams.setGitViewerEnabled(true);

Integer newRepoId = null;

try {
    newRepoParams = gijFacade.createRepository(newRepoParams);
    newRepoId = newRepoParams.getId();
    log.error("new repo id = " + newRepoId);

    boolean isSuccessful = gijFacade.doReindexSynchronized(newRepoId);
    log.error("reindex has finished. isSuccessful = " + isSuccessful);
} finally {
    if (newRepoId != null) {
        //gijFacade.deleteRepository(newRepoId, true); // uncomment the code to delete the repository at the end
    }
}
```
