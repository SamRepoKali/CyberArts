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
```
OR
```bash
msfconsole
>search samba
>use 69
```
<p align="left">
 <img src="trans2open.png" alt="msfconsole search samba" width="600">
</p>
Use the appropriate one for the machine. Follow through and set RHOST to Kioptrix-IP.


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


I have not yet tested other means for exploiting the machine. So with these, we've owned kioptrix but for us it does not end there...

## Hardening the Kioptrix Machine

We must handle `ports 80/443, 111 and 139` as these were all ports that granted us access one way or the other.

1. `Port 80/443` are running outdated OpenSSL versions. Either we update or patch against the known `openfuck` exploit.
> But updating Kioptrix is me kicking pebbles. I may succeed but not without a scar. Reason being that Kioptrix is based on legacy versions of REDHAT Linux an as such doesnt have up-to-date servers or means to grab packages.

2. Now on `Port 111`:
First I SSH into Kioptrix using my new credentials.
Since its a very old machine, the ssh dependencies are legacy & blocked by default. So we manually include them
```bash
ssh -o KexAlgorithms=+diffie-hellman-group-exchange-sha1,diffie-hellman-group1-sha1 \          
	-o HostKeyAlgorithms=+ssh-rsa \
	-o PubkeyAcceptedAlgorithms=+ssh-rsa \
	-o Ciphers=+aes128-cbc,3des-cbc \
	root@<kioptrix-IP>
 ```

Next we detect clearly that the service running on the port 111 are unnecessary because a useful share mount is absent.

<p align="left">
 <img src="ssh%20kiop.png" alt="SSH into Kioptrix" width="500">
</p>

- We ran `exportfs -v` and `cat /etc/fstab` to check if any NFS mount is present or if any NFS programs are running (with `rpcinfo -p`)
- Since nothing of such is seen, port 111 is recklessly exposed and must be shut down.
<p align="left">
 <img src="portmap%20kiop%20stop.png" width="500">
</p>
<p align="left">
 <img src="stopped%20111%20kiop.png" alt="Stopped port111" width="500">
</p>

3. On `port 139`, its hard to patch against the trans2open vulnerability but we can filter/block traffic to and from the port using the firewall.
```bash
iptables -A INPUT -p tcp --dport 139 -j DROP
```
This drops all TCP traffic towards port 139.
<p align="left">
 <img src="filtered%20port%20139.png" width="500">
</p>
> Notice that Port 111 no longer displays as we stopped the underlying services running on it

 ### SCANLOGD
 There's an interesting scan detection program called `Scanlogd`. We could install it and get it running on Kioptrix and catch intrusive scans against its IP.

 Here is how i did it...
> First, clone its official repo here `https://github.com/openwall/scanlogd.git`
> Then from the resulting `scanlogd` folder, host every file on an http server
> ```bash
> python -m http.server 8080
> ```
> On the Kioptrix machine, grab all files using this one liner `wget -r -np -nH --cut-dirs=1 -R "index.html*" -e robots=off http://your-IP:8080`
> Now you build and setup the entire program using these (you should be a root user on Kioptrix)
```bash
make linux #combines the scanlogd files into a full build 
mkdir -p /var/empty
chmod 755 /var/empty
useradd -r -s /bin/false scanlogd  #required username and directories for scanlogd

cp scanlogd /usr/local/sbin/
chmod 755 /usr/local/sbin/scanlogd
cp scanlogd.8 /usr/local/share/man/man8/

sudo /usr/local/sbin/scanlogd  #run scanlogd (it runs in background)

ps aux | grep scanlogd #grab the process log for the newly added process
```
If followed correctly, we should see the scanlogd process displayed 
<p align="left">
 <img src="processes.png" alt="SCanlogd pid" width="500">
</p>

Now on our host machine (mine is Kali), we can run an aggressive nmap scan again as before.

Once done, revert to Kioptrix and run this
```bash
cat /var/log/messages  #the storage for current system logs
```
You should see the result of your scans
<p align="left">
 <img src="log1.png" alt="Log1" width="500">
</p>
<p align="left">
 <img src="log2.png" alt="Log2" width="500">
</p>

Yup, we just added scan detection to our machine so we are always alert to intrusive scans. 


