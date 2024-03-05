# Pass the Hash with Mimikatz


## Reading & Resources 
- [What is Mimikatz?](https://www.varonis.com/blog/what-is-mimikatz/)

- Google, Chatgpt, Claude, Gemini

## Why this is important
- Mimikatz exposes common techniques used by attackers to steal credentials and escalate privileges in windows.

## Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
1. Pass-the-hash: This technique involves using the NTLM hash of a user's password to authenticate as that user without knowing the actual password. Mimikatz can extract these hashes from memory and use them to authenticate to other systems.

2. Pass-the-ticket: In this technique, Mimikatz can extract Kerberos tickets from memory, allowing an attacker to impersonate a user and access resources as that user without knowing their password.

3. Overpass-the-hash (pass-the-key): Mimikatz can obtain a unique key from a domain controller, which can be used to impersonate a user and escalate privileges.

4. Kerberoast golden tickets: Mimikatz can create a "golden ticket" which is a Kerberos ticket granting ticket (TGT) that grants arbitrary access to a domain controller as any user, including domain administrators.

5. Kerberoast silver tickets: Mimikatz can create a "silver ticket" which is a Kerberos ticket that grants access to specific services on the network without the need for the user's password.

6. Pass-the-cache: This technique involves extracting cached login data from Mac/UNIX/Linux systems, allowing an attacker to authenticate to these systems without knowing the actual password.

## What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.
1. Restrict admin privileges: By limiting admin privileges to only users who need them, you reduce the likelihood of attackers gaining access to sensitive credentials and escalating privileges.

2. Disable password-caching: Windows caches password hashes that were recently used, making them a target for Mimikatz. By disabling this feature or configuring it to cache zero recent passwords, you make it harder for attackers to obtain credentials.

3. Turn off debug privileges: Debugging privileges can be exploited by Mimikatz to gain access to sensitive system information. Disabling debug privileges for non-essential users reduces the attack surface for Mimikatz.

4. Configure additional local security authority (LSA) protection: Upgrading to Windows 10 or implementing additional LSA protection measures can help mitigate the types of authentication attacks that Mimikatz enables, reducing the risk of compromise.