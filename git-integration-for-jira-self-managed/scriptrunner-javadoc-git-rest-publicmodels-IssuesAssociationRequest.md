---

title: ScriptRunner - Javadocs - Class IssuesAssociationRequest
description: "Build the Jira issue links to add to or remove from a Git commit with IssuesAssociationRequest in the Git Integration for Jira Data Center ScriptRunner API."
post_date: "2022-07-11 07:51:04"
post_excerpt: "Build the Jira issue links to add to or remove from a Git commit with IssuesAssociationRequest in the Git Integration for Jira Data Center ScriptRunner API."
product: Git Integration for Jira Data Center
feature: ScriptRunner
content_type: api-reference
audience: developer
plan_required: [all]
deployment: Jira Data Center
git_hosts: [n/a]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2024-09
llms_include: true
tags: [scriptrunner, javadoc, api, issuesassociationrequest, issue association]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Class IssuesAssociationRequest"
    nav_order: 40
    nav_parent: "scriptrunner-javadoc-git-services-gijfacade-gij-self-managed"
    page_type: "content"
    card_icon: "code"
    card_color: "purple"
    card_description: "IssuesAssociationRequest, the ScriptRunner API model for associating Jira issues with Git commits"
    rank_math_description: "Build the Jira issue links to add to or remove from a Git commit with IssuesAssociationRequest in the Git Integration for Jira Data Center ScriptRunner API."
---
<!-- The package link is flagged as 404 by web crawlers. This is intended as is. -->

* Package [com.bigbrassband.jira.git.rest.publicmodels](README.html)
*  *[Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)*  \> [IssuesAssociationRequest](IssuesAssociationRequest.html.md)



In the Git Integration for Jira Data Center ScriptRunner API, IssuesAssociationRequest collects the Jira issue keys to link to or unlink from a Git commit through its `addLink()` and `removeLink()` methods.

## Summary
#### Constructors
| Visibility | Signature |
| --- | --- |
| `public` | [IssuesAssociationRequest](#issuesassociationrequest)() |

#### Methods
| Type and modifiers | Method signature |
| --- | --- |
| `public` [IssuesAssociationRequest](IssuesAssociationRequest.html.md) | [addLink](#addlinkstring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  issueKey) |
| `public` [IssuesAssociationRequest](IssuesAssociationRequest.html.md) | [removeLink](#removelinkstring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  issueKey) |



# Constructors
## IssuesAssociationRequest()





# Methods
## addLink(String)




## removeLink(String)




