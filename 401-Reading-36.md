Reading
[Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)

* Explain how a cross-site scripting attack works in non-technical terms.
> hacker puts in a script into otherwise safe websites that allows them to login and pretend to be you

* What are the three types of XSS attacks?
> Reflected - comes from current http request,  Stored - comes from websites database,  DOM-Based - vulnerability comes from client side code

* If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
> it depends on the website, if its something like your bank account page, they would be able to do whatever you can do while logged into your bank account

* What are some security controls that can be implemented to prevent XSS attacks?
> encoding - when user data is outputted encode it so it cant be mainpulated as easily, use headers so responses cant be interpreted incorrectly, and can also implement a content security policy