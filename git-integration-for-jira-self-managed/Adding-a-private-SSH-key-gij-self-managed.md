---

title: Adding a private SSH key to Git Integration for Jira Data Center
description: "Add a private SSH key, with an optional passphrase, on the SSH keys page of the Git Integration for Jira configuration."
post_date: "2022-05-06 19:07:04"
post_excerpt: "Add a private SSH key, with an optional passphrase, on the SSH keys page of the Git Integration for Jira configuration."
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
tags: [ssh keys, private key, passphrase, openssh]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Adding a private SSH key"
    nav_order: 20
    nav_parent: "working-with-ssh-keys-gij-self-managed"
    page_type: "content"
    card_icon: "key"
    card_color: "blue"
    card_description: "Add a private SSH key, with an optional passphrase, on the SSH keys page of the Git Integration for Jira configuration"
    rank_math_description: "Add a private SSH key, with an optional passphrase, on the SSH keys page of the Git Integration for Jira configuration."
---

Add a private SSH key to Git Integration for Jira Data Center on the **SSH keys** page under Git ➜ **Manage repositories**, with the key's passphrase if it has one.

![Manage git integration for jira highlighting sidebar SSH keys menu item](/wp-content/uploads/gij-gitserver-add-ssh-keys.png)

> **Info:** <b style='background-color:#E2FCEF; padding:1px 5px; color:#006745; border-radius:3px; margin: 0 5px; font-size: small;'>VERSION 4.0+</b> OpenSSH is now fully supported.

1.  From your Jira dashboard menu, go to Git ➜ **Manage repositories**. On the sidebar under _Git Integration for Jira_, select **SSH keys**.

2.  Click **Add SSH key**. The following screen is displayed:

    ![](/wp-content/uploads/gij-add-ssh-key-input-screen-c.png)

    Utilize the following options for adding the new SSH key.

    *   **Key name**_ – Enter a meaningful name for this private SSH key as required.

    *   **Private key**_ – This is the actual private SSH key. Upload the private key file via **Choose File** or paste the generated private key into the provided box.

    *   **Passphrase**_ – _Optional._ Enter the passphrase that was assigned to this private key.

3.  Click **Add** to complete this setup.

&nbsp;
* * *

[**Prev:** Generating SSH keys](/git-integration-for-jira-data-center/generating-ssh-keys-gij-self-managed)

[**Next:** Adding a public SSH key](/git-integration-for-jira-data-center/adding-a-public-ssh-key-gij-self-managed)

&nbsp;

### More on Working with SSH keys

[Working with SSH keys (index)](/git-integration-for-jira-data-center/working-with-ssh-keys-gij-self-managed)

[Generating SSH keys](/git-integration-for-jira-data-center/generating-ssh-keys-gij-self-managed)

**Adding a private SSH key** (this page)

[Adding a public SSH Key](/git-integration-for-jira-data-center/adding-a-public-ssh-key-gij-self-managed)

[SSH keys configuration](/git-integration-for-jira-data-center/ssh-keys-configuration-gij-self-managed)

[Adding and associating SSH keys](/git-integration-for-jira-data-center/adding-and-associating-ssh-keys-gij-self-managed)

[Removing SSH keys](/git-integration-for-jira-data-center/removing-ssh-keys-gij-self-managed)

[Reconfigure Git repositories and SSH keys](/git-integration-for-jira-data-center/reconfigure-git-repositories-and-ssh-keys-gij-self-managed)


