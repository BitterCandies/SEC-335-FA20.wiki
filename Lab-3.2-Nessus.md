First and foremost, use `systemctl start nessusd` to start Nessus in the CLI.

The username and password for Nessus is `student` and `335Champ!`.

The website for nessus is fairly basic, with straightforward options for the policies and scans. For another run through of the lab, we created a policy and then a scan using that policy.

Underneath policies it appears to have basic policies that are already included and then you can create your own policies. Under `New` in `Policies`, go to `Advanced Scan`. Name it, and then go to `Discovery`. There are options in there, and a notable one is the `Test the local host` option. This is only here if the nessus server is within the range of the targeted ip(s). 

Another note is that the `Local Security Checks` underneath `Plugins` only work if you can **log into the server**. 