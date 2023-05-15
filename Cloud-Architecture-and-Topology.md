# Architecture and Topology

Our cloud architecture is designed as a multi-layered structure that enables organizations to build scalable and secure applications on AWS. 

### Layer 1: AWS Identity and Access Management (IAM)

  - When users sign into the service, they encounter the first layer of the architecture, which is AWS IAM. IAM grants them access to the stack of AWS services based on their permissions.

### Layer 2: AWS Guard Duty

  - The second layer of security is provided by AWS Guard Duty, which monitors services such as EC2, S3 Bucket, and VPC. If any security protocol is violated, it reports to AWS Cloudwatch.

### Layer 3: AWS Virtual Private Cloud (VPC)

  - The third layer is AWS VPC, which provides a secure and isolated environment for AWS resources to run in. VPC enhances security by providing a private subnet that further strengthens security by connecting the user and the Windows Server DC via a private VPN tunnel.

### Layer 4: AWS Cloudtrail

  - In the fourth layer, AWS Cloudtrail provides security governance and compliance, as well as monitoring and logging activity stored in AWS S3 buckets for auditing by third-party services like Splunk.

### Layer 5: AWS Cloudwatch

  - Overseeing all resources in the fifth layer is AWS Cloudwatch, which does real-time monitoring of an array of metrics, including CPU usage, Latency, Request to Error count, and more. If any of these metrics meet a criteria that qualifies as out of the ordinary, it will trigger AWS Lambda functions to prevent security threats or runaway usage. An AWS Lambda function can be used to cut connections in case of bad actors.

This architecture is designed to be scalable, secure, and flexible, providing your organization with the tools they need to host your applications in a reliable and efficient manner.

