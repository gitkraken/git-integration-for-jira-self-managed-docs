---

title: ScriptRunner - Javadocs - Class IndexStatusResponse
description: "When a ScriptRunner script checks a reindex in Git Integration for Jira Data Center, IndexStatusResponse reports its progress, errors, and log messages."
post_date: "2022-07-11 07:51:04"
post_excerpt: "When a ScriptRunner script checks a reindex in Git Integration for Jira Data Center, IndexStatusResponse reports its progress, errors, and log messages."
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
last_verified: 2023-06
llms_include: true
tags: [scriptrunner, javadoc, api, indexstatusresponse, reindex, indexing]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Class IndexStatusResponse"
    nav_order: 30
    nav_parent: "scriptrunner-javadoc-git-services-gijfacade-gij-self-managed"
    page_type: "content"
    card_icon: "code"
    card_color: "purple"
    card_description: "IndexStatusResponse, the ScriptRunner API model that reports the status of a reindex"
    rank_math_description: "When a ScriptRunner script checks a reindex in Git Integration for Jira Data Center, IndexStatusResponse reports its progress, errors, and log messages."
---

* Package [com.bigbrassband.jira.git.rest.publicmodels](#)
*  *[Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)*  \> *com.bigbrassband.jira.git.rest.DefaultRestResponse* \> [IndexStatusResponse](#)


IndexStatusResponse contains the status of a reindex in Git Integration for Jira Data Center, including its completion percentage, error count, and log messages.


## Summary
#### Constructors
| Visibility | Signature |
| --- | --- |
| `public` | [IndexStatusResponse](#indexstatusresponse)() |
| `public` | [IndexStatusResponse](#indexstatusresponsestring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)* threadId) |

#### Methods
| Type and modifiers | Method signature |
| --- | --- |
| `public`  *[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)*  | [getCompletionPercentage](#getcompletionpercentage)() |
| `public` `long` | [getErrorsCount](#geterrorscount)() |
| `public`  *[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)* \<[ReindexLogEntry](/git-integration-for-jira-data-center/scriptrunner-javadoc-git-services-async-ReindexLogEntry-gij-self-managed)\> | [getMessages](#getmessages)() |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getThreadId](#getthreadid)() |
| `public` `boolean` | [isFinished](#isfinished)() |
| `public` `void` | [setCompletionPercentage](#setcompletionpercentagedouble)( *[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)*  completionPercentage) |
| `public` `void` | [setFinished](#setfinishedboolean)(`boolean` finished) |
| `public` `void` | [setMessages](#setmessageslist)( *[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)* \<[ReindexLogEntry](/git-integration-for-jira-data-center/scriptrunner-javadoc-git-services-async-ReindexLogEntry-gij-self-managed)\> messages) |
| `public` `void` | [setThreadId](#setthreadidstring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  threadId) |



# Constructors
## IndexStatusResponse()




## IndexStatusResponse(String)




# Methods
## getCompletionPercentage()
Returns the completion percentage.



## getErrorsCount()
Returns the number of errors appeared during the reindex.



## getMessages()



## getThreadId()
Reindex the thread id.



## isFinished()
Returns whether the reindex is finished (true) or not (false).



## setCompletionPercentage(Double)




## setFinished(boolean)




## setMessages(List\<ReindexLogEntry\>)




## setThreadId(String)





