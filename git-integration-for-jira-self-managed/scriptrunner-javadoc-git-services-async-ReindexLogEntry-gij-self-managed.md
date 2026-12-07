---

title: ScriptRunner - Javadocs - Class ReindexLogEntry
description: "Read a reindex log message, its Unix time, error flag, and stack trace from ReindexLogEntry in Git Integration for Jira Data Center ScriptRunner scripts."
post_date: "2022-07-14 19:16:27"
post_excerpt: "Read a reindex log message, its Unix time, error flag, and stack trace from ReindexLogEntry in Git Integration for Jira Data Center ScriptRunner scripts."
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
tags: [scriptrunner, javadoc, api, reindexlogentry, reindex, indexing logs]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Class ReindexLogEntry"
    nav_order: 90
    nav_parent: "scriptrunner-javadoc-git-services-gijfacade-gij-self-managed"
    page_type: "content"
    card_icon: "code"
    card_color: "purple"
    card_description: "ReindexLogEntry, the ScriptRunner API model for a reindex log message"
    rank_math_description: "Read a reindex log message, its Unix time, error flag, and stack trace from ReindexLogEntry in Git Integration for Jira Data Center ScriptRunner scripts."
---

* Package [com.bigbrassband.jira.git.services.async](#)
*  *[Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)*  \> [ReindexLogEntry](#) (this page)

ReindexLogEntry contains a reindex log message from Git Integration for Jira Data Center, with its time, error flag, and details.


## Summary
#### Constructors
| Visibility | Signature |
| --- | --- |
| `public` | [ReindexLogEntry](#reindexlogentry)() |
| `public` | [ReindexLogEntry](#reindexlogentrystring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  message) |
| `public` | [ReindexLogEntry](#reindexlogentrystring-boolean)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  errorMessage, `boolean` isError) |
| `public` | [ReindexLogEntry](#reindexlogentrystring-throwable)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  errorMsg,  *[Throwable](https://docs.oracle.com/javase/8/docs/api/java/lang/Throwable.html)*  ex) |
| `public` | [ReindexLogEntry](#reindexlogentrylong-boolean-string-string)(`long` time, `boolean` error,  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  message,  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  details) |

#### Methods
| Type and modifiers | Method signature |
| --- | --- |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getDetails](#getdetails)() |
| `public` `long` | [getInsertionTime](#getinsertiontime)() |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getMessage](#getmessage)() |
| `public` `boolean` | [isError](#iserror)() |
| `public` `void` | [setDetails](#setdetailsstring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  details) |
| `public` `void` | [setError](#seterrorboolean)(`boolean` error) |
| `public` `void` | [setInsertionTime](#setinsertiontimelong)(`long` insertionTime) |
| `public` `void` | [setMessage](#setmessagestring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  message) |



# Constructors
## ReindexLogEntry()




## ReindexLogEntry(String)




## ReindexLogEntry(String, boolean)




## ReindexLogEntry(String, Throwable)




## ReindexLogEntry(long, boolean, String, String)





# Methods
## getDetails()
If an exception was thrown then the details contain the exception stacktrace.



## getInsertionTime()
Unix time of the message measured in milliseconds.



## getMessage()
Returns the message.



## isError()
Returns whether the message is an error message.



## setDetails(String)




## setError(boolean)




## setInsertionTime(long)




## setMessage(String)





