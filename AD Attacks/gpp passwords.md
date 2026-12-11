# gpp passwords

## What is it?

GPP (Group Policy Preferences) is a feature of Active Directory used by administrators to centrally configure and manage domain computers and users.  administrators can Create local administrator accounts, Configure scheduled tasks and Windows services and Configure other system settings..
GPP configurations are stored as XML files inside the SYSVOL shared folder on Domain Controllers. These XML files can contain credentials encrypted in an attribute called `cpassword`.

## Why is it vulnerable?
The vulnerability comes from the way GPP handled passwords.
Passwords were encrypted using AES-256 with a static encryption key publicly documented by Microsoft. [encryption key](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gppref/2c15cbf0-f086-4c74-8b70-1f2fa45dd4be?redirectedfrom=MSDN)

Since SYSVOL is readable by all authenticated domain users, an attacker with a normal domain account could:
1. Access SYSVOL.
2. Search XML files for the `cpassword` attribute.
3. Retrieve the encrypted password.
4. Decrypt it using the publicly known AES key.
