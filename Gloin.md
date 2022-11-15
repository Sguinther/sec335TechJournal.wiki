Gloin'd

FIRST TARGET WITHOUT INSTRUCTIONS:

The free reign you have when attacking this can be daunting, but just be confident and rely on your knowledge!


RECON:

So you know their name but not IP?

In this case I knew what network it was on so I just ran

- nmap 10.0.5.1-254

This found all of the machines on the network, from there I ran the IPs that we haven't attacked yet through nslookup and eventually found the box "gloin" on 10.0.5.31:

- nslookup 10.0.5.31 10.0.5.22

After this I wanted to find info about the target such as ports and services so I went full agro and ran an aggressive scan:

- nmap -A 10.0.5.31

![tj1](https://user-images.githubusercontent.com/65420134/201973724-b451ccc3-e31b-4889-93f5-5219c635e5ce.PNG)

Now we have some stuff to look at, from here I have OS info and services. The one on port 3389 looks promising as its a web server of some sort.

From here it was kind of guesswork, but I found an HTTPS site running. There were text boxes so I tried SQL injection. Using 1' or 1=1 -- allowed me to login on the main page and an admin page I found using dirb on the ip. 

After logging in to both client and admin windows, I found nothing useful other than control of the exam site, so i went on exploit db to find some stuff. 

https://www.exploit-db.com/exploits/50398 

I entered this link and bazinga:

- http://127.0.0.1/entrance_exam/admin/view_enrollee.php?id=1'+UNION+SELECT+1,2,3,4,5,6,password,username,9,10,11,12,13,14,15+FROM+admin_list;

I just changed it to https and then 10.0.5.31

It got me this:

![tj2](https://user-images.githubusercontent.com/65420134/201975558-ae37b352-217b-4310-a58e-8ecff0b041a8.PNG)

Clearly the email is a hashed password so I decrypted it and it yielded the password Moria2Featon6.

Since the target machine is windows (nmap scan) I tried ssh Administrator@10.0.5.31 with that password and BAM IM IN. 

![tj3](https://user-images.githubusercontent.com/65420134/201975937-12b15889-54c0-4608-a953-88884551c4c9.PNG)

![tj22](https://user-images.githubusercontent.com/65420134/201978003-e81aa985-863b-4516-9185-7169278dc4da.PNG)
