## nullinux

**nullinux** - is an internal penetration testing tool for Linux to identify and enumerate users, shares, operating system, and domain information via SMB. If no username and password are provided, nullinux will attempt to connect to the target using an SMB null session. nullinux acts as a wrapper around the Samba tools providing formatted output that can be directly implemented in further exploitation of the network. Some key benefits are:

1. **Enumerate Multiple Hosts at Once**<br>
 nullinux provides several options for enumerating users and shares from multiple hosts. Although this can be completed with other tools using a bash loop, nullinux simplifies this process.
    ```bash
    x=0;until [ $x -eq “3” ]; do enum4linux 192.168.1.$x; ((x++)); done
    ```
    or
    ```bash
    python nullinux.py -all 192.168.1.1-5
    python nullinux.py 192.168.1.1,192.168.1.7
    ```

2. **Creates a user.txt file** <br>
By using the command line argument “-users”, nullinux will attempt to enumerate users through all available options and display the results on screen. nullinux will compile all users collected during enumeration into a single .txt file, free of duplicates. This nullinux_user.txt file can then be used for password spraying or other internal attacks.<br><br>
Nullinux can also be set to use non-invasive or lengthy techniques to enumerate users through the "-quick" option. This will perform a quick enumeration of users leaving out brute force options such as known usernames, rid cycling, and enumerating the LSA.



3. **Dynamically enumerates shares**<br>
The command line argument “-shares” will attempt to enumerate all available shares on the host and automatically attempt to enumerate the directory of each share found. Simplifying what used to be a very manual process. Both “-shares” and “-users” can be implemented together using the “-all” command line argument.
    ```bash
    python nullinux.py -shares 192.168.1.1
    python nullinux.py -all 10.0.0.1
    ```
<br>

## nullinux v4.0, What Changed?

* The original python code was revised to be more efficient and changed the way output from the Samba commands are parsed.
* setup.sh script added to verify required packages are installed on the machine.
* Output formatting.
* Being that the port scanning feature in v3.5 was mostly used for target validation, the port scanning feature has been replaced with a smbclient timeout. 
* Command line options have been modified to be more user friendly.
* nullinux v4.0 added the "-quick" option to the command line arguments. This option allows for faster enumeration of users by removing the bruteforce methods of: enumerating known users, enumerating the LSA, and RID cycling. 
