---

title: ScriptRunner - Javadocs - Class Branch
description: "Branch is the ScriptRunner model Git Integration for Jira Data Center uses for a Git branch, with its name, external URL, repository, and ahead/behind counts."
post_date: "2022-07-11 07:51:04"
post_excerpt: "Branch is the ScriptRunner model Git Integration for Jira Data Center uses for a Git branch, with its name, external URL, repository, and ahead/behind counts."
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
tags: [scriptrunner, javadoc, api, branch, branches]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Class Branch"
    nav_order: 130
    nav_parent: "scriptrunner-javadoc-git-services-gijfacade-gij-self-managed"
    page_type: "content"
    card_icon: "code"
    card_color: "purple"
    card_description: "Branch, the ScriptRunner API model for Git branch information"
    rank_math_description: "Branch is the ScriptRunner model Git Integration for Jira Data Center uses for a Git branch, with its name, external URL, repository, and ahead/behind counts."
---
<!-- The Branch link is flagged as 404 by web crawlers. This is intended as is. -->

* Package [com.bigbrassband.jira.git.services.scriptrunner.models](#)
*  *[Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)*  \> [Branch](#)

In Git Integration for Jira Data Center ScriptRunner scripts, a Branch object gives a Git branch's name, its link on the Git server, its repository, and how far ahead or behind the main branch it is.


## Summary
#### Constructors
| Visibility | Signature |
| --- | --- |
| `public` | [Branch](#branchstring-string-repository)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  name,  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  externalUrl, [Repository](/git-integration-for-jira-data-center/scriptrunner-javadoc-git-rest-publicmodels-Repository-gij-self-managed/) repository) |
| `public` | [Branch](#branchstring-string-int-int-repository)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  name,  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  externalUrl, `int` ahead, `int` behind, [Repository](/git-integration-for-jira-data-center/scriptrunner-javadoc-git-rest-publicmodels-Repository-gij-self-managed/) repository) |

#### Methods
| Type and modifiers | Method signature |
| --- | --- |
| `public` `int` | [getAhead](#getahead)() |
| `public` `int` | [getBehind](#getbehind)() |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getExternalUrl](#getexternalurl)() |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getName](#getname)() |
| `public` [Repository](/git-integration-for-jira-data-center/scriptrunner-javadoc-git-rest-publicmodels-Repository-gij-self-managed/) | [getRepository](#getrepository)() |
| `public` `boolean` | [isAheadBehindPresented](#isaheadbehindpresented)() |



# Constructors
## Branch(String, String, Repository)




## Branch(String, String, int, int, Repository)



# Methods
## getAhead()
How far ahead is the branch from the main branch.



## getBehind()
How far behind is the branch from the main branch.



## getExternalUrl()
Link to the branch on Github/Gitlab/etc...



## getName()
Returns the branch name.



## getRepository()
Returns the repository the branch belongs to.



## isAheadBehindPresented()
Returns whether branch ahead and behind are defined/calculated/meaningful.




