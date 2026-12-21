# Bloodhound
BloodHound is a graph database analysis platform built on Neo4j. Every object in Active Directory becomes a node. Every relationship between those objects (group membership, ACL permissions, session data, trust relationship)  becomes a directed edge connecting those nodes. An attacker doesn’t need to own an account that directly has Domain Admin rights. They need to find a chain of relationships that leads to an account with those rights. a real attacker gain initial access to the domain use this tool instead of manual enemuration, Follow the shortest path to Tier 0 and Use Domain Admin to push ransomware everywhere at once, or to quietly exfiltrate for months.
BloodHound sees your Active Directory the same way an attacker does: not as a list of users and permissions, but as a web of relationships where any single misconfig can create a highway to doamin compromise.

note: BloodHound is a defensive auditing tool that happens to also be an offensive one. The graph is neutral; only the intent differs.

This quickstart guide walks you through installing BloodHound Community Edition (BloodHound CE) using the BloodHound CLI (BH-CLI), which is a wrapper around Docker Compose.
[bloodhound documentation](https://bloodhound.specterops.io/get-started/quickstart/community-edition-quickstart)

## SharpHound: The Data Collector
SharpHound is the official collector for BloodHound CE. It’s a compiled C# binary that runs on a domain-joined Windows machine, queries Active Directory through LDAP, and packages the results into a zip file you upload to BloodHound.
note: Many AV and EDR products have signatures for SharpHound on disk.

```
SharpHound.exe -c All --zipfilename results.zip
```
This command collects comprehensive Active Directory information, including group memberships (including nested groups), ACLs and object permissions (GenericAll, GenericWrite, WriteDacl, Owns, etc.), active user sessions, local group memberships and administrator privileges, GPO links, domain and forest trusts, and Kerberos delegation configurations (unconstrained, constrained, and resource-based constrained delegation).

# Navigating BloodHound
In the BloodHound CE web interface, click the upload button and select your zip file.
BloodHound CE ships with pre-built queries that answer the most important red team questions immediately. Access them through the “Cypher” search panel or the pre-built query list.
- **Kerberoastable Members of High Value Groups:**
  
  <img width="525" height="48" alt="image" src="https://github.com/user-attachments/assets/335f7e21-aea9-4db1-b487-66477f4aef72" />
  
- **AS-REP Roastable Users:**

  <img width="601" height="155" alt="image" src="https://github.com/user-attachments/assets/e93b0028-49cd-42d4-81b1-f781274a8e72" />

- **Principals with DCSync Rights:**

 <img width="581" height="202" alt="image" src="https://github.com/user-attachments/assets/03910dfe-6423-4dd5-b28e-c1a67aaa5946" />

- **Domain admins:**

 <img width="608" height="150" alt="image" src="https://github.com/user-attachments/assets/cb333ff1-4e3d-4b0f-94cf-e8dbb3c48236" />


  

  

