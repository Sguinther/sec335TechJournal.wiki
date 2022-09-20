Executable Locations:
* /bin
* /sbin
* /usr/bin
* /usr/sbin

***varies between distros***

/etc/passwd:

"The next step is to read the /etc/passwd file which contains all the accounts of the remote system. The next image is showing the list of the local accounts of the machine that we have compromised. Lets analyze the information that we can obtain from the first account which is root. The first field indicates the username,the field x means that the password is encrypted and it is stored on the /etc/shadow file. The number 0 means that this the userID which for root accounts is always zero and the next 0 is the groupID.Next we can see the root where we can find any extra information about the user (in this case there is no other extra information) and the last two fields /root and /bin/bash are the user home directory and the command shell." 
![post-exploitation2](https://user-images.githubusercontent.com/65420134/191292858-082e94e2-3920-4712-9a47-7a1d2ef71b62.png)

From: https://pentestlab.blog/2012/07/23/dumping-and-cracking-unix-password-hashes/


Differing OS issues:

* older Distro might not be able to run crafted script, would need to make on a distro copy and then move it over to ensure proper version and language

