IP from nmap and nslookup:
- 10.0.5.27

use dirb:

- dirb http://10.0.5.27

finds "admin" directory

![lol](https://user-images.githubusercontent.com/65420134/207227597-7c0d2c13-9620-4822-8365-caa21e14d7f7.PNG)

has creds - arwen, arwenpassword - for gitea on port 3000

sign into web interface 

get a 404 error to find version 

![v](https://user-images.githubusercontent.com/65420134/207227651-c0c77cd4-f083-4d7d-8815-2eaf483c0326.PNG)

Look up exploit for version 1.12.5

CVE-2020-14144

Uses gitea repository git hooks to open a shell:

![hook](https://user-images.githubusercontent.com/65420134/207228268-c35a26b8-3a17-4a41-bc40-0e83937e9b41.PNG)

just git push something to that directory after setting up a listener and BAM: Terminal opened. 

From here you only have the git user, so look for creds to get Arwen user info.

We eventually found creds in gitea.ini in /etc/gitea:

![hash](https://user-images.githubusercontent.com/65420134/207228415-3bd7f5e1-3e4b-4082-80e5-5f8543937605.PNG)

From here we found that this password works with ssh and arwen username to 10.0.5.27

![idarwen](https://user-images.githubusercontent.com/65420134/207228568-823234ed-b8b7-4c20-91ac-53021ff0559e.PNG)

From here we were stumpped for a while, but after using the threads on canvas we looked at all of the /usr/bin/ files with root SUID.

Found find has it and our kali box doesn't

Looked up exploits using find and turns out you can execute code using find:

- ./find . -exec visudo \;

This got me into the visudo file, and from here I added arwen as full root:

![root](https://user-images.githubusercontent.com/65420134/207228812-272dded4-181c-440e-a66a-e4537acdb8aa.PNG)

bazinga:

![rootid](https://user-images.githubusercontent.com/65420134/207228847-19177035-aff4-486f-b510-1e4d539b33a9.PNG)



