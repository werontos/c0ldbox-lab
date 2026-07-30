#C0ldBox Lab
---
Lets start from scanning
`sudo netdiscover -r 192.168.0.0/24`
![[Pasted image 20260728144742.png|697]]
Lets scan our target aggressively using -A and all ports -p-
`nmap -A -p- 192.168.0.15`
![[Pasted image 20260728174000.png]]
Here we got 2 ports opened
First one is 80 which is http webpage
Second one is 4512 which is aka hidden ssh XD
Lets enter the site
![[Pasted image 20260728180029.png]]
And immediately we can see that site powered by wordpress which can push us to scan it using some wpscan and gobuster
Lets begin with the brute some directories
gobuster dir -u http://192.168.0.15/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
![[Pasted image 20260728181921.png]]
We can see /hidden/ directory and wp-admin which is default directory on wordpress, lets open up /hidden/ and check whats inside of it
![[Pasted image 20260728182243.png]]
I can assume that we have hugo as a username here and 2 other users
Scan our target using wpscan
wpscan --url http://192.168.0.15/ -e
![[Pasted image 20260728184953.png]]
As we can see there is 3 users identified
Lets brute our c0ldd using the same wpscan tool
wpscan --url http://192.168.0.15/ -U c0ldd -P /usr/share/wordlists/rockyou.txt
![[Pasted image 20260728190058.png]]
As we can see here is our admin account creds, lets use them to enter wordpress admin panel
![[Pasted image 20260728190845.png]]
And we are in
![[Pasted image 20260728190857.png]]
As we know, wordpress has theme editor and we can modify footer header or smth else to get a reverse shell
Lets modify our footer
![[Pasted image 20260728191130.png]]
we can use this php revshell as an example
https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell.php
![[Pasted image 20260728191230.png]]
From here we need to change the port and ip to our's
In my case ill use netcat as a listener
nc -lnvp 3333
![[Pasted image 20260728191313.png]]
Then modify the rev shell
![[Pasted image 20260728191446.png]]
![[Pasted image 20260728191709.png]]
We got our shell, lets upgrade our shell
python3 -c 'import pty; pty.spawn("/bin/bash")'
![[Pasted image 20260728192121.png]]
It gives us more flexibility
Lets analyze the wp content which is located /var/www/html
![[Pasted image 20260728192403.png]]
Lets analyze the wp-config.php
![[Pasted image 20260728192516.png]]
here we got a c0ldd password, but for the MySQL, maybe hes not well educated and hes using this password everywhere, lets try to su in it
`su c0ldd`
![[Pasted image 20260728192646.png]]
Yes he is
we are c0ldd now, lets start our privilege escalation
we have a file named user.txt lets read it
![[Pasted image 20260728193359.png]]
its default base64 
Lets decode it
![[Pasted image 20260728193445.png]]
![[Pasted image 20260728193453.png]]
lets see what we can run using sudo
sudo -l
![[Pasted image 20260728195901.png]]
As we can see, we can use vim, chmod, ftp as a sudo
you can use that site:
https://gtfobins.org/gtfobins
lets start with chmod 
LFILE=root
sudo chmod 6777 $LFILE
![[Pasted image 20260728201540.png]]
and here we got access to root folder
Second one will be ftp
![[Pasted image 20260728202024.png]]
so lets use
sudo ftp
!/bin/sh
![[Pasted image 20260728202142.png]]
and the last one is vim
![[Pasted image 20260728202357.png]]
![[Pasted image 20260728202404.png]]
Thats all
