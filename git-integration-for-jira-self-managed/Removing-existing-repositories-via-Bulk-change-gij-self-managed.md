---

title: Removing existing repositories from Jira Data Center via Bulk change
description: "To remove multiple repositories from Git Integration for Jira Data Center at once, mark them for deletion in the Bulk change TSV file and import it."
post_date: "2022-05-06 17:57:56"
post_excerpt: "To remove multiple repositories from Git Integration for Jira Data Center at once, mark them for deletion in the Bulk change TSV file and import it."
product: Git Integration for Jira Data Center
feature: Bulk Change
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
tags: [bulk change, remove repositories, delete, tsv, import configuration]
taxonomy:
    category: git-integration-for-jira-data-center

custom_fields:
    nav_category: "documentation-gij-self-managed"
    nav_label: "Removing existing repositories via Bulk change"
    nav_order: 60
    nav_parent: "bulk-change-gij-self-managed"
    page_type: "content"
    card_icon: "table-import"
    card_color: "blue"
    card_description: "Remove multiple repositories at once by marking them for deletion in the Bulk change TSV file and importing it"
    rank_math_description: "To remove multiple repositories from Git Integration for Jira Data Center at once, mark them for deletion in the Bulk change TSV file and import it."
---

To delete multiple repositories from the Git Integration for Jira app git repository/integration configuration:

1.  Open the existing .tsv file that you want to use for this process. See the [previous article](/git-integration-for-jira-data-center/editing-existing-repository-settings-in-the-tsv-file-gij-self-managed) for more information.

2.  Under the **delete** column, enter "_delete_" for each repository that you want to remove.

3.  Save this file and upload it via menu Git ➜ Manage repositories ➜ Bulk Change ➜ **Import Configuration**.

![](/wp-content/uploads/gij-gitserver-gitcfg-bulk-change-menu-import.png)

&nbsp;
* * *

[**Prev:** Editing existing repository settings in the TSV File](/git-integration-for-jira-data-center/editing-existing-repository-settings-in-the-TSV-file-gij-self-managed)

[**Next:** Commit email notifications](/git-integration-for-jira-data-center/commit-email-notifications-gij-self-managed)

&nbsp;

### More related articles on Bulk change

[Exporting repository configuration via Bulk change](/git-integration-for-jira-data-center/exporting-repository-configuration-via-bulk-change-gij-self-managed)

[Requirement for secured import](/git-integration-for-jira-data-center/requirement-for-secured-import-gij-self-managed)

[Import existing repositories via Bulk change](/git-integration-for-jira-data-center/import-existing-repositories-via-bulk-change-gij-self-managed)

[Import new repositories via Bulk change](/git-integration-for-jira-data-center/import-new-repositories-via-bulk-change-gij-self-managed)

[Editing existing repository settings in the TSV File](/git-integration-for-jira-data-center/editing-existing-repository-settings-in-the-TSV-file-gij-self-managed)

**Removing existing repositories via Bulk change** (this page)

[Bulk change (index)](/git-integration-for-jira-data-center/bulk-change-gij-self-managed)

