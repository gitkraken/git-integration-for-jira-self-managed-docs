---

title: SSH keys configuration in Git Integration for Jira Data Center
description: "Manage the private SSH keys used by Git Integration for Jira and read the SSH Keys list columns, associations and operations."
post_date: "2022-05-06 19:07:04"
post_excerpt: "Manage the private SSH keys used by Git Integration for Jira and read the SSH Keys list columns, associations and operations."
product: Git Integration for Jira Data Center
feature: SSH Keys
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [generic]
role_required: [Jira Administrator]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [ssh keys, private key, associations, passphrase, filesystem keys]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "SSH keys configuration"
    nav_order: 40
    nav_parent: "working-with-ssh-keys-gij-self-managed"
    page_type: "content"
    card_icon: "key"
    card_color: "blue"
    card_description: "Manage the private SSH keys used by Git Integration for Jira and read the SSH Keys list columns, associations and operations"
    rank_math_description: "Manage the private SSH keys used by Git Integration for Jira and read the SSH Keys list columns, associations and operations."
---

Manage and associate SSH keys to connected git repositories via the **SSH Keys** page in the Git Integration for Jira Data Center repository configuration.

![](/wp-content/uploads/gij-add-ssh-and-associate-keys.png)

The list of added private SSH keys is accessible on this page. Both types of SSH keys are displayed in this list. Legacy filesystem-based keys contain directory path in the _**Private key**_ column.

Refer to the following table for list column information:

| Column | Description |
| :--- | :--- |
| _**Name**_ | The name of the private SSH key will appear here. |
| _**Private key**_ | This is the private SSH key in hex mode. |
| _**Passphrase**_ | A lock icon is displayed if the SSH key pair has a passphrase. |
| _**Associations**_ | Lists the repositories that are associated with this SSH key. |
| _**Last Used By**_ | Lists the repositories that are using this SSH key. |
| _**Operations**_ | Click the icon to perform **Delete** or **Associations** functions. |

> **Note:** You cannot delete filesystem-based keys by using the Git Integration app configuration.

> **Info:** The SSH keys are also automatically added to this list when adding new repositories that require SSH keys.

&nbsp;
* * *

[**Prev:** Adding a public SSH key](/git-integration-for-jira-data-center/adding-a-public-ssh-key-gij-self-managed)

[**Next:** Adding and associating SSH keys](/git-integration-for-jira-data-center/adding-and-associating-ssh-keys-gij-self-managed)

&nbsp;

### More on Working with SSH keys

[Working with SSH keys (index)](/git-integration-for-jira-data-center/working-with-ssh-keys-gij-self-managed)

[Generating SSH keys](/git-integration-for-jira-data-center/generating-ssh-keys-gij-self-managed)

[Adding a private SSH key](/git-integration-for-jira-data-center/adding-a-private-ssh-key-gij-self-managed)

[Adding a public SSH Key](/git-integration-for-jira-data-center/adding-a-public-ssh-key-gij-self-managed)

**SSH keys configuration** (this page)

[Adding and associating SSH keys](/git-integration-for-jira-data-center/adding-and-associating-ssh-keys-gij-self-managed)

[Removing SSH keys](/git-integration-for-jira-data-center/removing-ssh-keys-gij-self-managed)

[Reconfigure Git repositories and SSH keys](/git-integration-for-jira-data-center/reconfigure-git-repositories-and-ssh-keys-gij-self-managed)




