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
 <img src="Vulnhub-KioptrixMchn/kiop%20exploitn%20samba.png" alt="Successful DoS attack on port 111" width="600">
</p>~

It grants me root access easily. 

* Ports 443 & 80 run outdated versions of OpenSSL with known vulnerabilities.
```bash
searchsploit openssl
```

Running the above quickly lists all openssl associated vulnerabilities. 
