# journal 
We can collect password hashes using the ```/etc/shadow and /etc/passwd``` files. 
then we can look at the format of the ```shadow``` file to look find the number that tells us the hash algorithm, and the salt next to the hash in the file.
we then can use the ```unshadow [shadow file] [passwd]``` command to get the users and hashes into a readable format for a password cracking tool. 
Once we have these hashes we can use a tool like ```John --wordlist=[wl] unshadow.txt``` and feed a wordlist into Hydra to guess passwords and use a bruteforce attack
Another option is to use ```hashcat -m [alg number]``` we need to tell hashcat what algorithm to crack and then feed the unshadow file into hashcat to crack the hashed passwords. 

# Reflection

I found this lab interesting, I did not feel like there was anything super new, I have had some experience with these tools in the past and did not find anythign particularly new. I found the ```shadow``` file and /etc/passwd``` information to be very interesting. I had not seen those used to crack passwords before. 