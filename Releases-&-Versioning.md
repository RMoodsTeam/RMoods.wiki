## What to do every second Tuesday?
Until the thesis is submitted, we are working in 2 week long sprints.
### 1. Tag the `dev` branch
When ready to close (before Tuesday at 7PM), check if there's any ongoing work.

If there is:
* Ask team members assigned to the in-progress tickets about their estimated time of completion.
* If a ticket won't be completed before 7PM, ignore it for now.
* If a ticket will be completed, wait.

When the status of active tickets is resolved (ignored or completed) **tag the latest commit on `dev` branch** with the appropriate version number.

### Versioning
At the end of each sprint, the minor version number is incremented. Refer to [semver.org](https://semver.org/).

Example:
Sprint 5 ends, so tag the latest `dev` commit with `v0.5.0`

### Release
Using GitHub's UI, create a release from the created tag. Use the tag as the release title.