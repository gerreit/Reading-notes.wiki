Reading
[What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

Videos
[AWS re:Inforce 2019: Threat Detection on AWS: An Introduction to Amazon GuardDuty (FND216)](https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)

* What are some of the IoCs that GuardDuty can detect?
> trying to obscure logs, talking to known malicious IPs (for example a C2 server in India), unusual api calls and more

* What are some of the data sources which GuardDuty can use?
> VPC Flow logs, DNS logs, CloudTrail events

* How does GuardDuty use access behavior to spot potential malicious activity?
> GuardDuty uses an algorithm to spot unknown or new threats