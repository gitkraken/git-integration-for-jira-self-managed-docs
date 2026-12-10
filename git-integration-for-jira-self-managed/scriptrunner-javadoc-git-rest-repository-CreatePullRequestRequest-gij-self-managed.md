---

title: ScriptRunner - Javadocs - Class CreatePullRequestRequest
description: "Use CreatePullRequestRequest to set the branches, title, issue key, and integration type of a pull or merge request in Git Integration for Jira Data Center."
post_date: "2022-07-11 07:51:04"
post_excerpt: "Use CreatePullRequestRequest to set the branches, title, issue key, and integration type of a pull or merge request in Git Integration for Jira Data Center."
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
last_verified: 2022-08
llms_include: true
tags: [scriptrunner, javadoc, api, createpullrequestrequest, pull requests, merge requests]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Class CreatePullRequestRequest"
    nav_order: 80
    nav_parent: "scriptrunner-javadoc-git-services-gijfacade-gij-self-managed"
    page_type: "content"
    card_icon: "code"
    card_color: "purple"
    card_description: "CreatePullRequestRequest, the ScriptRunner API model for creating a pull or merge request"
    rank_math_description: "Use CreatePullRequestRequest to set the branches, title, issue key, and integration type of a pull or merge request in Git Integration for Jira Data Center."
---

* Package [com.bigbrassband.jira.git.rest.repository](#)
*  *[Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)*  \> [CreatePullRequestRequest](#) (this page)



CreatePullRequestRequest holds the base branch, compare branch, title, and Jira issue key of a pull or merge request to create with Git Integration for Jira Data Center.

## Summary
#### Constructors
| Visibility | Signature |
| --- | --- |
| `public` | [CreatePullRequestRequest](#createpullrequestrequest)() |
| `public` | [CreatePullRequestRequest](#createpullrequestrequeststring-string-string-string-string)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  baseBranch,  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  compareBranch,  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  title,  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  issueKey,  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  integrationType) |

#### Methods
| Type and modifiers | Method signature |
| --- | --- |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getBaseBranch](#getbasebranch)() |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getCompareBranch](#getcomparebranch)() |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getIntegrationType](#getintegrationtype)() |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getIssueKey](#getissuekey)() |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getTitle](#gettitle)() |
| `public` `void` | [setBaseBranch](#setbasebranchstring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  baseBranch) |
| `public` `void` | [setCompareBranch](#setcomparebranchstring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  compareBranch) |
| `public` `void` | [setIntegrationType](#setintegrationtypestring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  integrationType) |
| `public` `void` | [setIssueKey](#setissuekeystring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  issueKey) |
| `public` `void` | [setTitle](#settitlestring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  title) |



# Constructors
## CreatePullRequestRequest()




## CreatePullRequestRequest(String, String, String, String, String)





# Methods
## getBaseBranch()




## getCompareBranch()




## getIntegrationType()




## getIssueKey()




## getTitle()




## setBaseBranch(String)




## setCompareBranch(String)




## setIntegrationType(String)




## setIssueKey(String)




## setTitle(String)





