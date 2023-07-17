Reading
[Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)

[What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

* You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
> authenticating and encrypting files will help prevent people who shouldn't see some files not be able to read them, you can use hashing to generate a code that you can use to double check the files are correct, A high availability cluster (which is a bunch of hosts that act together as a single system, reminds me of the RAID stuff) 

* Explain how hashing verifies data integrity using non-technical terms.
> your file generates an algorithm, and if you download that file it should generate an identical hash. If its not identical then something messed up 

* How is hashing and encryption different?
> Hashing helps prove file integrity, while encryption ensure file confidentiality 