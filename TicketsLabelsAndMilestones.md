# Ticket wrangling: Tickets, Labels and Milestones

The list of all open PortAudio development tickets is here: https://github.com/PortAudio/portaudio/issues.

Tickets that might be good for new contributing developers to tackle are tagged with ["good first issue"](https://github.com/PortAudio/portaudio/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22). See [[TasksForNewContributors]] for details.

Tickets that need discussion and/or review by the mailing list are tagged with [LIST-REVIEW](https://github.com/PortAudio/portaudio/issues?q=is%3Aissue+is%3Aopen+label%3ALIST-REVIEW). See [[AboutListReviewTickets]] for more details.

## Labels

We use labels to help contributors and users locate tickets that are relevant to them.

[Click here to view every label, its description, and associated tickets and pull requests.](https://github.com/PortAudio/portaudio/labels)

### Code Area

Every ticket should be labeled according to the code area that it applies to. This is important, as different code areas have different maintainers.

![Code Area Labels](TicketsLabelsAndMilestones_files/github_labels_code_area.png)

### Affected Platforms

Tickets may also be labeled with platform. Some maintainers only work on a single platform.

![Platforms Labels](TicketsLabelsAndMilestones_files/github_labels_platforms.png)

### Priority

Tickets are assigned priorities to help organise our work. "P0" is the highest priority, and should only be used for issues that would block a release.

![Priority Labels](TicketsLabelsAndMilestones_files/github_labels_priority.png)

Open issues at each priority level:
* [P0 - Critical/Showstopper](https://github.com/PortAudio/portaudio/issues?q=is%3Aissue+is%3Aopen+label%3AP0)
* [P1 - Highest](https://github.com/PortAudio/portaudio/issues?q=is%3Aissue+is%3Aopen+label%3AP1)
* [P2 - High](https://github.com/PortAudio/portaudio/issues?q=is%3Aissue+is%3Aopen+label%3AP2)
* [P3 - Normal](https://github.com/PortAudio/portaudio/issues?q=is%3Aissue+is%3Aopen+label%3AP3)
* [P4 - Low](https://github.com/PortAudio/portaudio/issues?q=is%3Aissue+is%3Aopen+label%3AP4)
* [P5 - Lowest](https://github.com/PortAudio/portaudio/issues?q=is%3Aissue+is%3Aopen+label%3AP5)

[Open issues with no assigned priority](https://github.com/PortAudio/portaudio/issues?q=is%3Aissue+is%3Aopen+-label%3AP0+-label%3AP1+-label%3AP2+-label%3AP3+-label%3AP4+-label%3AP5)

### Annotation

Add annotations to help people see key information at a glance. "good first issue" is discussed at [[TasksForNewContributors]]. "QA" and "audit" relate to reviewing the quality of our implementation.

![Annotation Labels](TicketsLabelsAndMilestones_files/github_labels_annotation.png)

### Close Reason

Use one of the following close reasons to indicate why an issue was closed:

![Close Reason Labels](TicketsLabelsAndMilestones_files/github_labels_close_reason.png)

### Administration

"META" tickets compile lists of related tickets. "LIST-REVIEW" and "IN-REVIEW" labels are for tagging design discussions and are discussed further at [[AboutListReviewTickets]].

![Administration Labels](TicketsLabelsAndMilestones_files/github_labels_administration.png)


## Milestones

Each milestone has a specific goal, listed in the descriptions here: https://github.com/PortAudio/portaudio/milestones

[Open issues with no assigned milestone](https://github.com/PortAudio/portaudio/issues?q=is%3Aissue+is%3Aopen+no%3Amilestone)

The milestone names can be interpreted according to the following guidelines:

| Milestone | Description |
| --- | --- |
|Not assigned... |all tickets that havn't been assigned a milestone. unscheduled work. |
|V19-SS* |next stable snapshot |
|V19-M*|development milestones towards next major release |
|V19 |Next major release. |
|V20 |n+1 major release. Stuff we're committed to tackling once V19 is out the door.   |

See the [[V19ReleasePlan]] for further discussion.





