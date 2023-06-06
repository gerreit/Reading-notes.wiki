Reading
[Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

* What is the main purpose for implementing NAT on a network?
> multiple devices can access the internet through one address

* At what layer of the OSI model does NAT happen?
> Layer 4

* What happens to packets when NAT runs out of addresses in the pool of available IPs?
> The packets are dropped and a ICMP unreachable packet is sent to the destination

* What disadvantage does using NAT pose for routers?
> Some applications wont work right, makes IPsec more difficult, 