## Dependencies
nullinux has been developed and tested on the Kali Linux operating system. However, any Linux distribution with Python 3 and the smbclient package is capable of running nullinux. This tool does allow backwards compatibility with Python 2.7, however, the setup.sh script is designed for Python3 usage:

## Download & Install
```bash
git clone https://github.com/m8r0wn/nullinux
cd nullinux
sudo chmod +x setup.sh
sudo ./setup.sh
```

## Usage
See the [Example Usage](https://github.com/m8r0wn/nullinux/wiki/Example-Usage) page for nullinux output and more<br>

                   nullinux | v.5.1
        -----------------------------------
    SMB null-session enumeration tool to gather OS,
    user, share, and domain information.
    
    usage:
        python3 nullinux.py -users -quick DC1.Domain.net
        python3 nullinux.py -all 192.168.0.0-5
        python3 nullinux.py -shares -U 'Domain\User' -P 'Password1' 10.0.0.1,10.0.0.5
    
    positional arguments:
      targets                     Target server

    optional arguments:
      -h, --help                  show this help message and exit
      -u USERNAME, -U USERNAME    Username
      -p PASSWORD, -P PASSWORD    Password
      -v                          Verbose output
      -shares                     Enumerate shares
      -users                      Enumerate users
      -a, -all                    Enumerate shares & users
      -q, -quick                  Fast user enumeration (use with -users or -all)
      -r RID_RANGE                Set Custom RID cycling range
