---

title: Reconfigure Git repositories and SSH keys in Jira Data Center
description: "Reconfigure Git Integration for Jira Data Center repositories and SSH keys by removing old keys, restarting Jira, and reconnecting through the Connect wizard."
post_date: "2022-05-06 19:07:04"
post_excerpt: "Reconfigure Git Integration for Jira Data Center repositories and SSH keys by removing old keys, restarting Jira, and reconnecting through the Connect wizard."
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
tags: [ssh keys, reconfigure, private key, restart jira, connect wizard]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Reconfigure Git repositories and SSH keys"
    nav_order: 70
    nav_parent: "working-with-ssh-keys-gij-self-managed"
    page_type: "content"
    card_icon: "key"
    card_color: "blue"
    card_description: "Reconfigure repositories and SSH keys by removing old keys, restarting Jira and reconnecting with the private key through the Connect wizard"
    rank_math_description: "Reconfigure Git Integration for Jira Data Center repositories and SSH keys by removing old keys, restarting Jira, and reconnecting through the Connect wizard."
---

Perform the following steps to reconfigure repositories and SSH keys in Git Integration for Jira Data Center:

1.  Remove any old SSH keys configured with the Git Integration app via `<JiraHOSTNAME> /secure/ViewSshKeys.jspa` (_Git Integration for Jira sidebar_ ➜ SSH keys).

2.  Restart Jira.

3.  Get the private key file from your Jira server to your Windows workstation: `/home/jira/.ssh/id_rsa`

4.  [Open the Connect wizard](/git-integration-for-jira-data-center/using-the-connect-repository-wizard-gij-self-managed), use the repository location (git clone URL) and then upload the private key stated above.

For multiple repository configuration, see [Bulk change](/git-integration-for-jira-data-center/bulk-change-gij-self-managed).

&nbsp;
* * *

[**Prev:** Removing SSH keys](/git-integration-for-jira-data-center/removing-ssh-keys-gij-self-managed)

[**Next:** Git URL ports](/git-integration-for-jira-data-center/git-url-ports-gij-self-managed)

&nbsp;

### More on Working with SSH keys

[Working with SSH keys (index)](/git-integration-for-jira-data-center/working-with-ssh-keys-gij-self-managed)

[Generating SSH keys](/git-integration-for-jira-data-center/generating-ssh-keys-gij-self-managed)

[Adding a private SSH key](/git-integration-for-jira-data-center/adding-a-private-ssh-key-gij-self-managed)

[Adding a public SSH Key](/git-integration-for-jira-data-center/adding-a-public-ssh-key-gij-self-managed)

[SSH keys configuration](/git-integration-for-jira-data-center/ssh-keys-configuration-gij-self-managed)

[Adding and associating SSH keys](/git-integration-for-jira-data-center/adding-and-associating-ssh-keys-gij-self-managed)

[Removing SSH keys](/git-integration-for-jira-data-center/removing-ssh-keys-gij-self-managed)

**Reconfigure Git repositories and SSH keys** (this page)


