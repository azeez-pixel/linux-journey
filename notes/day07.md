# Day 7: sudo, root and Week 1 review

## What I learned
- root is UID 0, the user with no limits
- sudo runs one command as root if /etc/sudoers allows it
- % in sudoers means a group, like %sudo
- su switches user; a normal user needs the target's password
- visudo edits sudoers safely, and visudo -c checks it
- Least privilege: give only the access a task needs
- Permissions: r=4, w=2, x=1; add them per group

## Commands I used
- id: shows my user and groups
- getent group sudo: shows who is in the sudo group
- su - sahrz: switches to user sahrz
- visudo -c: checks the sudoers file for errors
- ls -l: shows permissions and owner
- chmod 600 file: owner read/write, nobody else
- mkdir -p: makes a folder and any missing parents
- mv: moves a file

## Practised
id, su, visudo -c, getent, ls -l, mkdir, touch, mv, chmod

## Studied
sudo and the sudoers file (read, not run), least privilege

## Mistake and fix
I typed touch ~/practice/week1 report.txt with a space, so
the file landed in the wrong folder. I fixed it with mv.

## To review
- mkdir -p creates missing parent folders
- rwxr-x--- is 750; take each set of three on its own
