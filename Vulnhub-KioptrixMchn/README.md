## Vulnhub Kioptrix lv1 Machine[192.168.x.x]

### HIGHLIGHTS (<b>Boot to Root</b>):

* Ran an aggressive NMAP scan on 192.168.x.x 

<p align="left">
 <img src="Vulnhub-KioptrixMchn/kali-Nmap-Scan.png" alt="Nmap Scan for Kioptrix Machine" width="500">
</p>

* Ran GOBUSTER using medium wordlist 2.3 against Kioptrix IP

```bash
gobuster dir -u http://192.168.x.x -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt,zip</mark>
```

...But Nothing useful pops up

* On `port 111` (RPC portmapper/rpcbind), Was able to perform a DoS attack using an exploit provided by metasploit. DoS attacks are a commmon flaw with publicly exposed port111.

<p align="left">
 <img src="Vulnhub-KioptrixMchn/dos%20111%20kiop.png" alt="Successful DoS attack on port 111" width="300">
</p>

* ON `port 139`, Samba smbd is vulnerable to linuxX86-trans2open exploit using `linux/x86/shell/reverse_tcp` payload.

{How did i know,... well i tested}

<p align="left">
 <img src="Vulnhub-KioptrixMchn/kiop%20exploitn%20samba.png" alt="SAmba exploit" width="600">
</p>~

It grants me root access easily. 

* Ports 443 & 80 run outdated versions of OpenSSL with known vulnerabilities.
```bash
searchsploit openssl
```

Running the above quickly lists all openssl associated vulnerabilities. 

The 47080.c exploit code performs a Remote buffer overflow attack on the server which is know to create return pointers to attackers machine. When compiled properly, it instantly grants root access.
Nonetheless, proper compilation means pointing the "get directory" for the `ptrace-kmod.c` necessary file to the right place in which case was my home pc where i hosted it.

<p align="left">
 <img src="Vulnhub-KioptrixMchn/ptrace%2047080%20edit.png" alt="Editing 47080.c file" width="500"> </p> <p align="right"> <img src="Vulnhub-KioptrixMchn/ptrace.png" alt="Grabbing the Ptrace file" width="500">
</p>~
