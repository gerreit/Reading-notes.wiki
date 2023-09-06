Reading
[What is Mimikatz?](https://www.varonis.com/blog/what-is-mimikatz/)

* Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
> Pass the hash, pass the ticket, overpass the hash (pass the key), kerberoast golden tickets, Kerberroast ticket, pass the cache. Pass the ticket is really simple, windows stores passwords in what they call a ticket and passing the ticket is just stealing the info from the ticket. For pass the hash windows stores password in a NTLM hash and take the exact hash string (no deciphering) to try and log in

* What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.
> Restrict admin privileges, disable password caching, turn off debug privileges, configure additional local authority protection. Restricting admin privileges makes it harder for any attackers to potentially get into an account that hash admin privileges so they cant do things like loot in the hashes file. Mimikatz can exploit debugging in windows so turning off debug privileges reduces the attack area