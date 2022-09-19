# Dns Enumeration
For the first deliverer I expanded on the script from last week and did a bash for loop where I did a tcp scan on hosts in the 10.0.5.0-254 range on port 53 which houses dns.<br/>
For the next deliverable I created an ssh keypair, put the public key on github, used git init to make a repo, added, committed, and pushed my scripts onto this repo.<br/>
For deliverable 3 I wrote a script that took 2 parameters, ip prefix and dns server, did a nslookup on hosts in a range and then grepped for "name".<br/>
Deliverable 4 had me push my changes to github.<br/>
Deliverable 5 had me use the ```Pn``` flag for ```nmap``` which skips host discovery ```-oG``` for greppable output, ```-p53``` to scan port 53, and ```--open``` to only show open ports. I then used ```awk``` to print the ip column and ```uniq``` to only show unique values.<br/>
Deliverable 6 had me use the ```-sL``` flag for ```nmap``` which lists hosts to target I gave it a target range, and then used the ```--dns-servers``` flag to give it a dns server to use. I then used ```awk``` to check if the line length was greater than 35.<br/>
Deliverable 7 I did the ```dig``` commands, and then used the repeated regex search ```[0-9]{1,3}\.``` to find all the IPs and then used ```awk``` to print out associated columns.

# Assignment 3.1 DNS Powershell
In this assignment I wrote a powerhsell script to enumerate dns servers associated with an ip range and dns server. I used the ```$lookup=(Resolve-DnsName -DnsOnly "$prefix.$i" -Server $dns -ErrorAction Ignore).NameHost``` command which I had not seen before. I found this lab not to be too challenging and did not struggle immensely with anything. 

# Assignment 3.2 DNS uses both UDP and TCP
for the first deliverable I used the ```nslookup``` command along with wireshark to observe that dns works on UDP port 53.<br/>
for the second deliverable I used the ```nslookup``` command with the ```-vc``` flag and then saw in wireshark this made a query using TCP 53 instead of UDP. <br/>
for the final deliverable of this lab I used the ```dig``` commands from last time to observe a TCP zone transfer in Wireshark. 