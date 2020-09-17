**Make note of the NMAP command you used for Host Discovery (Step 1) and want the parameters mean**

I used fping for the first 4 hosts with

`fping -g 192.168.4.240/28`

and I used nmap for the next two hosts with

`nmap -sT -iL hosts.txt`

with the first 4 hosts removed from the list of hosts.

**Make note of -iL, -sV, -p, and -O parameters for future reference**

The `-iL` is for pulling the ips from a file, I used a .txt

`-sV` checks each port for what service is using that port if its being used.

`-p` is for selecting specific ports to scan

`-O` is for OS detection, although it is also possible to use `-A`

**List any troubleshooting issues you had**

I could not for the life of me figure out what the 7th IP was. Also- it took forever to use -sV for scanning the ports if I selected all of the identified hosts at once. It would take 2 hours to get through to 60%, so I ended up doing them one at a time, where I identified .241 using 2222 for TCP and 5127 for HTTP. HTTP was also using 8090 on .242, but that seems less unusual?