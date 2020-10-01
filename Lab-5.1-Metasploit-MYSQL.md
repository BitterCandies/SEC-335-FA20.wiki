How to initialize

`service postgresql start`

`msfconsole`

`workspace [335-Week5]`

`workspace -a [name]`

`workspace -d [name]`

How to search

`search [main lookup term]`

Search may include, also, specified terms and strings within the name, description, or path. I found it useful to search for something specifically, most notably paths (i.e. exploit/multi/samba) and then look in the description for secondary terms.

Configure modules

Once a module is selected, you can get the details by typing `info`. It will usually come up with a list of details that can be configured by using `set` or `unset`. The most notable details are rhosts and rports (I don't remember if it is rport or rports). The configuration doesn't usually _start_ with a host set, so once a module is selected, make sure there's a host. `set rhosts 192.168.35.128` is the one I used.

Issues and steps to resolve them

Just make sure that you're in the right workspace and that you can actually connect to the target host.