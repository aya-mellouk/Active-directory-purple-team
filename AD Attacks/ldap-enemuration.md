# Ldap enemuration
## What is ldap?
LDAP (Lightweight Directory Access Protocol) is a protocol used to access and manage directory information, such as users, computers, groups, and permissions in Active Directory. Enemurating ad using this protocol is considered legetimite by security tools.

## Context
- ldapsearch is is a command-line tool used to query an LDAP directory and retrieve information stored in it.
- A compromised domain account is used to authenticate to the domain controller and perform LDAP queries.
## Basic search
```
ldapsearch -x -H ldap://<DC_IP> -D “USER@DOMAIN” -w PASSWORD -b “BASE_DN” “(FILTER)” ATTRIBUTES
```
## Enemurating admins users
```
ldapsearch -x -H ldap://DC-ip \  
-D 'malak@domain.local' -W \  
-b 'DC=domain,DC=local' \   "(&(objectCategory=user)(adminCount=1))" sAMAccountName
```
<img width="767" height="255" alt="image" src="https://github.com/user-attachments/assets/2fb1c4fc-b12d-4185-ab3c-a5c814997b53" />

## Enemurating users
```
ldapsearch -x -H ldap://DC-ip \  
-D 'malak@domain.local' -W \  
-b 'DC=domain,DC=local' \  
'(objectCategory=person)' sAMAccountName |  
grep '^sAMAccountName:' |  
awk '{print $2}' > users.txt
```
this ldap command enemurate users in the domain and stores it in a file that can be used later for attacks such as password spraying.

<img width="298" height="355" alt="image" src="https://github.com/user-attachments/assets/b74426f0-8d74-4a26-9203-b023e060d2b4" />

## Accounts with SPN
```
ldapsearch -x -H ldap://DC-IP \
-D 'username@domain.local' \
-W \
-b 'DC=domain,DC=local' \
'(servicePrincipalName=*)' \
sAMAccountName servicePrincipalName
```
this ldap query shearch for accounts with spn that can be used for kerberoasting

<img width="758" height="327" alt="image" src="https://github.com/user-attachments/assets/22815450-3db5-4a81-a2b2-cf2b8f71c49a" />

## UserAccountControl
It is an attribute that stores an account's configuration as a numerical value which is composed with multiple **flags**, where each flag represents a specific setting (e.g., account disabled, Kerberos pre-authentication not required, delegation enabled). Each flag has a unique numerical value, and several flags can be combined into one number.
Bitwise AND matching rule (1.2.840.113556.1.4.803) to tell Active Directory to check whether the specific flag is enabled, rather than checking whether the entire attribute equals that number. If the flag is present, the account matches the filter.

- Accounts with pre-auth :
 ```
ldapsearch -x -H ldap://DC-ip \
-D 'username@domain.local' -W \
-b 'DC=domain,DC=local' \
'(&(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=4194304))' \
sAMAccountName
```

this query search for account with the Dont-req-preauth enabled, these accounts can be used for as-req roasting attack.

<img width="766" height="248" alt="image" src="https://github.com/user-attachments/assets/3f2c1c79-a6ea-4c58-90ea-7cd75a3943f2" />

- Accounts with unconstrained delegation : 
use 524288 instead of 4194304
this query enemurate objects with the option TRUSTED_FOR_DELEGATION flag enabled 
Unconstrained delegation is dangerous because a compromised server may expose delegated Kerberos credentials

<img width="786" height="251" alt="image" src="https://github.com/user-attachments/assets/0675f7f1-83a6-4fd7-ba57-b8f4b7f86bea" />


## Accounts descriptions
```
ldapsearch -x -H ldap://DC-ip \  
-D 'malak@domain.local' -W \  
-b 'DC=domain,DC=local' \ 
"(objectCategory=user)" sAMAccountName description | grep -i "description"
```
it is common that users may store their password in the description attribute

<img width="801" height="170" alt="image" src="https://github.com/user-attachments/assets/cab6dfb8-aaad-4ca6-b91d-6224095e1dbd" />



















































