
# Golden ticket attack

# What is it?

It is a domain persistence attack where a threat actor who has stolen the **krbtgt account's NTLM hash** uses it to create fake Ticket Granting Tickets (TGTs). Every TGT in the domain is signed and encrypted using the krbtgt key, so a forged ticket looks exactly like a real one, the domain trusts it blindly.

The attacker puts a fake **PAC (Privilege Attribute Certificate)** inside the ticket, claiming the user belongs to privileged groups (like Domain Admins). This fake ticket can then be loaded into a session, letting the attacker act as a highly privileged user across the whole domain , without ever needing a real password or valid credentials.

note: `krbtgt` is a default account created automatically when a domain is set up. It can't be disabled or deleted, and its key is used to sign/encrypt every TGT in that domain.

## attack steps:
1. Steal the krbtgt NTLM hash using **DCSync** or by pulling it from **NTDS.dit**.
2. Find the domain SID.

```
lookupsid.py -hashes "ffffffffffffffffffffffffffffffff:$NT_HASH" "$DOMAIN/$USER@$DC_HOST"
```

<img width="797" height="120" alt="image" src="https://github.com/user-attachments/assets/5dcf6c1a-e458-483f-a510-23c9501b339e" />

3.  Build the Golden Ticket using **Mimikatz** (Windows) or **Impacket's ticketer.py** (Linux).

   <img width="796" height="262" alt="image" src="https://github.com/user-attachments/assets/9913c7bf-97f6-4a4d-a9ff-0525931f9739" />

4.  inject the ticket (Once a ticket is obtained/created, it needs to be referenced in the `KRB5CCNAME` environment variable for it to be used by others tools.)

  <img width="413" height="70" alt="image" src="https://github.com/user-attachments/assets/907c9a31-7830-49be-b1ca-c16b95eb9c3d" />

<img width="598" height="190" alt="image" src="https://github.com/user-attachments/assets/c790bd9d-fd25-40a5-a1a7-f253c5daa0ce" />

## Key takeaways

- It is **not an initial access vector**: it requires prior compromise (DCSync rights or a dumped `NTDS.dit`) to steal the krbtgt hash.
- Mimikatz defaults to a **10-year ticket lifetime** (vs ~10h for a legitimate TGT), making it a strong detection signal.
- The forged ticket stays valid even if the impersonated user changes their password, since everything relies on the krbtgt key.
- Mapped to **MITRE ATT&CK T1558.001** (Steal or Forge Kerberos Tickets: Golden Ticket).
