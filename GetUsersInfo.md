# Get users info from the domain
## With ldapdomaindump
Use a domain account:  
```
ldapdomaindump -u <DOMAIN>\\<USER> -p <PASSWORD> ldap://<DC_IP>:389
```
The `domain_users.grep` file is the one we will use.

## With rpcclient
Interesting method because information can be dumped without creds.  
SOON