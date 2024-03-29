# Repository tree structure

Sometime in the development process, we are going to host our application on a remote server.

Our repository tree shall conform to the following patterns:
## No deployment
1. `main` branch contains the stable version of the code.
2. Developer branches are created from `main`, following the naming schema described at the bottom of this page.
3. When work is done, the changes are merged into `main`

## Active deployment
If we'd have an active deployment, merging directly into main (the branch that our remote deployment uses) would surely cause stability issues.
Because of this, we'll introduce a new branch: `dev`. It's a branch meant for merging pull requests, without affecting the remote deployment environment. Once we're sure that the `dev` branch is stable, it can be merged into `main`.

1. **NEVER** interact with the `main` branch. All activity besides updating the remote deployment include `dev`.

# General contributing rules
1. Do **NOT** contribute directly to `main` or `dev`. Use pull requests.
2. **NEVER** merge your own pull requests.
3. **ALWAYS** read the changes you're approving.
4. Do **NOT** accept pull requests that fail CI.
5. Avoid branching developer branches (like `mmilek/auth`). Do it only when it really makes sense.

# Documentation
Undocumented code quickly becomes a burden for readers that didn't take part in its writing. We will document every single type and function according to language-specific guidelines.

Undocumented code shall **NOT** be accepted in pull requests.

# Testing
Testing is an important skill to learn and this project is a great oppurtunity. Sometimes code is really easy to test. When it is - do it.

Obviously testable, untested code will **NOT** be accepted in pull requests.

# Branch naming schema

99% of development should take place in purpose-created branches specific to a single problem. 
Names of the branches should follow a pattern:
```
[USERNAME]/[TOPIC]
```

For example, if I (m-milek) would be trying to solve X (Twitter) authentication, I'd name the branch
```
mmilek/twitter-auth
```