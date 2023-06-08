Reading
[Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

* Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
> Authentication is prove you are who you say by using a password or something. Think of entering in your PIN before doing anything to your bank account, Authorization is what your allowed to do. If you every try to go into an employees only section of a store while not being an employee and you get in trouble its because you dont have the authorization. Accounting is saying what the user did while doing network resources. Your browser history is accounting the sites you visited on that browser

* What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
> Use a local database as a backup

* What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
> User provides credentials ---> ACS checks credentials to see if user can access resources ---> gets resources or doesnt get resources


[RADIUS Concepts](https://archive.is/27Y19)

* What are the benefits of using RADIUS (Remote Authentication Dial in User Service) for authentication and authorization?
> All users profiles are in a central location, makes it more secure by providing a single network point, and can keep network statistics of all users

* What is RADIUS and what does it stand for?
> Remote Authentication Dial in User Service is a client-server protocol and software that enables remote access servers to communicate with a central server to authenticate dial-in users and authorize their access to the requested system or service

* Research: What encryption algorithms does RADIUS use?
> MD5 hashing algorithm 