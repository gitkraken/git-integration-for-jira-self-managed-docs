---

title: Update commit issue associations with ScriptRunner in Jira Data Center
description: "To change which Jira issues a commit is linked to in Git Integration for Jira Data Center, a ScriptRunner script calls GIJFacade.updateCommitIssueChanges."
post_date: "2022-07-14 19:16:27"
post_excerpt: "To change which Jira issues a commit is linked to in Git Integration for Jira Data Center, a ScriptRunner script calls GIJFacade.updateCommitIssueChanges."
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
tags: [scriptrunner, groovy, gijfacade, commit issue association, linking commits]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "To change which Jira issues a commit is linked to in Git Integration for Jira Data Center, a ScriptRunner script calls GIJFacade.updateCommitIssueChanges."
---

Commit-to-issue links in Git Integration for Jira Data Center can be changed from ScriptRunner with `gijFacade.updateCommitIssueChanges()`, which takes the repository ID, the commit hash, and an `IssuesAssociationRequest` (here adding a link to `TST-6`).

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.rest.publicmodels.IssuesAssociationRequest;

@PluginModule
GIJFacade gijFacade;

int REPO_ID = 1;
gijFacade.updateCommitIssueChanges(REPO_ID, "ec43e12cda0fa4f021d4dead8eadb8781efbb4b0", new IssuesAssociationRequest().addLink("TST-6"));
```
