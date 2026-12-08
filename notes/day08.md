# Day 8: Pipes and redirection

## What I learned
- A pipe (|) sends the output of one command into the next command.
- > writes output to a file and overwrites it. >> appends to the end.
- 2> sends error messages to a file. /dev/null discards anything sent to it.
- tee shows output on screen and saves it to a file at the same time.
- The order of commands in a pipe changes the result.

## Commands used
- ls /etc | wc -l : count the items in /etc
- mkdir -p ~/practice : create a practice folder
- ls /etc > file : save a listing into a file
- echo "text" >> file : add a line to the end of a file
- ls /nofolder 2> errors.txt : save the error message to a file
- echo "deploy ok" | tee file : print and save at once
- ls /nofolder 2> /dev/null : hide an error message
- head -n 10 /etc/passwd | tail -n 3 : lines 8 to 10 of the file
- tail -n 3 /etc/passwd | head -n 10 : the true last 3 lines

## Mistake and fix
- I said tee only prints on screen. It prints on screen and saves to a file. > only saves.

## To review
- tee: prints and saves. > only saves.

## Practised
- Pipes, >, >>, 2>, tee, /dev/null, chaining head and tail

## Studied
- Nothing today. All tasks were done hands-on.
