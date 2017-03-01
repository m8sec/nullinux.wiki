## nullinux

###Recently featured on [Toolswatch.org](http://www.toolswatch.org/2016/11/nullinux-v3-5-null-session-tool/)!

**nullinux** - is an internal penetration testing tool for Linux that enumerates smb null sessions on a network. It is very similar to enum4linux in that it is dependent on the samba package being installed on the system. However, it provides further benefits such as:

1. **Port scans hosts to verify SMB ports are open**<br>
Before each host is enumerated it is checked for open SMB ports. These ports can also be manually set using command line options “-p 445,139”.

2. **Enumerating multiple hosts at once**<br>
Although a simple command line loop can be created, nullinux simplifies enumerating multiple hosts at once.<br>
Bash: _until [ ” $x"  = “3” ]; do enum4linux 192.168.1.$x; ((x++)); done_<br>
OR nullinux: _./nullinux.py 192.168.1.1-3_

3. **Creates a user.txt file** <br>
By evoking the command line argument “–enumusers”, nullinux will attempt to enumerate users through all available options and display the results on screen.A user.txt file will also be created to help in further exploration of the network and brute forcing.<br>
nullinux: _./nullinux.py -v –enumusers 192.168.1.1_<br>
_Brute force using [Metasploit](https://www.offensive-security.com/metasploit-unleashed/scanner-smb-auxiliary-modules/): auxiliary/scanner/smb/smb_login_

4. **Dynamically enumerates shares**<br>
The command line argument “–enumshares” will attempt to enumerate all available shares on the host and automatically attempt to enumerate the directory of each share found. Simplifying what used to be a very manual process. Both “–enumshares” and “–enumusers” can be implemented using the “–all” command line argument.<br>
nullinux: _./nullinux.py –enumshares 192.168.1.1_<br>
nullinux: _./nullinux.py -v –all 192.168.1.1_
<br><br>
## Example Usage
See the Github repository for [usage](https://github.com/m8r0wn/nullinux/blob/master/examples/usage.txt) and [example output](https://github.com/m8r0wn/nullinux/tree/master/examples).<br><br>
OR [watch](https://www.youtube.com/watch?v=5WAqgRpgpTk) nullinux in action below:<br><br>
[![nullinux](https://img.youtube.com/vi/5WAqgRpgpTk/0.jpg)](https://www.youtube.com/watch?v=5WAqgRpgpTk)<br><br>