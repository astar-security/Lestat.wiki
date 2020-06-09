# Cracking passwords with john-the-ripper
## Get the tool
`john-the-ripper` is available in many Linux distributions.  
You can always download it from here: https://github.com/magnumripper/JohnTheRipper/archive/1.9.0-Jumbo-1.zip  

## Using wordlist
This step is OPTIONAL.  
But if you configured the wordlists, you should use them to help cracking the hashes:
```
john --format=nt --wordlist=<WORDLIST_FILE> <HASHES_FILE>
```
Simply run this command with every wordlist file that you have. The results are saved automatically saved by john (don't worry).

## Common way
From [the hashes file you previously got](https://github.com/astar-security/Lestat/wiki/GetTheHash), simply run:  
```
john --format=nt <HASHES_FILE>
```
## LanMan
SOON  
_LanMan cracking can be used to speed the NTLM crack_
