# Data file encryption


## Reading & Resource 
- [Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)
- [What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)
- ChatGPT and Bard

## Why this is important
- Applying the CIA Triad is good because these principles can be applied all over but more specifically to data file encryption, ensuring that sensitive information is kept confidential, and data integrity is maintained while allowing access.  

## You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
1. Confidentiality - I'd make sure the data is encrypted during storage and transportation, along with a strong authentication like 2-factor
2. Integrity - Regularly validate the integrity of the data through audits and monitoring as well as use digital signatures with any transfers for additional integrity. 
3. Use a high availability cluster with active-passive or active=active configuration, and add mitigations for power loss network disruption or other unforeseen events. 

## Explain how hashing verifies data integrity using non-technical terms.
- It is like a fingerprint or wax seal. however with numbers, if anyone tries to tamper with it it will be known when compared to the original.  

## How is hashing and encryption different?
- Hashing creates a virtual seal or fingerprint that someone has touched or opened it. Encryption changes the data into an unreadable format using a key, allowing for it to be reversed by someone with the key. 