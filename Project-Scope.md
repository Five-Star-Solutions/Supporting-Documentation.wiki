# Project Scope

### <u> Problem Domain </u>

* Your team has been contracted to improve the cybersecurity processes and systems for a client company, focusing on logging, monitoring, and detecting of malicious activity on cloud infrastructure.

### <u> Scope </u>

* Five Star Solutions has reviewed the client’s needs and is ready to deploy a secure cloud architecture to meet them. The team's focus is to create a secure environment for the employees and safe transactions for the company’s customers. The team will accomplish this by implementing proper permissions for the employees, and setup servers that are up to standard with industry security policies and procedures, as well as shielding PII and PCI behind layers of secure networks. 

  Five Star Solution will make sure all cloud traffic is being monitored for usage, security compliance, error handling, threat protection, and runaway services by setting up boundaries and automating alerts, triggers, and remedial actions. Furthermore, cloud activity will be logged and stored for security analysis, incident response, and auditing.

### <u> MVP’s </u>

**IAM**
* Proper IAM best practices must be implemented for the root account
* Proper IAM for all team members must be implemented using AWS best practices


**Server Hardening and Data Protection**
* CIS-compliant Windows Server DC hosted on a private subnet of a VPC and accessible only via VPN tunneling
  * Data needs to be encrypted at rest and encrypted in transit
  * Deploy Sysmon to generate security-relevant system logs
* CIS-compliant Data Server
  * Linux server instance containing PII and PCI data
  * Data needs to be encrypted at rest and in transit

**SIEM / Log aggregation system**
* Splunk, CloudWatch, Elastic Stack
* Configured to ingest event logs in real-time from key assets including EC2 instances
* Show an attack TTP, the attack must incorporate a Python script using a new library you have yet to work with.
* The attack should trigger an event that gets ingested by the SIEM solution

**Cloud Monitoring**
* Capture traffic for the client to demonstrate how the attack TTPs would be detected in the AWS Cloud using VPC Flow Logs and any additional automation necessary
* An AWS Lambda function triggering a relevant response to a detected threat (this fulfills the requirement for a shell script)
* Monitor for threat activity in your AWS environment
* Monitor Security Logs for failed SSH attempts on your instances

**Novelty**
* Challenge yourselves to implement a novel tool, system, or technique not demonstrated or performed during lab time in term 1 of your Ops 401 class.

### <u> Streach Goals </u>
