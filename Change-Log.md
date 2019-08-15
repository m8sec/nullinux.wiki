### nullinux v5.4.0
* Refactored code
* Enhance CMD Args
* Output formatting
* Edit documentation

### nullinux v5.3.2
* Utilize ipparser module for extracting target addresses at the command line
* Update setup.sh file

### nullinux v5.3.0
* Added threading to RID cycling

### nullinux v5.2
* Added the ability to set custom RID cycling ranges

### nullinux v5.1
* Made code Python 2/3 compatible to delete second branch.
* Minor fixes to code formatting and command line args.

### nullinux v5.0
* Convert code to Python3.
* Only show shares successfully enumerated, unless the -v (verbose) option is used.
* Improve parsing command line arguments with argparse.
* Changes to help menu associate with argparse.

### nullinux v4.0
* The original python code was revised to be more efficient and changed the way output from the Samba commands are parsed.
* setup.sh script added to verify required packages are installed on the machine.
* Output formatting.
* Being that the port scanning feature in v3.5 was mostly used for target validation, the port scanning feature has been replaced with a smbclient timeout. 
* Command line options have been modified to be more user friendly.
* nullinux v4.0 added the "-quick" option to the command line arguments. This option allows for faster enumeration of users by removing the bruteforce methods of: enumerating known users, enumerating the LSA, and RID cycling. 
