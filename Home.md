## Adaptation to our working repositories

The recommendation is that the sum of labels, scope, and description should not exceed 72 characters (recommendation <=50). From 72 characters GitHub will separate and will not be complete in the commit history.

## Labels

- fix: A bug fix.
- feat: A new feature.
- docs: Documentation only changes.
- refactor: A code change that neither fixes a bug nor adds a feature.
- style: Changes that do not affect the meaning of the code (white space, formatting, missing semi-colons, etc).
- merge: Commits that merge a branch into another branch.
- revert: Commits that reverse any change made, such as a PR.
- ci: Changes to our CI configuration files and scripts (GitHub actions).
- build: Changes that affect the build system or external dependencies (requirements.txt, setup.py).
- !: Specifies that this commit is a breaking change. It is placed just before the :.

>breaking change: Change that modifies a behavior that may affect the rest of the components and their use. Occurs most often in shared libraries of code used by multiple applications.


### Examples

fix(#3340): fix a uncaught exception<br>
feat(#3324)!: add new mode for sending events 
