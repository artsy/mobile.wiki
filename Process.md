# Tracking

We use [ZenHub](http://zenhub.io) boards to implement workflow tracking using the [Kanban](https://en.wikipedia.org/wiki/Kanban_(development)) method.

As we use ZenHub across several teams, our boards are augmented by repos, labels, and global/sprint milestones.

Based on the ‘pipelines’ described on the [ZenHub blog](https://www.zenhub.io/blog/how-the-zenhub-team-uses-zenhub-boards-on-github/), we have the following stages:

### Pipelines

_Note that because we share our boards across teams, there may be some pipelines on the board that are not relevant to us. E.g. The auctions team has ‘sprint’ pipelines that are named like ‘April 22nd’. You can simply collapse those pipelines._

Each pipeline definition may link to another page that expands on what it is or how to perform the work in that pipeline.

- [[New Issues]] This Pipeline is the landing point for new Issues. We have a weekly triage meeting to review and prioritize all Issues in this pipeline. Anyone from the team can create an Issue at any time and know that, through this process, it will be visible to everyone. The triage meeting should always end with an empty 'New Issues' pipeline!

- [[Icebox]] The Icebox represents items that are a low priority in the product backlog. We don't want to delete these and create a cycle of raising duplicate issues, so we keep them in our icebox with just enough information attached that we can pick it up some time in the future -- if and when we choose to do so.

  Icebox Issues should not take up a team member’s time or mental bandwidth; we find that putting ideas into the Icebox Pipeline gets them out of our heads and helps us focus on immediate priorities.

- [[Backlog]] This Pipeline is a prioritized backlog of items ready for development. The Backlog is used heavily during sprint planning meetings: the higher an issue is on this list, the higher the priority. Higher-priority items will typically have more in-depth information attached, and we keep all our use cases and requirements in the Issue comments.

- [[Specification]] This is where an assigned team-member goes through the EPIC issue and design and verifies their understanding of the design, asks for clarification, amends the EPIC issue, and/or creating new lower-level issues.

- [[In Progress]] This one is self-explanatory! Each Issue in this pipeline should have an assigned owner who is responsible for its completion. If a team member decides to take on a task, she or he simply self-assigns the Issue and moves it to the In Progress column, instantly communicating to the rest of the team that the task is underway.

- [[Review/QA]] We use the Review/QA column for Issues that are open to the team for review and testing. Usually this means the code is deployed into our Staging environment and in-use by the 40+ member Axiom Zen team spread across the world.

- [[Done]] Issues in this pipeline need no further work and are ready to be closed. Having a good ‘Definition of Done’ agreed upon before work starts on an Issue is very helpful here! If there were any objectives or key metrics associated with the Issue, they can be appended prior to closing.