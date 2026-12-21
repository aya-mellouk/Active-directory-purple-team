# Bloodhound
BloodHound is a graph database analysis platform built on Neo4j. Every object in Active Directory becomes a node. Every relationship between those objects (group membership, ACL permissions, session data, trust relationship)  becomes a directed edge connecting those nodes. An attacker doesn’t need to own an account that directly has Domain Admin rights. They need to find a chain of relationships that leads to an account with those rights. BloodHound’s graph queries find those chains automatically, even when the chain spans five or six intermediate steps that no human would trace manually.
BloodHound sees your Active Directory the same way an attacker does: not as a list of users and permissions, but as a web of relationships where any single misconfig can create a highway to doamin compromise.

This quickstart guide walks you through installing BloodHound Community Edition (BloodHound CE) using the BloodHound CLI (BH-CLI), which is a wrapper around Docker Compose.
[bloodhound documentation](https://bloodhound.specterops.io/get-started/quickstart/community-edition-quickstart)

## SharpHound: The Data Collector
SharpHound is the official collector for BloodHound CE. It’s a compiled C# binary that runs on a domain-joined Windows machine, queries Active Directory through LDAP, and packages the results into a zip file you upload to BloodHound.
note: Many AV and EDR products have signatures for SharpHound on disk.

```
SharpHound.exe -c All --zipfilename results.zip
```
This command collects comprehensive Active Directory information, including group memberships (including nested groups), ACLs and object permissions (GenericAll, GenericWrite, WriteDacl, Owns, etc.), active user sessions, local group memberships and administrator privileges, GPO links, domain and forest trusts, and Kerberos delegation configurations (unconstrained, constrained, and resource-based constrained delegation).

