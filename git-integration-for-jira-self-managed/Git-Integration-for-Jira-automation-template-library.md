---

title: Jira Automation Templates for Git Integration for Jira Data Center
description: "Get Jira Automation templates and use cases for Git commits, branches, and pull requests that work with Git Integration for Jira Data Center."
post_date: "2022-06-21 16:00:18"
post_excerpt: "Get Jira Automation templates and use cases for Git commits, branches, and pull requests that work with Git Integration for Jira Data Center."
product: Git Integration for Jira Data Center
feature: Jira Automation
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-05
llms_include: true
tags: [jira automation, automation templates, smart values, triggers, pull requests, commits]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "features-gij-self-managed"
    nav_label: "Template library"
    nav_order: 20
    nav_parent: "git-integration-plus-jira-automation-gij-self-managed"
    page_type: "content"
    card_icon: "robot"
    card_color: "purple"
    card_description: "Find Jira Automation templates and use cases for Git events such as commits, branches and pull requests, plus supported triggers"
    rank_math_description: "Get Jira Automation templates and use cases for Git commits, branches, and pull requests that work with Git Integration for Jira Data Center."
---

Automation templates for Git Integration for Jira Data Center give you Jira Automation rules for commits, branches, and pull requests, so you never need to start from scratch.

<div class="bbb-callout bbb--info">
    <div class="irow">
    <div class="ilogobox">
        <span class="logoimg"></span>
    </div>
    <div class="imsgbox">
        All of the templates from <a href='https://www.atlassian.com/software/jira/automation-template-library/bitbucket-github-gitlab' target='_blank'>Atlassian’s template library</a will work with Git Integration for Jira.
    </div>
    </div>
</div>
<br>

<img src='/wp-content/uploads/gij-git-platform-index.png' height=300 width=353 style='display:block;margin:25px auto;max-width: 100%' />

**With Git Integration for Jira you can integrate any Git repository with Jira. And better yet, you can make use of any of our handy automation templates, or use Atlassian’s!**

You can write your own templates using [Atlassian's no-code Jira automation engine](https://www.atlassian.com/software/jira/features/automation).

&nbsp;

## Available templates from Atlassian for Git Integration for Jira users:

Here are some templates from Atlassian you can use as a guide for some of the most common uses:

*   [When a commit is created, then transition the Jira issue](https://www.atlassian.com/software/jira/automation-template-library/rules#/rule/1357202).
    
*   [When a PR is created, add a comment to the Jira issue](https://www.atlassian.com/software/jira/automation-template-library/rules#/rule/1357211).
    
*   [When a commit is created then send Slack message based on assignee](https://www.atlassian.com/software/jira/automation-template-library/rules#/rule/1357149).
    

## And here’s some handy use cases for automation for Git Integration for Jira users:

*   Transition issue state when a commit arrives.
    
*   Transition issue state when pull/merge request is merged. For example: from `IN PROGRESS` to `DONE`.
    

### For more powerful conditions:

*   Use [Jira Automation Smart Values](https://support.atlassian.com/jira-software-cloud/docs/what-are-smart-values/) to extract data from your commits and branches to be used in an automation action such as;

    *   Take actions based on the name of a branch. For example:

        *   only transition branches that contain a specific keyword like “WIP” (Work In Progress).

        *   add a comment to an issue when a branch contains a certain keyword.

    *   Extract the pullRequest state (Open vs Merged vs Declined) from a Pull request, and use it in an [advanced compare condition](https://support.atlassian.com/jira-software-cloud/docs/automation-conditions/)

    *   Ensure the commit message contains things you’re looking for, like issue keys, etc.

    *   Verify that only certain repos trigger the automation

    *   See the full list of [available smart values](https://support.atlassian.com/jira-software-cloud/docs/smart-values-development/)

### Supported triggers:

We currently support the 5 highlighted triggers depicted below, and we will support all of these triggers in coming releases.

<img src='/wp-content/uploads/gij-jira-automation-supported-rules-triggers.jpg' style='display:block;margin:25px auto;max-width:100%;width:600px;height:auto;' />

<br>

## Setup:

[Git Integration + Jira Automation](/git-integration-for-jira-data-center/git-integration-plus-Jira-automation-gij-self-managed)

