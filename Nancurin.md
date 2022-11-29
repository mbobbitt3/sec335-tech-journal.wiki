# Journal

for this Lab I used nmap and nslookup to determine what services were running and the Ip of the machine. I then used metasploit myphpadmin scanner ot break the phpadmin login page. After that I used metasploit and ```webfsd``` to create a payload for php and upload it onto Nacurin. After that I went to the place where I uploaded the reverse shell in firefox and then broke the hash I found in the databases. Using this I was able to escalate to root in my metasploit session.
# reflection
I found this lab to be very difficult and eventually needed help to figure out to use metasploit.