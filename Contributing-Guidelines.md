# Repository tree structure

Sometime in the development process, we are going to host our application on a remote server.

We should use the following guidelines:
1. `prod` branch contains the stable version of the code.
2. Developer branches are created from `dev`, following the naming schema described at the bottom of this page.
3. When work is done, the changes are merged into `dev`
4. **NEVER** interact with the `prod` branch. All activities besides updating the remote deployment use `dev`.
5. **NEVER** contribute directly to `dev`. Use pull requests.
6. **NEVER** merge your own pull requests.
7. **NEVER** merge changes you haven't read thoroughly.
8. **NEVER** accept pull requests that fail CI.

# Documentation
Undocumented code quickly becomes a burden for readers that didn't take part in its writing. We will document every single type and function according to language-specific guidelines.

# Testing
Testing is an important skill to learn and this project is a great oppurtunity. Sometimes code is really easy to test. When it is - do it.
Obviously testable, untested code will **NOT** be accepted in pull requests.

# Branch naming schema
All work is tied to GitHub Issues, so use the provided UI to create a branch with a name that matches your issue.