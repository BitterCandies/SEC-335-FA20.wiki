For Target 1 (192.168.35.128) and also Target 2 (192.168.35.129), I ran the following:

`nmap 192.168.35.12x --script safe`

`nmap 192.168.35.12x --script discovery`

`nmap 192.168.35.12x --script fuzzer`

The most useful one by far was `--script safe`. `discovery` and `fuzzer` did not feel much more useful than what can be found via the default nmap scanning. `fuzzer` returns with a list of open ports, their related protocols (TCP for the most part), and the services on those ports. `discovery` was respectably useful in returning with MAC and IPv6 addresses, along with some extra HTTP information in the discovery scan for .129

`safe` returned with a long list (because there are a lot of specific safe-category scans). This list detailed specific vulnerabilities (via related scans). It explains whether it is has that vulnerability, sometimes adds the risk factor, and then details what kind of attack it's vulnerable to and how. It also adds references for those vulnerabilities. For example, via the `http-slowloris-check` safe scan, it says

State: Vulnerable

It also says: **Slowloris tries to keep many connections to the target web server open and hold them open as long as possible. It accomplishes this by opening connections to the target web server and sending a partial request. By doing so, it starves the http server's resources, causing denial of service.**