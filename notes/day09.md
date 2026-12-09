# Day 9: Searching (grep, find, locate)

## What I learned
- grep searches for text inside files and prints the matching lines.
- find searches for files and folders by name, type and age.
- locate finds files by name from a saved index, so it is fast.

## Commands I used
- grep sahrz /etc/passwd : show lines containing a word
- grep -i : ignore upper and lower case
- grep -n : show line numbers
- grep -v : show lines that do NOT match
- grep -rn : search every file in a folder, with line numbers
- grep -rl : list only the names of files that match
- grep -ril ubuntu /etc : case-insensitive search of a folder, file names only
- find /etc -name passwd : find files by exact name
- find /etc -type d -name "pam*" : find folders only (f means regular files)
- find ~ -type f -name "*.md" -mtime -2 : files changed less than 2 days ago
- which locate : check where a command is installed
- apt install plocate : install the locate command (as root)
- updatedb -U /etc -o file : build a small search index of one folder
- locate -d file name : search a chosen index

## Practised and studied
- Practised: grep, find
- Studied: locate (the index could not be finished on this system)

## One mistake and how I fixed it
- I ran grep -i UBUNTU /etc and got "Is a directory". grep only reads
  files unless you add -r, so the fix was grep -ril ubuntu /etc.

## One thing to review
- tee sends its input to the screen AND to a file.
