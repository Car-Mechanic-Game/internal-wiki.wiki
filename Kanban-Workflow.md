The [Kanban board](https://github.com/orgs/Car-Mechanic-Game/projects/1) is the primary way we get a view on the project's progress and control the direction. 

## Creating a new Issue
When a [new issue](https://github.com/Car-Mechanic-Game/roadmap/issues) is created:
1. Select an appropriate template for your issue type
2. Fill out the templated fields with the issue information (_at least an overview that can give someone an understanding of what needs to be achieved_)
3. Set the appropriate labels for the issue, all issues must have: `type/*`, `size/*`. Additional labels can be added depending on the issue type, including `needs-elaboration` if it needs significant technical planning.
4. You must add it to the project for it to be visible in the Kanban board.

## Kanban Workflow
1. All new issues go into the `Backlog`, these are unsorted and is just a collection of open issues
2. Some issues will be periodically moved into `Triaged Backlog`, these are now in sorted order for their priority
3. Issues will then be moved forwards to planning when they are actually next up to be completed. This should be the next few issues we need to address, these don't necessarily have to be the ones at the top of the `Triaged Backlog` as some may be easy to check off and we want to get them out the way.
4. Once you start work on an issue, assign yourself (if you aren't already) and move it to `In Progress`.
5. If an issue is blocked by another factor (or issue) then its moved to `Blocked` and its reason should be documented in the issue.
6. Once an issue has been completed, it moves to `Requires Review` or `Done` depending on what the issue was. This is where QA would happen for something like a technical change or an asset. If an issue is moved to `Done`, it should have a comment in it saying why it is considered done / what you did.
7. Regularly, the team will meet to review the issues in `Done` and if we are happy the issue has been completed, it is moved to `Closed`. 