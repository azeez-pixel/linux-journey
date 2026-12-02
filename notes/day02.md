# Day 2: Files and directories

## What I learned
- How to create, copy, move, rename and delete files and folders
- mv renames when the destination is a new name, and moves when the destination is an existing folder
- rmdir only removes empty folders; rm -r removes a folder and everything in it

## Commands I used
- mkdir -p ~/practice/webapp/logs: create a nested folder in one go
- touch index.html style.css app.log: create empty files
- ls -R: list a folder and everything inside it
- cp index.html index.backup.html: copy a file
- mv index.backup.html home.html: rename a file
- mv app.log logs/: move a file into a folder
- rm junk.txt: delete a file
- rmdir junkdir: delete an empty folder
- cp -r logs logs-test: copy a folder with its contents
- rm -r logs-test: delete a folder with its contents

## Mistake and fix
I skipped the rename step, so home.html was never created. I noticed index.backup.html was still in the listing, then ran the mv command and checked again with ls.

## Review next
mv: rename versus move, and how the destination decides which one happens.

## Practised and studied
- Practised: everything above
- Studied: nothing this day
