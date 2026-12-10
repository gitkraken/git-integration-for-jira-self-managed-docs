---

title: Generating SSH keys for Git Integration for Jira Data Center
description: "Find each git host's guide to generating SSH keys for Git Integration for Jira Data Center, including GitHub, GitLab, Bitbucket, Gerrit, and Azure DevOps."
post_date: "2022-05-06 19:07:04"
post_excerpt: "Find each git host's guide to generating SSH keys for Git Integration for Jira Data Center, including GitHub, GitLab, Bitbucket, Gerrit, and Azure DevOps."
product: Git Integration for Jira Data Center
feature: SSH Keys
content_type: reference
audience: admin
plan_required: [all]
deployment: Jira Data Center
git_hosts: [beanstalk, bitbucket, gerrit, gitblit, github, gitlab, gitlab-self-managed, gitolite, azure-devops, azure-devops-server]
role_required: [all]
version_required: all
status: GA
last_verified: 2023-06
llms_include: true
tags: [ssh keys, generate ssh key, rsa, git hosts, external guides]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Generating SSH keys"
    nav_order: 10
    nav_parent: "working-with-ssh-keys-gij-self-managed"
    page_type: "content"
    card_icon: "key"
    card_color: "blue"
    card_description: "Find guides for generating and configuring SSH keys on Beanstalk, Bitbucket, Gerrit, GitBlit, GitHub, GitLab, Gitolite and Azure DevOps"
    git_hosts: ["beanstalk", "bitbucket", "gerrit", "gitblit", "github", "gitlab", "gitlab-self-managed", "gitolite", "azure-devops", "azure-devops-server"]
    rank_math_description: "Find each git host's guide to generating SSH keys for Git Integration for Jira Data Center, including GitHub, GitLab, Bitbucket, Gerrit, and Azure DevOps."
---

To connect git repositories to Git Integration for Jira Data Center over SSH, generate and configure SSH keys with your git host's own guides:

### Beanstalk

*   For MacOS, see [Working with Git on MacOS](http://guides.beanstalkapp.com/version-control/git-on-mac.html).

*   For Windows, see [Working with Git on Windows](http://guides.beanstalkapp.com/version-control/git-on-windows.html).

*   For Linux, see [Working with Git on Linux](http://guides.beanstalkapp.com/version-control/git-on-linux.html).

### Bitbucket

*   For MacOS/Linux, see [Setting up SSH for Git on MacOS/Linux](https://support.atlassian.com/bitbucket-cloud/docs/set-up-an-ssh-key/#Set-up-SSH-on-macOS-Linux).

*   For Windows, see [Set up SSH for Git on Windows](https://support.atlassian.com/bitbucket-cloud/docs/set-up-an-ssh-key/).

### Gerrit

> **Info:** The Git Integration for Jira app supports Gerrit web linking.

*   For information about Gerrit software, see [Gerrit Software Wiki](http://en.wikipedia.org/wiki/Gerrit_(software)) and [Gerrit at Code Review](https://code.google.com/p/gerrit/).

*   For general reference and installation, see [Gerrit documentation](https://gerrit-review.googlesource.com/Documentation/). [Ubuntu installation](https://gerrit-review.googlesource.com/Documentation/linux-quickstart.html) and fixing [registration error](https://code.google.com/p/gerrit/issues/detail?id=1549).

*   For information on SSH on Gerrit, see [SSH and Gerrit](https://gerrit-documentation.storage.googleapis.com/Documentation/2.11/user-upload.html#_ssh).

*   For details on User Change-IDs, see [Change-IDs in Gerrit](https://git.eclipse.org/r/Documentation/user-changeid.html).

### GitBlit

*   For information about Gitblit, see [GitBlit official website](http://gitblit.github.io/gitblit/).

*   For general reference and installation, see [GitBlit Configuration](http://gitblit.com/administration.html), [Using HTTP/HTTPS Transport](http://gitblit.com/setup_transport_http.html) and [Built-in Authentication](http://gitblit.com/setup_authentication.html).

*   For information on SSH on GitBlit, see [GitBlit: Using the SSH Transport](http://gitblit.com/setup_transport_ssh.html).

*   For GitBlit related FAQ, see [GitBlit Frequently Asked Questions](http://gitblit.com/faq.html).

### GitHub

> **Tip:** <a href='https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys' target='_blank'>Check for existing SSH keys</a> before you proceed to generate new keys.

See GitHub supported platforms for generating SSH keys by following [this article](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

### GitLab

*   See reference, [Installing Git for MacOS/Windows/Linux](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

*   For creating SSH keys, see [Generating SSH Public Key](https://docs.gitlab.com/ce/ssh/README.html). Also see the video demonstration [here](https://about.gitlab.com/blog/2014/03/04/add-ssh-key-screencast/).

### GitLab CE/EE

Follow the GitLab references for GitLab CE/EE. Then verify that your GitLab server should have the following SSH settings:

![](/wp-content/uploads/gij-gitlab-server-ssh-settings-c.png)

*   Enabled Git access protocols -- **Both SSH and HTTP(s)**

*   RSA SSH keys -- **Are allowed**

Other SSH key formats may be supported by Git Integration for Jira app, but prefer to use RSA format for your SSH git connections.

### Git-scm

*   See reference, [Installing Git for MacOS/Windows/Linux](https://git-scm.com/book/en/Getting-Started-Installing-Git).

*   For creating SSH keys, see [Connecting to GitHub with SSH](https://help.github.com/en/articles/connecting-to-github-with-ssh).

### Gitolite

*   For full reference and installation, see [All About Gitolite](https://gitolite.com/gitolite/index.html).

*   For information on SSH on Gitolite, see [SSH and Gitolite](https://gitolite.com/gitolite/ssh.html).

*   For details on user key management, see [Managing User Keys in Gitolite](https://gitolite.com/gitolite/contrib/ukm.html).

### VSTS \| TFS \| Azure DevOps/Azure Repos

> **Info:** The SSH support starts with TFS 2013 and later versions.

*   For information about TFS/Azure DevOps Server, see [MS Team Foundation Server](https://azure.microsoft.com/en-us/services/devops/server/).

*   For general reference and terms, see [Git Experience Futures](https://devblogs.microsoft.com/devops/git-experience-futures/).

> **Note:** Users can use HTTPS or SSH to securely connect to git repositories. HTTPS connections will require the user's login credentials, while SSH connections will require SSH keys.

&nbsp;
* * *

[**Prev:** Working with SSH keys (index)](/git-integration-for-jira-data-center/working-with-ssh-keys-gij-self-managed)

[**Next:** Adding a private SSH key](/git-integration-for-jira-data-center/adding-a-private-ssh-key-gij-self-managed)

&nbsp;

### More on Working with SSH keys

[Working with SSH keys (index)](/git-integration-for-jira-data-center/working-with-ssh-keys-gij-self-managed)

**Generating SSH keys** (this page)

[Adding a private SSH key](/git-integration-for-jira-data-center/adding-a-private-ssh-key-gij-self-managed)

[Adding a public SSH Key](/git-integration-for-jira-data-center/adding-a-public-ssh-key-gij-self-managed)

[SSH keys configuration](/git-integration-for-jira-data-center/ssh-keys-configuration-gij-self-managed)

[Adding and associating SSH keys](/git-integration-for-jira-data-center/adding-and-associating-ssh-keys-gij-self-managed)

[Removing SSH keys](/git-integration-for-jira-data-center/removing-ssh-keys-gij-self-managed)

[Reconfigure Git repositories and SSH keys](/git-integration-for-jira-data-center/reconfigure-git-repositories-and-ssh-keys-gij-self-managed)


