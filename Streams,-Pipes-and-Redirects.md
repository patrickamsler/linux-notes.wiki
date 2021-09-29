# Input and Output

* 0 stdin
* 1 stdout
* 2 stderr

`wc test.sh` input comes from the keyboard

`wc < test.sh` input comes from the file

`internet-toaster.sh` stderr goes to screen

`internet-toaster.sh 2> error.log` stderr goes to file

`internet-toaster.sh 2>&1 | less` stdin and stderr goes to less command