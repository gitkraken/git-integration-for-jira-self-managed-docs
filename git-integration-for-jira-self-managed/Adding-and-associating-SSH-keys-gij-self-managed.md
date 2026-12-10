---

title: Adding and associating SSH keys in Jira Data Center
description: "An associated SSH key in Git Integration for Jira Data Center is used only by the repositories you select, and one key can serve several repositories."
post_date: "2022-05-06 19:07:04"
post_excerpt: "An associated SSH key in Git Integration for Jira Data Center is used only by the repositories you select, and one key can serve several repositories."
product: Git Integration for Jira Data Center
feature: SSH Keys
content_type: how-to
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [ssh keys, associations, multiple repositories, existing key, authorized_keys]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Adding and associating SSH keys"
    nav_order: 50
    nav_parent: "working-with-ssh-keys-gij-self-managed"
    page_type: "content"
    card_icon: "key"
    card_color: "blue"
    card_description: "Associate an SSH key with specific repositories, reuse one key across several repositories, and set keys up for custom git servers"
    rank_math_description: "An associated SSH key in Git Integration for Jira Data Center is used only by the repositories you select, and one key can serve several repositories."
---

<div class='embed-container embed-container--16-10'>
    <iframe width='709' height='443' src='https://fast.wistia.com/embed/iframe/0a1exzdgpc?videoFoam=true' frameborder='0' allowfullscreen ></iframe>
</div>

<div align='center' style='margin-top:10px'>
    <i>Right click <a href='https://gitkraken.wistia.com/medias/0a1exzdgpc'><b>here</b></a> to open this video in a new browser tab for more viewing options.</i>
</div>

&nbsp;

Limit the usage of an SSH key in Git Integration for Jira Data Center by associating it with selected repositories. Strictly map SSH keys to repositories via SSH Actions menu.

1.  On the SSH Keys page, click ![](/wp-content/uploads/actions-icon.png) Actions ➜ **Associations** for the selected SSH key.

2.  The following screen is displayed:

    ![](/wp-content/uploads/gij-gitserver-assoc-ssh-keys-c.png)

    Mark the required repository or repositories to associate the SSH key.

4.  Clicking the **Select All** text label marks all repositories that will be associated to this SSH key.

5.  Clicking the **Select None** text label deselects all repositories.

6.  Click **Save** to save the settings.

> **Info:** If an SSH key is strictly associated with some repository, that SSH key is an associated key.

&nbsp;

### Associating SSH keys for multiple repositories

If you have multiple repositories that uses the same SSH key, configure them via Git Integration app by doing the following steps:

1.  Configure a repository that requires an SSH key via [Using the Connect Repository wizard](/git-integration-for-jira-data-center/using-the-connect-repository-wizard-gij-self-managed).

2.  Associate that SSH key with the currently configured repository via Manage git repositories ➜ **SSH keys** (sidebar).

3.  Add another repository that requires the same SSH key. You will be presented with the following screen:

    ![](/wp-content/uploads/gij-connect-ssh-gitlab-repo-c.png)

4.  Select the SSH key that you have associated to the previously added repository from the **Existing key** list.

5.  Click **Next** to continue. Complete the wizard and add another repository as desired.


For third-party products or services (such as GitHub, GitLab, Bitbucket, etc.), register the PUBLIC KEY for target repository or in profile settings of your git account.

&nbsp;

### Associating SSH for custom git servers

For custom git hosting servers, ask your administrator to check that the target keypair's PUBLIC KEY is added into the `authorized_keys` file of the git server.

For more information, see the following article <a href='https://git-scm.com/book/it/v2/Git-on-the-Server-Setting-Up-the-Server' target='_blank'><b>Setting up Git on the Server</b></a>.

&nbsp;
* * *

[**Prev:** SSH keys configuration](/git-integration-for-jira-data-center/ssh-keys-configuration-gij-self-managed)

[**Next:** Removing SSH keys](/git-integration-for-jira-data-center/removing-ssh-keys-gij-self-managed)

&nbsp;

### More on Working with SSH keys

[Working with SSH keys (index)](/git-integration-for-jira-data-center/working-with-ssh-keys-gij-self-managed)

[Generating SSH keys](/git-integration-for-jira-data-center/generating-ssh-keys-gij-self-managed)

[Adding a private SSH key](/git-integration-for-jira-data-center/adding-a-private-ssh-key-gij-self-managed)

[Adding a public SSH Key](/git-integration-for-jira-data-center/adding-a-public-ssh-key-gij-self-managed)

[SSH keys configuration](/git-integration-for-jira-data-center/ssh-keys-configuration-gij-self-managed)

**Adding and associating SSH keys** (this page)

[Removing SSH keys](/git-integration-for-jira-data-center/removing-ssh-keys-gij-self-managed)

[Reconfigure Git repositories and SSH keys](/git-integration-for-jira-data-center/reconfigure-git-repositories-and-ssh-keys-gij-self-managed)

