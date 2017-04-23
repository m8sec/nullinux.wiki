## Compatibility
nullinux has been developed and tested on the Kali Linux operating system. However, any Linux distribution with Python 2.7, Python's Scapy module, and the Samba package is capable of running nullinux.

## Download
In the Linux terminal type:
- git clone https://github.com/m8r0wn/nullinux<br>
- chmod 755 nullinux/nullinux.py
- and begin scanning!

OR get the zip file [HERE](https://github.com/m8r0wn/nullinux/archive/master.zip)

## Enumerating OS Information

    ~/nullinux# ./nullinux.py -v 192.168.2.30-33
    
    Starting nullinux v3.0 | 07-12-2016 07:45
    [+] Port scanning targets
        + 192.168.2.30 : 139 Open
        + 192.168.2.30 : 445 Open
        + 192.168.2.31 : 139 Open
        + 192.168.2.31 : 445 Open
        + 192.168.2.32 : 139 Open
        + 192.168.2.32 : 445 Open
        + 192.168.2.33 : 139 Open
        + 192.168.2.33 : 445 Open

    [+] 192.168.2.30: Domain=[WORKGROUP] OS=[Windows 7 Enterprise 7601 Service Pack 1] Server=[Windows 7 Enterprise 6.1]
    [+] 192.168.2.31: Domain=[WORKGROUP] OS=[Windows 7 Enterprise 7601 Service Pack 1] Server=[Windows 7 Enterprise 6.1]
    [+] 192.168.2.32: Domain=[WORKGROUP] OS=[Windows 7 Enterprise 7601 Service Pack 1] Server=[Windows 7 Enterprise 6.1]
    [+] 192.168.2.33: Domain=[WORKGROUP] OS=[Windows 7 Enterprise 7601 Service Pack 1] Server=[Windows 7 Enterprise 6.1]


## Enumerating Directories from a server
    ~/nullinux# ./nullinux.py -U Admin -P Password123 --enumshares 192.168.1.9
    
    Starting nullinux v3.0 | 07-12-2016 08:01
    [+] Port scanning targets
    
    
    [+] 192.168.1.9: Domain=[WORKGROUP] OS=[Windows 7 Enterprise 7601 Service Pack 1] Server=[Windows 7 Enterprise 6.1]
        [*] Enumerating shares for 192.168.1.9
              	Sharename       Type      Comment
              	---------       ----      -------
            + 	ADMIN$          Disk      Remote Admin
            + 	C$              Disk      Default share
            + 	IPC$            IPC       Remote IPC
    
        [*] Enumerating Directory for 192.168.1.9 @ IPC$
            - NT_STATUS_ACCESS_DENIED listing \*
    
        [*] Enumerating Directory for 192.168.1.9 @ ADMIN$
            +   .                                  DA
            +   ..                                 DA 
            +   Downloaded Program Files            D 
            +   notepad.exe                         A 
            +   security                            D 
            +   system                              D
            +   system.ini                          A
            +   System32                            D
            +   SysWOW64                            D
            +   Temp                                D
    
    
        [*] Enumerating Directory for 192.168.1.9 @ C$
            +   $Recycle.Bin                      DHS
            +   Documents and Settings            DHS
            +   Drivers                            DA
            +   inetpub                             D
            +   Intel                               D
            +   PerfLogs                            D
            +   Program Files                      DR
            +   Program Files (x86)                DR
            +   ProgramData                        DH
            +   Python27                            D
            +   SysQL                               D
            +   System Volume Information         DHS


## Enumerating User Accounts
    ~/nullinux# ./nullinux.py --enumusers 10.0.0.5
    
    Starting nullinux v3.0 | 07-12-2016 08:12
    [+] Port scanning targets
    
    [*] Gathering Domain information
        +Domain Name: WORKGROUP
        +Domain SID: S-1-5-21-0123456789-0123456789-1234567
    
    [+] 10.0.0.5: Domain=[WORKGROUP] OS=[Windows 7 Enterprise 7601 Service Pack 1] Server=[Windows 7 Enterprise 6.1]
    
        [*] Enumerating users for 10.0.0.5 through querydispinfo:
            + localadmin
    
        [*] Enumerating users for 10.0.0.5 through enumdomusers:
            + localadmin
            - user:[guest-disabled] rid:[0x1f5]
    
        [*] Enumerating users for 10.0.0.5 through Local Security Authority
            + Remote Desktop Users                (Network/Local Group)
            + Users                               (Network/Local Group)
            + Administrators                      (Network/Local Group)
            - COMPUTERNAME\guest-disabled (1)
            + user1
            + user2
            + user3
            + user4
            + user5
            + user6
            + LOCAL SERVICE                       (Network/Local Group)
            + SYSTEM                              (Network/Local Group)

        [*] Trying known usernames for 10.0.0.5
            + Administrator
            + Guest
            + krbtgt

        [*] Starting RID cycling for 10.0.0.5
            + Administrator
            + Guest
            + krbtgt

        [*] Enumerating users by group memebership for 10.0.0.5
            [+] Group: None
                + localadmin
                - COMPUTERNAME\guest-disabled
    
    [*] Found 10 USER(S) and 1 GROUP(S) for 10.0.0.5
    [*] Generating user list nullinux_users.txt
    [+] File complete
    [*] Closing

