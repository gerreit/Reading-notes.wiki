Reading
[AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)

* Explain the levels of abstraction in AWS to someone without a technical background.
> The higher the abstraction level in AWS the more hands off or focused the program is. The lowest layer is bare metal which is AWS just giving your computer a OS to run, and the highest level (lambda) is a hands off place to upload code and AWS figures out the rest

* What are the control plane and data plane responsible for in container abstraction?
> control plane exposes the API and interfaces to define, deploy, and lifecycle containers. Data plane provides resources like memory so the stuff can actually run

* Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
> Lambda is in the function layer of AWS asbstraction and it does not need be tracked, you can upload your code and it will figure out the rest. It also integrates with other AWS services