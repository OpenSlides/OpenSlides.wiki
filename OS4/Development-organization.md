The project management board: https://github.com/orgs/OpenSlides/projects/1

## Backlog and To Do
In the *Backlog* column all new issues are inserted, that do not require a fix/implementation in the near future. If an issue is urgent (blocker/high), it can be added directly to *To Do* with the correct labels set.

In *To do* are tasks that are focused and must be done before falling back to the backlog. If an issue has the `high` or `blocker` label, it is prioritized.

Assign an issue to yourself if you are going to work on this. If you do not find an issue in *To do*, you can look in the backlog and move the issue into *To Do*.

In our regular meeting we will put new issues into the *To do* column and prioritize them with the *high* label.

## New issues

New issues must be labeled with `bug` or `feature` if it is one of these kinds. If non of `{bug, feature}` is assigned, the meaning is a general *enhancement*, but we do not set extra labels for this.

Do not forget to set the project to *OpenSlides 4*, so the github automation puts this issue on the board. For issues created in OpenSlides/OpenSlides: Also set the *OpenSlides 4* label! This allow us for efficient separation of OpenSlides 3 issues in the main repo.

If this issue blocks your work, set the `blocker` label and maybe inform the person who can resolve it directly.

## Meaning of assignments in Backlog and To do

Formerly, we used assignments as both a "reservation" and an indication that someone is working on the issue. The "reservation" results in many issues be assigned (even in the backlog!) that no one is actively working on.

Now, we use the assignment only to indicate, who is currently **working** on an issue or who is **required** to do some action.

The required case is meant to be in combination with a `needs *` label. For example, if there is an issue where discussion or info is needed, the person who can resolve it can be assigned.

As a result only issues in the *Backlog* can have an assignee if some action is needed. It is not possible to have an assignee in the *Backlog*, if he/she is working on it (it must be in *To Do*). This enables searching for issues one could do since only issues in *To Do* are assigned, someone is working on or action is required. Unassigned issues can be taken for work. Additionally one has a good overview who is working on which issue.

## Workflow for resolving an issue

Assign yourself to the issue and when creating a PR for this issue [link the PR to the issue](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue). Add the PR to the project, so it will automatically be put into the *Work in progress* column. **The issue remains in To Do**. Note that the issue has a `1 linked pull request` entry. There is no need to move both the issue and PR through review steps.

If your work is done, move the PR into *Review in progress* and assign someone to review your changes. The reviewer either accepts and moves it to *Reviewer approved*, so you can merge it. If the changes were not approved, the reviewer moves it back to *Work in progress*.

Issues are not allowed to be in one of these three columns. This allows for the usage of the GitHub automation on pull requests.

It is highly encouraged to do pull request reviews, especially for non-small fixes or non-hotfixes! Currently we decided against a required review, but this might be a step to take if there are issues due to merged features without reviews.

After the PR is merged, it **and the issue** will automatically be moved to *Done* and the issue will be closed. Note: If there is still something to do in the issue, it must be reopened and moved back to *To Do* manually.

## Labels

### Clarifying

- `needs *`: This issue is incomplete and needs some information. This usually requires to be assigned to the person that can resolve the question or provide the needed information.

### Priorities

- `blocker`: This blocks someone's work and is prioritized higher than *critical*. If such an issue appears, it has to be resolved first.
- `critical`: Issues labelled by `critical` have an critical impact to OpenSlides, if they persist. Therefore, such issues have to be resolved even if one works on other issues with a lower priority.
- `high`: Issues labelled by `high` have to be prioritized.
- None (`medium`): This is the standard priority. There is no label called `medium`, because every issue without a priority-label (like `high` or `low`) is `medium`. Such issues have to be resolved if there are only issues with the priority `low` or `medium`.
- `low`: Issues labelled by `low` have the lowest priority. Such issues have to be resolved if there are no issues with other priority labels left.

In addition to the priority labels, issues and pull requests are also assigned to milestones. At the time of writing, issues in milestone `4.0` are more or less urgent features and bugfixes which should be implemented before a final 4.0 version is released. Issues in this Milestone should always be worked on first. Milestone `4.1`/`4.x` are for less urgent issues which may be done later in the future or enhancement that are not necessary yet. Naturally, issues with priority `high` or higher should not be put into this milestone.