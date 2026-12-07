---

title: Reindex and cache FAQ for Jira Data Center
description: "Find out what a reindex does in Git Integration for Jira Data Center, how to trigger one sooner, and how to rebuild the indexes or clear the app cache."
post_date: "2022-06-12 09:34:08"
post_excerpt: "Find out what a reindex does in Git Integration for Jira Data Center, how to trigger one sooner, and how to rebuild the indexes or clear the app cache."
product: Git Integration for Jira Data Center
feature: Indexing (Reindex)
content_type: faq
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2024-06
llms_include: true
tags: [reindex, cache, indexes, webhooks, scheduled jobs, git notes]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "frequently-asked-questions-gij-self-managed"
    nav_label: "Reindex and cache FAQ"
    nav_order: 110
    nav_parent: "frequently-asked-questions-gij-self-managed"
    page_type: "content"
    card_icon: "refresh"
    card_color: "purple"
    card_description: "Answers to questions about what reindexing does, controlling and triggering reindex, rebuilding plugin indexes and clearing the app cache manually"
    rank_math_description: "Find out what a reindex does in Git Integration for Jira Data Center, how to trigger one sooner, and how to rebuild the indexes or clear the app cache."
---

A reindex in Git Integration for Jira Data Center updates the local repository from the remote and updates the local indexes that hold information about every commit. Synchronization runs as a background job, GitRevisionIndexerJob, so new commits appear after its next run, and webhooks or the Reindex API can start a reindex sooner.

Feel free to contact our support team ([gijsupport@gitkraken.com](mailto:gijsupport@gitkraken.com?subject=Reindex%20issues%20-)) or visit our [support portal](https://help.gitkraken.com/git-integration-for-jira-data-center/gij-self-hosted-contact-support/) if you do not see what you're looking for.

- [What does re-index do?](#what-does-re-index-do)
- [Is there any way to control the reindex?](#is-there-any-way-to-control-the-reindex)
- [Commits are not showing right away. Can they show up faster?](#commits-are-not-showing-right-away-can-they-show-up-faster)
- [How do I completely rebuild plugin indexes?](#how-do-i-completely-rebuild-plugin-indexes)
- [How do I clear the Git Integration for Jira app cache manually?](#how-do-i-clear-the-git-integration-for-jira-app-cache-manually)
- [Is it possible to track the specified branches when reindexing?](#is-it-possible-to-track-the-specified-branches-when-reindexing)
- [Is there a URL I can call to trigger fetch and re-index? Would be nice to add as service hook to GitHub or Gitlab](#is-there-a-url-i-can-call-to-trigger-fetch-and-re-index-would-be-nice-to-add-as-service-hook-to-github-or-gitlab)
- [The git notes are still not visible in Jira. What should I do?](#the-git-notes-are-still-not-visible-in-jira-what-should-i-do)

&nbsp;
* * *
&nbsp;

#### What does re-index do?

Re-index does 2 operations:

*   Updates local repo from remote

*   Updates local indexes which contain info about every commit

&nbsp;

#### Is there any way to control the reindex?

In terms of kicking off the indexing based on an event, you have two options:

*   [Reindex API](/git-integration-for-jira-data-center/reindex-api-gij-self-managed)

*   [Webhooks overview](/git-integration-for-jira-data-center/Webhooks-gij-self-managed)

*   [Integration webhooks documentation](/git-integration-for-jira-data-center/Integration-webhooks-gij-self-managed)

What other users have done is set a high interval and then configure one of those options.

&nbsp;

#### Commits are not showing right away. Can they show up faster?

Commits won't appear immediately since synchronization is implemented as background job _(GitRevisionIndexerJob)_. You can reduce the job delay down to 1 minute to schedule updates more often.

Navigate to the **General settings** of the Git Integration for Jira app.

Scroll down to the **Scheduled jobs** section and set the **Repository indexing** value or leave it as is (recommended).

![](/wp-cotnent/uploads/gij-gitserver-gencfg-sched-jobs-repo-idx-sel.png)

For near-instantaneous display of commits in your Jira issues, we recommend to [configure webhooks](/git-integration-for-jira-data-center/Integration-webhooks-gij-self-managed).

&nbsp;

#### How do I completely rebuild plugin indexes?

If you think that the Git indexes are corrupt and needed to be completely rebuilt, please do the following:

1.  Disable the Git Integration for Jira app (_Jira administration_ ➜ _Manage apps_).

2.  Remove the following folders:

    `{JIRA_HOME}/cache/indexes/plugins/jira-git-files`
    `{JIRA_HOME}/cache/indexes/plugins/jira-git-revisions`

3.  Enable Git Integration for Jira app.

On the next startup, the app will create the above folders again.

> **Warning:** If you have large Git repositories, please do this after prime time.

&nbsp;

#### How do I clear the Git Integration for Jira app cache manually?

If you think that the Git caches are corrupt and needed to be removed, please do the following:

1.  Disable the Git Integration for Jira app (_Jira administration_ ➜ _Manage apps_).

2.  Go to `<jira_home>`.

3.  Delete the index:

    **Example:** `rm -rf <jira_home>/caches/indexes/plugins/jira-git-*`

4.  Delete the cache:

    **Example:** `rm <jira_home>/data/git-plugin/indexed-revisions-info-cache`

5.  Enable the Git Integration for Jira app.

6.  Reindex all integration repositories by performing the next two steps.

7.  Go to Jira administration ➜ **Applications**. On the sidebar under _Git Integration for Jira_, click **Git Repositories**.

8.  Click **Reindex All**.

> **Info:** <b>The above solution also applies to:</b><br>
> Commit information that are not shown for commits having issue key(s) in its message that were already indexed.

&nbsp;

#### Is it possible to track the specified branches when reindexing?

No. The Git Integration for Jira app is designed to do a full index.

&nbsp;

#### Is there a URL I can call to trigger fetch and re-index? Would be nice to add as service hook to GitHub or Gitlab.

Yes  –  use the following url:

```powershell
\<JIRA\_BASE\_URL\>/git/webhook/reindex/\<SECRET_KEY\>
```

... where `\<JIRA\_BASE\_URL\>` is your domain host and `\<SECRET|_KEY\>` is your webhook secret key. The secret key can be found in your GIJ Webhooks page.

> **Info:** The reindex process won't start if reindex is already running.

#### The git notes are still not visible in Jira. What should I do?

Perform a **Reset** + **Reindex** of the selected repository via Git Repositories of the GIJ app. If the issue still persist, see article, [How do I clear the Git Integration app for Jira cache manually?](#how-do-i-clear-the-git-integration-for-jira-app-cache-manually)

