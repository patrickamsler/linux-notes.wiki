## Signals

`man 7 signal` shows signals manual page

       Signal     Value     Action   Comment
       ──────────────────────────────────────────────────────────────────────
       SIGHUP        1       Term    Hangup detected on controlling terminal or death of controlling process
       SIGINT        2       Term    Interrupt from keyboard
       SIGQUIT       3       Core    Quit from keyboard
       SIGILL        4       Core    Illegal Instruction
       SIGABRT       6       Core    Abort signal from abort(3)
       SIGFPE        8       Core    Floating-point exception
       SIGKILL       9       Term    Kill signal
       SIGSEGV      11       Core    Invalid memory reference
       SIGPIPE      13       Term    Broken pipe: write to pipe with no readers; see pipe(7)
       SIGALRM      14       Term    Timer signal from alarm(2)
       SIGTERM      15       Term    Termination signal

## PS

`ps` shows only the processes in the current shell

`ps -u` shows processes of the current user

`ps -e` shows processes of all users

`ps -efH ` shows processes with hierarchy formatted

`ps aux`

* a = show processes for all users
* u = display the process's user/owner
* x = also show processes not attached to a terminal

## pgrep

`pgrep httpd` shows all process ids related to https

`pgrep -a http` shows process id and additional information

`pgrep -u username` show processes run by user

## kill

`kill 42` kills process with id 14 and all subprocesses (sigterm 15)

`kill -l` list all signals that can be passed to the process

`kill -9  42` sends sigkill signal to process with id 42

`pkill http` sends a sigterm to all http processes

`killall httpd` sends sigterm to all processes matching the name

`killall -s 9 httpd` sends sigkill to all processes matching the name

## Screen
`screen` create a new screen session

`CRT+A D` leave the screen session

`screen -ls` show all screen sessions

`screen -r <pid>` reconnect to a session

## jobs

`ping www.google.com > out.txt &` run command in the background

`jobs` list jobs

`jobs -l` list jobs and process id

`fg <job-no>` bring job to the forground

`bg` sends job to the background while it keeps running

## Other commands

`uptime` shows how long the system is running. Shows also the avarage cpu usage

`free -m` shows available memory and swap

`watch -n 5 date` execute command every 5 seconds 

`nohup ping www.google.com &` commands executed with nohup do not get terminated if the terminal session ends. Output gets written to `nohup.out`
