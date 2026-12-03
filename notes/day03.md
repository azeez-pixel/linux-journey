# Day 3: Reading and viewing files

## What I learned
- Admins mostly read files rather than edit them: config files to check settings, logs to find problems.
- /etc/os-release shows which Linux system and version is running.
- /etc/passwd lists user accounts, one per line, with fields separated by colons.

## Commands I used
- cat FILE: print a whole file
- head -n 5 FILE: show the first 5 lines
- tail -n 3 FILE: show the last 3 lines
- wc -l FILE: count the lines in a file
- less FILE: scroll through a file one screen at a time (q to quit)
- cp SOURCE DESTINATION: copy a file and keep the original
- mv SOURCE DESTINATION: move or rename a file

## Practised
cat, head, tail, wc -l, less, cp, mv, mkdir, touch

## Studied
Nothing this day.

## Mistake and fix
I typed /etc/password instead of /etc/passwd. The error said "No such file or directory". I read the error, saw the spelling mistake, and retyped the path correctly.

## To review
- file: shows what type a file is
- tail -f: follows a file live as new lines are added (used for logs)
