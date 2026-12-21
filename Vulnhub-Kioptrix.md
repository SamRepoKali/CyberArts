<h1>Vulnhub Kioptrix lv1 Machine[192.168.x.x]</h1>

HIGHLIGHTS (<b>Boot to Root</b>):

* Ran an aggressive NMAP scan on 192.168.x.x 

<p align="left">
 <img src="kali-Nmap-Scan.png" alt="Nmap Scan for Kioptrix Machine" width="500">
</p>

* Ran GOBUSTER using medium wordlist 2.3 against Kioptrix IP

<mark>gobuster dir -u http://192.168.x.x -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,html,txt,zip</mark>

...But Nothing useful pops up

* On port 111 (RPC portmapper/rpcbind), Was able to perform a DoS attack using an exploit provided by metasploit. DoS attacks are a commmon flaw with publicly exposed port111.

<p align="left">
 <img src="dos%20111%20kiop.png" alt="Successful DoS attack on port 111" width="500">
</p>

