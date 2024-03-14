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

# Repository tree structure

Our repository tree shall conform to the following patterns:
## No deployment
1. `main` branch contains the stable version of the code.
2. Developer branches are created from `main`, following the naming schema described above.
3. When work is done, the changes are merged into `main`

## Active deployment
If we'd have an active deployment, merging directly into main (the branch that our remote deployment uses) would surely cause stability issues.
Because of this, we'll introduce a new branch: `dev`. It's a branch meant for merging pull requests, without affecting the remote deployment environment. Once we're sure that the `dev` branch is stable, it can be merged into `main`.

1. NEVER interact with the `main` branch. All activity besides updating the remote deployment include `dev`.

# General contributing rules
1. Do NOT contribute directly to `main` or `dev`. Use pull requests.
2. NEVER merge your own pull requests.
3. ALWAYS read the changes you're approving.
4. Do NOT accept pull requests that fail CI.