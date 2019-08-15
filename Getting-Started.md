## Dependencies
nullinux has been developed and tested on the Kali Linux operating system. However, Debian based Linux distribution with the smbclient tools are capable of running nullinux. 

## Download & Install
```bash
git clone https://github.com/m8r0wn/nullinux
cd nullinux
sudo bash setup.sh
```

## Usage
See the [Example Usage](https://github.com/m8r0wn/nullinux/wiki/Example-Usage) page for nullinux output and more<br>

```
positional arguments:
  target                Target server
optional arguments:
  -h, --help            show this help message and exit
  -v                    Verbose output
Authentication:
  -u USERNAME, -U USERNAME Username
  -p PASSWORD, -P PASSWORD Password
Enumeration:
  -shares               Enumerate shares only
  -users                Enumerate users only
  -q, -quick            Fast user enumeration
  -r, -rid              Perform RID cycling only
  -range RID_RANGE      Set Custom RID cycling range (Default: '500-550')
  -T MAX_THREADS        Max threads for RID cycling (Default: 15)
```
