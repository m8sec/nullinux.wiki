## nullinux

#### Featured on [Toolswatch.org](http://www.toolswatch.org/2016/11/nullinux-v3-5-null-session-tool/)!

**nullinux** - is an internal penetration testing tool for Linux that enumerates smb null sessions on a network. It is very similar to enum4linux in that it is dependent on the samba package being installed on the system. However, it provides further benefits such as:

1. **Enumerating multiple hosts at once**<br>
Although a simple command line loop can be created, nullinux simplifies enumerating multiple hosts at once.<br><br>

     Bash: _x=0;until [ $x -eq “3” ]; do enum4linux 192.168.1.$x; ((x++)); done_<br>
     OR nullinux: _python nullinux.py 192.168.1.1-3_

2. **Creates a user.txt file** <br>
By evoking the command line argument “-users”, nullinux will attempt to enumerate users through all available options and display the results on screen. A user.txt file will be created to help in further exploration of the network and brute forcing.<br><br>
Nullinux can also be set to use non-invasive and lengthy techniques to enumerate users through the "-quick" option. This will perform a quick enumeration of users leaving out brute force options such as known usernames, rid cycling, and enumerating the LSA. <br><br>
nullinux: _python nullinux.py -v -users 192.168.1.1_<br>
_Brute force using [Metasploit](https://www.offensive-security.com/metasploit-unleashed/scanner-smb-auxiliary-modules/): auxiliary/scanner/smb/smb_login_

3. **Dynamically enumerates shares**<br>
The command line argument “-shares” will attempt to enumerate all available shares on the host and automatically attempt to enumerate the directory of each share found. Simplifying what used to be a very manual process. Both “-shares” and “-users” can be implemented using the “-all” command line argument.<br><br>
nullinux: _python nullinux.py -users 192.168.1.1_<br>
nullinux: _python nullinux.py -all 192.168.1.1_
<br><br>
## Example Usage
_NOTE:_ This video utilizes the previously release nullinux 3.5 version.<br>
See the [Getting Started page](https://github.com/m8r0wn/nullinux/wiki/Getting-Started)<br><br>
OR [watch](https://www.youtube.com/watch?v=5WAqgRpgpTk) nullinux in action below:<br>
<br>
[![nullinux](https://img.youtube.com/vi/5WAqgRpgpTk/0.jpg)](https://www.youtube.com/watch?v=5WAqgRpgpTk)<br><br>

## Contributions:
Have improvements or new features for nullinux? Let me know:<br>
m8r0wn23@gmail.com