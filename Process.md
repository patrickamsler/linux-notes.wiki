## Signals

       Signal     Value     Action   Comment
       ──────────────────────────────────────────────────────────────────────
       SIGHUP        1       Term    Hangup detected on controlling terminal
                                     or death of controlling process
       SIGINT        2       Term    Interrupt from keyboard
       SIGQUIT       3       Core    Quit from keyboard
       SIGILL        4       Core    Illegal Instruction
       SIGABRT       6       Core    Abort signal from abort(3)
       SIGFPE        8       Core    Floating-point exception
       SIGKILL       9       Term    Kill signal
       SIGSEGV      11       Core    Invalid memory reference
       SIGPIPE      13       Term    Broken pipe: write to pipe with no
                                     readers; see pipe(7)
       SIGALRM      14       Term    Timer signal from alarm(2)
       SIGTERM      15       Term    Termination signal

## PS

`ps` shows only the processes in the current shell

`ps -u` shows processes of the current user

`ps -e` shows processes of all users

`ps -efH ` shows processes with hierarchy formatted

## pgrep

`pgrep httpd` shows all process ids related to https

`pgrep -a http` shows process id and additional information

`pgrep -u username` show processes run by user

## Other commands

`uptime` shows how long the system is running. Shows also the avarage cpu usage

`free -m` shows available memory and swap
