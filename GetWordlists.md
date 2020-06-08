# Get the wordlists
To perform robustness analysis, lestat refers to several wordlists you must download or generate.

## wl_0_company_name.txt
Just write the name of your company (lowercase) into a file:
```
echo Samsung > wl_0_company_name.txt
```
because France is France, you could also put the digits of your Postal ZIP code. Lestat will check substring, so if you put "apple31" in your file, "Apple" password will be caught. 

## wl_0_top10.txt
Is a simple wordlist with the ten most common passwords, can be found here : https://github.com/astar-security/Lestat/tree/master/wordlists  
Note that Lestat will check substrings of that wordlist, so `1234` will be caught by `123456789`.

## wl_1_top1000.txt
Is a simple wordlist with the 1000 most common passwords, can be found here : https://github.com/astar-security/Lestat/tree/master/wordlists  

## wl_1_company_context_related.txt
For this one, you need to write words (lowercase) related to the context of your company into a file (words.txt) and we will "mangle" them.  
For example, if your company is Boeing, you should put at least:
```
boeing
seattle
chicago
plane
777
747
```
etc. etc.  
Then, you have to transform that list to include all the variation: Uppercase, l33tspeak, suffix, prefix, etc.  
One way to do that is to use `rsmanger` or `john --rules`, but we provide our homemade mangler `asmangler`.  
It's quite a python fork of rsmagnler, but it computes each two words permutation instead of all the permutation (which drastically limit the number of words):
```
python3 asmangler -f words.txt > wl_1_company_context_related.txt
```
Here is an extrct of what you will find in the "mangled" result:
```
BOEINGplane2K19?
boe1ngsea77le!
boe7472k13!
Bo3ingadmin$
sysP!@NE77?
```

## wl_2_top1M.txt
Is a simple wordlist with the one million most common passwords, can be found here : https://github.com/astar-security/Lestat/tree/master/wordlists  

## wl_3_all_common.txt
Get a large list of common passwords.  
https://github.com/danielmiessler/SecLists/tree/master/Passwords should help you. You should also user rsmangler/john over them to have the permutations (rockyou wordlist could be a good starting point).  
The wordlist used by the developer of Lestat is available here: [SOON]

## wl_3_locale_common.txt
Get a list of common passwords in your language. You should also user rsmangler/john over them to have the permutations.  
https://github.com/danielmiessler/SecLists/tree/master/Passwords this repository should help you to find good ones.  
The wordlist (french) used by the developer of Lestat is available here: [SOON]

## wl_haveibeenpwned.txt
This one is OPTIONAL.  
It is only needed of you ant to use the `LeakTheWeak` extension.  
Must be downloaded here: https://downloads.pwnedpasswords.com/passwords/pwned-passwords-ntlm-ordered-by-hash-v5.7z  
Once the wordlist is downloaded and unziped, you need to epurate it to only keep the NTLM hashes. One method is:
```
cut -d : -f1 HAVEIBEENPWNED_FILE > wl_haveibeenpwned.txt
```

