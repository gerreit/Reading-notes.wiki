Reading
[Understanding SQL Injection, Identification and Prevention](https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1/)

* What is SQL injection?
> SQL injection is inputting SQL commands into a website to see if you can pull info from the database 

* Can you give an example of how a hacker could use SQL injection to gain unauthorized access?
> hacker can type in a command (i think the example from one of the labs was 1=1 or something) to pull all login info from a database

* What are some ways to prevent SQL injection attacks on a web server?
> input sanitization will prevent any characters used in SQL commands from being accepted like it will ignore characters like < or } 