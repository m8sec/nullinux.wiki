## Dependencies
nullinux has been developed and tested on the Kali Linux operating system. However, any Linux distribution with Python 2.7 and the Samba client package is capable of running nullinux. Download and run the setup.sh script to verify all required packages are installed. 

## Download & Install
In the Linux terminal run:

1. git clone https://github.com/m8r0wn/nullinux
2. sudo chmod +x nullinux/setup.sh
3. sudo ./nullinux/setup.sh

## Usage
See the [Example Usage](https://github.com/m8r0wn/nullinux/wiki/Example-Usage) for nullinux output and more<br>

                    nullinux | v4.0
             SMB Null Session Enumeration Tool
    
    Scanning:
        -shares             Dynamically Enumerate all possible
                            shares.
    
        -users              Enumerate users through a variety of
                            techniques.
    
        -quick              Quickly enumerate users, leaving out brute
                            force options. (used with: -users, or -all)
    
        -all                Enumerate both users and shares
    
    Host:
        -U                  Set username (optional)
        -P                  Set password (optional)
    
    More Options:
        -v                  Verbose Output
        -h                  Help menu
    
    Example Usage:
        python nullinux.py -users -quick DC1.Domain.net
        python nullinux.py -all 192.168.0.0-5
        python nullinux.py -shares -U 'Domain\User' -P 'Password1' 10.0.0.1,10.0.0.5
        python nullinux.py 10.0.0.0/24 


