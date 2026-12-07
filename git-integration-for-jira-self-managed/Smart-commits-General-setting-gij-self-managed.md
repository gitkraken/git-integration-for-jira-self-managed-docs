---

title: Smart commits General setting in Git Integration for Jira Data Center
description: "Set the Max commit age in Git Integration for Jira Data Center General settings to stop smart commit processing for older commits."
post_date: "2022-05-06 19:07:04"
post_excerpt: "Set the Max commit age in Git Integration for Jira Data Center General settings to stop smart commit processing for older commits."
product: Git Integration for Jira Data Center
feature: Smart Commits
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-08
llms_include: true
tags: [smart commits, max commit age, general settings]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Smart commits General setting"
    nav_order: 60
    nav_parent: "smart-commits-gij-self-managed"
    page_type: "content"
    card_icon: "git-commit"
    card_color: "blue"
    card_description: "Set the Max commit age in General settings to limit which commits have their smart commit commands processed"
    rank_math_description: "Set the Max commit age in Git Integration for Jira Data Center General settings to stop smart commit processing for older commits."
---

The **Max commit age** setting in Git Integration for Jira Data Center General settings sets how old a commit can be, in days, and still have its smart commit commands processed.

<b style='background-color:#EAE5FE; padding:1px 5px; color:#412C92; border-radius:3px; margin: 0 5px; font-size: small;'>ADMINS</b>

Navigate to Git integration for Jira (sidebar) ➜ **General settings** to access this setting.

<img src='/wp-content/uploads/gij-smart-commits-gen-cfg-setting.png' style='display:block;margin:25px auto;max-width:100%' />

**Max commit age**  –  Set a limit (in days) for Smart commit processing. Commits older than the _Max commit age_ can be associated to the Jira issue but any Smart commit commands will not be processed. This protects against cases where old commits are merged into a new repository.

&nbsp;

[**Prev:** Smart commits helper](/git-integration-for-jira-data-center/smart-commits-helper-gij-self-managed)

[**Next:** Scripting (Jira git workflow hooks)](/git-integration-for-jira-data-center/Scripting-(Jira-git-workflow-hooks)-gij-self-managed)


