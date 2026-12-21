## Vulnhub Kioptrix lv1 Machine[192.168.x.x]

### HIGHLIGHTS (<b>Boot to Root</b>):

* Firstly we ran an aggressive NMAP scan on 192.168.x.x to gather version info, running programs, OS info etc

(Yeah dude, aggressive... this is a CTF machine, so no detection against that)

<p align="left">
 <img src="kali-Nmap-Scan.png" alt="Nmap Scan for Kioptrix Machine" width="500">
</p>

We inspect `port 80 & 443` by opening our web browser and searching 
```html
http://<kioptrix-IP> & https://<kioptrix-IP>
```

but nothing much save apache default pages and also there are no sketchy comments in `Page source` (as is common in CTFs)

* Ran GOBUSTER using medium wordlist 2.3 against Kioptrix IP (to search for hidden directories...)

```bash
gobuster dir -u http://192.168.x.x -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt,zip</mark>
```

...But Nothing useful pops up

* On `port 111` (RPC portmapper/rpcbind), after a quick google search, found an exploit that targets RPC rpcbind.

We were able to perform a DoS attack using an exploit provided by metasploit. 
> DoS attacks are a commmon flaw with publicly exposed port 111.

<p align="left">
 <img src="dos%20111%20kiop.png" alt="Successful DoS attack on port 111" width="300">
</p>

* ON `port 139`, Samba smbd is vulnerable to linuxX86-trans2open exploit using `linux/x86/shell/reverse_tcp` payload.

{How did i know,... well i tested. You should get used to testing stuff when others don't-work or break provided you know why}

Alright i'll show ya!!!
```bash
searchsploit samba
msfconsole
>search samba
>use 69
```
<p align="left">
 <img src="kiop%20exploitn%20samba.png" alt="SAmba exploit" width="600">
</p>
Use the appropriate one for the machine.

<p align="left">
 <img src="kiop%20exploitn%20samba.png" alt="SAmba exploit" width="600">
</p>

It grants me root access easily. 

* Ports 443 & 80 run outdated versions of OpenSSL with known vulnerabilities.
```bash
searchsploit openssl
```

Running the above quickly lists all openssl associated vulnerabilities. 

The 47080.c exploit code performs a Remote buffer overflow attack on the server which is know to create return pointers to attackers machine. When compiled properly, it instantly grants root access.
Nonetheless, proper compilation means pointing the "get directory" for the `ptrace-kmod.c` necessary file to the right place in which case was my home pc where i hosted it.

<p align="left">
 <img src="ptrace%2047080%20edit.png" alt="Editing 47080.c file" width="600"> <p align="right"> 
 </p>
<p align="left">
 <img src="ptrace.png" alt="Grabbing the Ptrace file" width="500">
</p>

Edit the 47080.c exploit file, to change the `wget` location for ptrace-kmod.c file (which should be hosted on your pc). Doing that while hosting the "ptrace-kmod.c" file on my pc (which i had downloaded online) granted straight root access after runing the compiled file.
> NOTE: compiling the 47080.c file needed the `lcrypto & lssl libraries`. So run compile like this.
```bash
gcc 47080.c -o newfileName -lcrypto -lssl
```

Here is our end result...

<p align="left">
 <img src="success%20kiop.png" alt="RootAcessWithOpenFuck" width="500">
</p>


