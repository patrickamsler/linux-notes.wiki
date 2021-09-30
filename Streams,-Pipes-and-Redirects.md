# Input and Output

* 0 stdin
* 1 stdout
* 2 stderr

`wc test.sh` input comes from the keyboard

`wc < test.sh` input comes from the file

`internet-toaster.sh` stderr goes to screen

`internet-toaster.sh 2> error.log` stderr goes to file

`internet-toaster.sh 2>&1 | less` stdin and stderr goes to less command

## tee
Command that reads from stdin and writes to file and screen at the same time.

`ls -d /usr/share/doc/lib[Xx]* | tee lib-docs.txt` writes stdout to screen and file

`find . 2>&1 |tee /tmp/output.txt ` writes both stdout and stderr to screen and file

## xargs
Accepts input from stdin and other commands. Commonlz used with `find`

`find . lib* -empty | xargs rm -f` pass list of empty files to rm command

`grep -rl "lib" . | xargs -I {} mv {} /tmp` find all files that contain "lib" and mv them to /tmp directory

`find ~ -name "*.sh" | xargs ls -al > scripts.txt` find all scripts in the home directory and print the paths with infos to a file