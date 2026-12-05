# Day 5: Users and groups
## What I learned
Users and groups: how to create, inspect and link them.
## Commands used
- whoami: shows the current user name
- id: shows uid, gid and all groups of a user
- groups: lists the groups a user belongs to
- useradd -m -s /bin/bash name: creates a user with a home folder and bash shell
- groupadd name: creates a new group
- usermod -aG group user: adds a user to a group and keeps their other groups
- passwd user: sets a password for a user
Mistake: I put the user and group in the wrong order in usermod. Fixed it by reading the error.
Review: usermod -G without -a replaces groups; a leading l in ls -l means a link.
