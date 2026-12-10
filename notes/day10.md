# Day 10: Text processing
Ubuntu Linux terminal practice.

## What I learned
- I can sort, cut, count and change text in a log file.
- uniq only joins same lines that are side by side.

## Commands
- sort access.log : arrange lines in order
- cut -d ' ' -f 1 access.log : take part 1 of each line
- sort | uniq -c : count same lines
- tr 'a-z' 'A-Z' : change small letters to capital
- awk '$4 == 401 {print $2}' access.log : show users with wrong login
- sed 's/login/signin/' access.log : replace a word on screen

## My mistake and fix
- I used -c with cut to count, and picked part 3.
- Fix: cut -d ' ' -f4 access.log | sort | uniq -c

## Review
- grep needs -r to search a folder.

## Practised
- sort, uniq, cut, tr, awk, sed
