# Pass the hash attack

## What is it?
The Pass-the-Hash Attack is a technique that allows an attacker to authenticate as a user that they obtained hash without needing to obtain the user’s actual password, bypassing traditional authentication methods.

## attack steps : 
1. extract credentials and ntlm hashes using secretsdump or result from dcsyn and credentials dumping

<img width="808" height="306" alt="image" src="https://github.com/user-attachments/assets/65317b79-150d-4a9a-b1ea-fd53d8cff135" />

2. organize the users and hashes into a usable format

<img width="401" height="67" alt="image" src="https://github.com/user-attachments/assets/1a01f426-ad1f-42c6-b1de-462fa53a95d6" />

3. validate the hash across the lab, it tells us, per host, whether that hash grants access and whether it's local admin (`(Pwn3d!)` in the output)
```
nxc smb 192.168.75.162 -u users.txt -H nxc_hashes.txt --continue-on-success
```

<img width="778" height="256" alt="image" src="https://github.com/user-attachments/assets/81ceebf7-3062-439b-9285-b64d6e1d34d9" />

on the workstation:

<img width="793" height="102" alt="image" src="https://github.com/user-attachments/assets/f810b305-cf27-4e46-84d2-fc7cbd080c9e" />

4. These accounts have local administrator privileges on the target so we can use psexec to execute commands remotely using the ntlm authentication and the account hash

   <img width="762" height="402" alt="image" src="https://github.com/user-attachments/assets/3527b418-f36d-4220-ac86-4d467fd72a6c" />

## Key takeaways

- Pass-the-Hash (PtH) lets an attacker authenticate as a user by replaying their **NTLM hash** directly  no need to know or crack the cleartext password.
- Requires a prior local compromise (SYSTEM or `SeBackupPrivilege` to dump the SAM, or LSASS memory) to obtain the hash — not an initial access vector by itself.
- Main driver at scale: **shared local admin passwords** across machines (no LAPS), one hash dump unlocks every other host using the same local admin credentials.
- Mapped to **MITRE ATT&CK T1550.002** (Use Alternate Authentication Material: Pass the Hash).
