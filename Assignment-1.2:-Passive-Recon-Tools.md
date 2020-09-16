### I used the following command to get [theHarvester](https://tools.kali.org/information-gathering/theharvester) results from uvm.edu:

`theHarvester -d www.uvm.edu -l 500 -b google`

#### theHarvester syntax included:

`-d` which is to specify the domain.

`-l` limits the number of results (to 500 in this case).

`-b` specifies what search engine to use (google).

### For [metagoofil](https://docs.google.com/document/d/1ZhBH4y1cyMzOd78b9IXTZKwgApyZlaCrDHHsC3xUYgE/edit?usp=sharing)/exiftool, I used:

`sudo metagoofil -d www.uvm.edu -t pdf -l 10 -e 60 -o metagoo_out/`

#### The syntax:

`-d` for the domain to search.

`-t` for what type of file to search for.

`-l` to limit the number of files that are downloaded.

`-e` to specify the amount of seconds between each search (the default is 30 seconds, which got me caught by google as a bot).

`-o` points to which directory to save the files into, in this case `metagoo_out/`

### For [dnsrecon](https://pentestlab.blog/2012/11/13/dns-reconnaissance-dnsrecon/):

`dnsrecon -d www.uvm.edu -t goo -w`

#### The syntax:

`-d` for the domain to search.

`-t` for the enumeration (google, in this case)

`-w` for an in-depth WHOIS search.

I also used `-t axfr` in a separate command to try a zone transfer. `axfr` Tests the name servers for Zone Transfer and then may even attempt to Zone Transfer.

**For [Netcraft](https://www.netcraft.com/) I simply put in **https://www.uvm.edu**. The results can be found [here](https://docs.google.com/document/d/17-dJvyeofKOqpi6p84RFe-XKmv5Jo1rLW13KIZNaXuU/edit?usp=sharing).**

### Troubleshooting:

Like I said before, the basic command of `sudo metagoofil -d www.uvm.edu -t pdf -l 10  -o metagoo_out/` was not sufficient as google sensed it was a bot searching. I then tried to add the delay as `-e 120` for a 2-minute delay, but that was too long and the network had some problems with it. `-e 60` was the perfect middle, as far as I could tell. The Goldilocks of delay times, one might say.