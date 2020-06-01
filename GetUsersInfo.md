# Get users info from the domain
Use `ldapdomaindump`:
```
ldapdomaindump -u <DOMAIN>\\<USER> -p <PASSWORD> ldap://<DC_IP>:389
```
The `domain_users.grep` file is the one we will use.