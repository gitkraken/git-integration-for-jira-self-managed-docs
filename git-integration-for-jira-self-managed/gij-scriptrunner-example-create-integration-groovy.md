---

title: Connect to an integration with ScriptRunner in Jira Data Center
description: "Connect a GitLab integration with a personal access token and JMESPath filter to Git Integration for Jira Data Center from a ScriptRunner script."
post_date: "2022-07-25 13:12:43"
post_excerpt: "Connect a GitLab integration with a personal access token and JMESPath filter to Git Integration for Jira Data Center from a ScriptRunner script."
product: Git Integration for Jira Data Center
feature: ScriptRunner
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [gitlab]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2022-08
llms_include: false
tags: [scriptrunner, groovy, gijfacade, create integration, jmespath]
taxonomy:
    category: git-integration-for-jira-data-center
custom_fields:
    rank_math_description: "Connect a GitLab integration with a personal access token and JMESPath filter to Git Integration for Jira Data Center from a ScriptRunner script."
---

`gijFacade.createIntegration()` connects a new integration to Git Integration for Jira Data Center from ScriptRunner; this example builds a GitLab `IntegrationRequest` with a personal access token, a display name, and a JMESPath API filter.

```groovy
import com.onresolve.scriptrunner.runner.customisers.WithPlugin
import com.onresolve.scriptrunner.runner.customisers.PluginModule
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.GIJFacade;
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.services.integration.IntegrationType;
@WithPlugin("com.xiplink.jira.git.jira_git_plugin")
import com.bigbrassband.jira.git.rest.integration.IntegrationRequest;


@PluginModule
GIJFacade gijFacade;

IntegrationRequest newIntegration = new IntegrationRequest(IntegrationType.GITLAB, null, "yourPat", "My GitLab Integration");
newIntegration.setApiFilter("[?contains(name, 'test')]");
gijFacade.createIntegration(newIntegration);
```
