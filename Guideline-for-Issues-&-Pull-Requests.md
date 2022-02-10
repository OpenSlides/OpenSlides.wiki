## Creating Issues & Pull Requests

When creating issues or pull requests in OS4 repositories, all important metadata should be filled out.

### Issues

- Assignees: It should be empy until someone takes the issue to work on it and then assigns himself.
- Labels: Assign suitable labels depending on the repository and issue. If in doubt, consult with the rest of the team, e.g. for priorization of issues.
- Projects: Always select "OpenSlides 4". New issues are automatically inserted into the "To do" column. If the priority is low enough or the exact details still need to be specified, you can also move it to "Backlog/Discussion".
- Milestone: If the issue is urgent enough that it affects the operation of the productive operation (either by being a bug that needs fixing or by being a required feature), assign it to `4.0`. If it can wait, assign it to `4.1`/`4.x`.

### Pull Requests

- Reviewers: assign someone (or multiple people) who should review your PR (if in doubt, consult the list of ownerships in the OS wiki: https://openslides-intern.intevation.de/Entwicklung/Services). If it is not ready yet, leave empty until someone should review it.
- Assignees: Assign yourself.
- Labels: Copy the labels from the issue.
- Projects: Always select "OpenSlides 4". New pull requests are automatically inserted into "Work in progress". As soon as your pull request is ready for review, move it to "Review in progress" (and assign reviewers).
- Milestone: Copy the milestone from the issue.
- Linked Issues: Link the issue(s) that this pull requests resolves. Also possible by using keywords: https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword
  