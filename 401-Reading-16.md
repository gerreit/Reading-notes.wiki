Reading
[Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)

* What were the three commands used for the attack?
> Get Credentials (self explanatory), List buckets (list all folders and file), Download files 

* What misconfiguration of AWS components allowed the attacker to access sensitive data?
> The attacker identified a misconfigured WAF that enabled accessing the corresponding AWS EC2 instance/
ECS task *metadata* using Server-side Request Forgery (SSRF) and call the metadata service endpoint using
http://169.254.169.254/iam/security-credentials command
The endpoint must have returned a role (according to the indictment ‘*****-WAF-Role’)
I copied and pasted since im not entirely sure what this means, this link explains it more but still lost 
https://portswigger.net/web-security/ssrf 

* What are two of the AWS Governance practices that could have prevented such attack?
> Make sure to abide by rule of least privelege so any future attackers cant use any IAM account to access the entirety of the AWS buckets, and make sure to make an allow list of known IPs and Endpoints so new ones cant access it