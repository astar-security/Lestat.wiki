# Check for leaked NTLM
This step is OPTIONAL. It only permit to add new compromised accounts to your input file, based on the presence of their NTLM hashes in the huge HaveIBeenPwned hashes list.  
Their passwords will remain unknown.  

Assuming that you downloaded and sanitized the haveIBeenPwned NTLM list (see [here](https://github.com/astar-security/Lestat/wiki/GetWordlists#wl_haveibeenpwned)), you can run the following:  

Look for presence of users in the HaveIBeenPwned list:  
```
python3 LesterTheLooter.py --verbose <HASHES_FILE> <HAVEIBEENPWNED_LIST>
```
Look only for users not already cracked by john:
```
python3 LesterTheLooter.py --john <JOHN_RESULT_FILE> <HASHES_FILE> <HAVEIBEENPWNED_LIST>
```
Append those users to the same john result file:
```
python3 LesterTheLooter.py --john <JOHN_RESULT_FILE> -w <JOHN_RESULT_FILE> <HASHES_FILE> <HAVEIBEENPWNED_LIST>
```