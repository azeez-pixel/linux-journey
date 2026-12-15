# Day 11: Review of Days 8 to 10

## What I learned
- Redid pipes, redirection, grep and uniq with the new method.
- I typed every command by hand.
- Memory test: mkdir -p, touch, chmod 600, 2>.

## Commands
- mkdir -p test/a/b : makes the folder and any missing parent folders
- touch secret.txt : makes an empty file
- chmod 600 secret.txt : owner can read and write, nobody else can do anything
- ls /nothing 2> err.txt : saves only the error into a file
- echo mango > fruits.txt : puts the word in a file (replaces what was inside)
- echo orange >> fruits.txt : adds to the end of the file
- cat fruits.txt | wc -l : counts the lines
- cat fruits.txt | tee copy.txt : shows on screen AND saves a copy
- grep -r mango . : searches inside all files in a folder
- sort fruits.txt | uniq -c : counts how many times each line appears

## One mistake and the fix
- I said > passes output to the next command. That is wrong.
- > and >> send output into a file. The pipe | sends it to the next command.

## One thing to review
- tee replaces the file. Use tee -a to add.
- sort comes before uniq -c because uniq only counts lines that are next to each other.
- Not redone today: find, cut, tr, awk, sed.
