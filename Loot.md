# Loot

Most of the time, I just want to get the goodies: The SAM database of local users and a dump of the lsass service which contains passwords, hashes and tickets. Fortunately, because of the amazing [pypykatz](https://www.reuters.com/article/us-china-health-thailand-idUSKBN1ZW0GQ), we can transfer the raw data to our attacker machine and extract these things there.

Microsoft aggressively defends the lsass process these days, going so far as putting the dump file into quarantine and denying access to the process even for SYSTEM, so good luck there.