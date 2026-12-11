# LLMNR poisining

## What is it?

LLMNR Poisoning  is a network attack in which an attacker impersonates a legitimate device by responding to LLMNR name-resolution requests when a computer cannot find a hostname through DNS. The attacker tricks the victim into connecting to their machine, potentially capturing NTLM password hashes, which can later be cracked or used in further attacks.
the vulnerability is that LLMNR dosent require authentification of responses, who answered first is simply beleived.
this attack is widely by hackers and pentesters

<img width="441" height="351" alt="image" src="https://github.com/user-attachments/assets/4e587210-17b5-4f10-ba4e-80738a53a731" />

## Step 1 : 
lunch the tool responder to capture NTLM hashes and specify the network interface to use and wait..

```
sudo responder -I eth0 -dPv
```
note:  to generate the traffic try to access any network location with the victim machine, the attacker respond with his ip to the LLMNR broadcast request, then the victim try to connect to the spoofed service by sending its credentials.

## Step 2 :
 save the received hashes in a file crack them with a cracking tool such as hashcat or save it for other attacks.
 
<img width="561" height="75" alt="image" src="https://github.com/user-attachments/assets/90980c90-6b6d-4dae-9226-d6da3ac86c7e" />

## Key takeaways 
- this attack is wildly used by attackers and pentesters , the attacker just lunches the sniffing tool and waits.
- the success of this attack is mainly due the legitimate feature (LLMNR) that dosent have an authentication mechanism
