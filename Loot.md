# Loot

Most of the time, I just want to get the goodies: The SAM database of local users and a dump of the lsass service which contains passwords, hashes and tickets. Fortunately, because of the amazing [pypykatz](https://github.com/skelsec/pypykatz), we can transfer the raw data to our attacker machine and extract these things there. PowerHub provides the PowerShell command `Get-Loot`. If everything goes well, passwords and hashes will be shown in the "Loot" tab.

Microsoft aggressively defends the lsass process these days, going so far as putting the dump file into quarantine and denying access to the process even for SYSTEM, so good luck there.