First we want to use SCP to obtain the shadow and passwd files from the target. The following is a note for how to move files via SCP. In regards to the users, it will ask for their passwords.

`scp localFilePath remoteUser@remoteIP:remoteFilePath` This is for copying from local to remote system. Include a new file name in the remote file path if you want to change the file name during transfer.

`scp remoteUser@remoteIP:remoteFilePath localFilePath` Copy from remote to the local system, use this.

Once copying the two files is done, use the John unshadow program to combine the two files into a file that John will be able to utilize. 

`unshadow /etc/passwd /etc/shadow > mypasswd` I am pretty sure mypasswd can have any file name.

`john mypasswd` will begin to 'crack' the passwords. It will start with standard cracking (single crack) and then go to 'incremental'. In the case of the lab, whatever you crack in 'single crack' mode will be what you get. Incremental can take a long time. Use `john --show mypasswd` to see what you have received. [Source for John](https://www.openwall.com/john/doc/EXAMPLES.shtml)