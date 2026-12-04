# Day 4: Filesystem hierarchy

## What I learned
- Linux is one tree starting at / (root).
- /etc holds config, /var/log holds logs, /home holds user files.
- /usr holds installed programs, /tmp holds temporary files.
- /bin is a link that points to /usr/bin.
- In ls -l, the first letter shows the type: d folder, l link, - file.

## Commands used
- ls / : list the top of the tree
- ls -l / : long listing with type, permissions, owner, size, date
- which ls : show the full path of a command
- stat /etc/passwd : show detailed facts about a file
- ls -l /var/log : list log files with size and date

## Mistake and fix
I ran ls / as the wrong user and got "Permission denied". I logged in as my practice user sahrz and it worked.

## Review
- A leading l in ls -l means link; the -l flag means long format.
- mkdir -p also creates missing parent folders.
- tail -f follows a file and prints new lines live.

## Practised and Studied
- Practised: all commands above.
- Studied: none.
