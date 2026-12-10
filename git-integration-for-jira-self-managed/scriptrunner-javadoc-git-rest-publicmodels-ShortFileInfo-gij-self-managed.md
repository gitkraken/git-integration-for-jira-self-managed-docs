---

title: ScriptRunner - Javadocs - Class Commit.ShortFileInfo
description: "Read the changed files of a commit in Git Integration for Jira Data Center ScriptRunner scripts with Commit.ShortFileInfo, including lines added and deleted."
post_date: "2022-07-11 07:51:04"
post_excerpt: "Read the changed files of a commit in Git Integration for Jira Data Center ScriptRunner scripts with Commit.ShortFileInfo, including lines added and deleted."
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
tags: [scriptrunner, javadoc, api, shortfileinfo, commit, file changes]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Class Commit.ShortFileInfo"
    nav_order: 60
    nav_parent: "scriptrunner-javadoc-git-services-gijfacade-gij-self-managed"
    page_type: "content"
    card_icon: "code"
    card_color: "purple"
    card_description: "Commit.ShortFileInfo, the ScriptRunner API model for the file changes in a commit"
    rank_math_description: "Read the changed files of a commit in Git Integration for Jira Data Center ScriptRunner scripts with Commit.ShortFileInfo, including lines added and deleted."
---

* Package [com.bigbrassband.jira.git.rest.publicmodels](#)
*  *[Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)*  \> [ShortFileInfo](#) (this page)

ShortFileInfo describes how a Git commit changed one file in the Git Integration for Jira Data Center ScriptRunner API, with the file path and the lines added, changed, and deleted.


## Summary
#### Constructors
| Visibility | Signature |
| --- | --- |
| `public` | [ShortFileInfo](#shortfileinfofileinfo)(*com.bigbrassband.jira.git.services.issuetabpanels.summary.bean.FileInfo* fileInfo) |

#### Methods
| Type and modifiers | Method signature |
| --- | --- |
| `public`  *[Long](https://docs.oracle.com/javase/8/docs/api/java/lang/Long.html)*  | [getLinesAdded](#getlinesadded)() |
| `public`  *[Long](https://docs.oracle.com/javase/8/docs/api/java/lang/Long.html)*  | [getLinesChanged](#getlineschanged)() |
| `public`  *[Long](https://docs.oracle.com/javase/8/docs/api/java/lang/Long.html)*  | [getLinesDeleted](#getlinesdeleted)() |
| `public`  *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  | [getPath](#getpath)() |
| `public` `boolean` | [isAdded](#isadded)() |
| `public` `boolean` | [isDeleted](#isdeleted)() |
| `public` `void` | [setAdded](#setaddedboolean)(`boolean` added) |
| `public` `void` | [setDeleted](#setdeletedboolean)(`boolean` deleted) |
| `public` `void` | [setLinesAdded](#setlinesaddedlong)( *[Long](https://docs.oracle.com/javase/8/docs/api/java/lang/Long.html)*  linesAdded) |
| `public` `void` | [setLinesChanged](#setlineschangedlong)( *[Long](https://docs.oracle.com/javase/8/docs/api/java/lang/Long.html)*  linesChanged) |
| `public` `void` | [setLinesDeleted](#setlinesdeletedlong)( *[Long](https://docs.oracle.com/javase/8/docs/api/java/lang/Long.html)*  linesDeleted) |
| `public` `void` | [setPath](#setpathstring)( *[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)*  path) |



# Constructors
## ShortFileInfo(FileInfo)





# Methods
## getLinesAdded()
Returns the number of lines added to the file in the git commit.



## getLinesChanged()
Returns the number of lines changed in the file in the git commit.



## getLinesDeleted()
Returns the number of lines deleted from the file in the git commit.



## getPath()
Returns the file path.



## isAdded()
Returns whether the file was added in the git commit.



## isDeleted()
Returns whether the file was deleted in the git commit.



## setAdded(boolean)




## setDeleted(boolean)




## setLinesAdded(Long)




## setLinesChanged(Long)




## setLinesDeleted(Long)




## setPath(String)





