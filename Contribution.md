We would like to encourage the community to collaborate, both by raising issues as well as enabling direct collaboration on code and specs.
In this chapter our preferred way of raising issues/questions, proposing changes and our code of conduct is described:

- [Request access](#request-access)
- [Ask questions](#ask-questions)
- [Raise issues](#raise-issues)
- [Propose changes](#propose-changes)
- [Code of conduct](https://github.com/OpenWealth/OpenWealth?tab=coc-ov-file#readme)

## Request access

If the standard github features of a public repository do not satisfy your collaboration needs please request access via the GitHub UI or reach out to us by mail:

[openwealth@synpulse.com](mailto:openwealth@synpulse.com)

## Ask questions

For the greatest benefit of the community we prefer all questions to be placed in the discussions section of this repository:

[Discussions](https://github.com/OpenWealth/OpenWealth/discussions)

where all threads and answers will be publically shared.

If you prefer to ask a question to a closed circle feal free to use our email contact:
[openwealth@synpulse.com](mailto:openwealth@synpulse.com)

## Raise issues

Raise an issue for change requests or if you have a question - you can directly create it from the code location:

<img width="600" alt="GitHubCreateIssue" src="https://github.com/user-attachments/assets/b4b34231-f6fa-4733-8653-6eaf0f76d88c" />

Or - How create links to code snippets:

https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-a-permanent-link-to-a-code-snippet 

Add some text and open the issue:

<img width="600" alt="GitHubIssueAddText" src="https://github.com/user-attachments/assets/5f228723-2cf4-4957-b78c-477fe62c436b" />

## Propose changes

For people who want to contribute and get write access to branches and pull requests get in contact with

[openwealth@synpulse.com](mailto:openwealth@synpulse.com)

Collaboration will be governed following the GitHub flow:

https://docs.github.com/en/get-started/quickstart/github-flow 

- Clone the repository
- Create a feature branch according to the naming conventions
- Commit your changes locally
- Push the branch to the Open Wealth repository
- Send a Pull-Request to the main branch and request a review

**_Create a branch for each isolated feature!_**

OpenWealth respects the guidelines published by SFTI:

**Specification Guidelines**
- [SFTI - Style Guide Common API](https://github.com/swissfintechinnovations/.github/wiki/Style-Guide-Common-APIs)
- [SFTI - Naming Conventions](https://github.com/swissfintechinnovations/.github/wiki/Naming-Conventions)
- [SFTI - API Responses and HTTP Response Codes](https://github.com/swissfintechinnovations/.github/wiki/API-Responses-and-HTTP-Response-Codes)
- [SFTI - API Versioning](https://github.com/swissfintechinnovations/.github/wiki/API-Versioning)

### Branch and commit naming conventions

- Use lower case phrasing with dash separation for branch names: ‘add-single-transaction-endpoint’
- Use category words like ‘Add', ‘Fix’, 'Change’ etc to start the branch
- Add unique issue IDs in the branch name if referencing an issue

In the case a branch is created in order to solve an issue follow the convention described in the following GitHub article:

https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-a-branch-for-an-issue 

For the branch description and commit summary and description use phrases with the following guidelines:

- Separate subject from body with a blank line
- Do not end the subject line with a period
- Capitalise the subject line and each paragraph
- Use the imperative mood in the subject line
- Wrap lines at 72 characters

Use the body to explain what and why you have done something. In most cases, you can leave out details about how a change has been made.

https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53 

### Linking a pull request to an issue 

Do not forget to link a pull request to an issue if the changes intend to address and fix an issue from the issue tracker. This can be done by simply using a Keyword followed by the issue number in the pull request description or commit message. Example:

<img width="600" alt="GitHubPRlinkIssue" src="https://github.com/user-attachments/assets/babde57c-69a6-44e0-9d08-1977d2fc7348" />

https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue 

When the pull request is successfully merged the issue will automatically be closed

### Reviewing and Merging

Before a merge of a Pull-Request is performed. The suggested changes need to properly reviewed and approved. If changes are requested for approval do this in the Pull-Request's conversation section. Updates of the Pull-Requests are typically requested from the author of the branch. They can easily be performed by committing the changes locally and pushing the commits to the same branch - the Pull-Request will automatically be updated. Alternatively another contributor can check out the branch and push back the changes.

Review governance to be defined here

### Merge procedure:

For a selected group of admins, we only allow the 'Squash and merge' operation to add the features into the main branch. Also edit the squashed commit message if desired. More info about merge strategies:

https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request 

After the merge delete the branch in the remote repo (this can be done in the github web gui directly after merge). Locally you need to delete branches manually.

If you are working on a feature and want to get in sync with the main branch simply execute the following command (with your feature branch checked out):

```bash
git rebase main
```

