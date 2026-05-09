# Cloud & DevOps Basics Interview Questions

---

## Core Concepts

1. What is the difference between IaaS, PaaS, and SaaS cloud service models?
2. What is the difference between a public cloud, private cloud, and hybrid cloud deployment model?
3. What is an EC2 instance in AWS, and how does it compare to a traditional physical server?
4. What is the purpose of an AWS Security Group, and how does it differ from a Network ACL?
5. What is the difference between an AWS EBS volume and an instance store volume?
6. What is the purpose of an IAM role in AWS, and how does it differ from an IAM user?
7. What is the difference between vertical scaling and horizontal scaling in cloud environments?
8. What is the purpose of a load balancer in cloud architecture, and what are the types available in AWS?
9. What is the difference between `git commit`, `git push`, and `git pull`?
10. What is the difference between `git merge` and `git rebase`?
11. What is the purpose of a CI/CD pipeline, and what are the typical stages?
12. What is Infrastructure as Code (IaC), and what tools are commonly used for it?
13. What is the difference between Ansible, Puppet, Chef, and Terraform in terms of use cases?
14. What is the purpose of a container orchestration platform like Kubernetes?
15. What is the difference between a rolling deployment and a blue-green deployment strategy?

---

## Intermediate Concepts

1. How do you configure an AWS EC2 instance to use an IAM role for accessing S3 without storing credentials?
2. How do you use `cloud-init` to automate the initial configuration of a Linux instance at launch?
3. How do you configure SSH access to an AWS EC2 instance using key pairs?
4. How do you use AWS Systems Manager Session Manager as an alternative to SSH for instance access?
5. How do you configure an AWS Auto Scaling Group to automatically add or remove instances based on load?
6. How do you use Ansible playbooks to automate configuration management across multiple Linux servers?
7. How do you write a basic Terraform configuration to provision a Linux VM in AWS or Azure?
8. How do you use `git` branching strategies (GitFlow, trunk-based development) in a team environment?
9. How do you configure a Jenkins or GitLab CI pipeline to build, test, and deploy a Linux application?
10. How do you use AWS CloudWatch to monitor Linux instance metrics and set up alarms?
11. How do you configure an Azure Linux VM with managed identity for secure access to Azure resources?
12. How do you use Ansible vault to encrypt sensitive variables in playbooks?

---

## Advanced Concepts

1. How do you design a highly available Linux infrastructure on AWS using multiple availability zones?
2. How do you implement immutable infrastructure principles where servers are replaced rather than updated?
3. How do you use Terraform state management and remote backends for team collaboration?
4. How do you implement GitOps workflows where infrastructure changes are driven by Git commits?
5. How do you configure AWS VPC networking including subnets, route tables, and security groups for a multi-tier application?
6. How do you implement secrets management in a cloud environment using AWS Secrets Manager or HashiCorp Vault?
7. How do you design a disaster recovery strategy for a cloud-hosted Linux application with cross-region replication?
8. How do you implement compliance-as-code using tools like AWS Config or OpenSCAP in a cloud environment?

---

## Scenario-Based Questions

1. A Linux application running on AWS EC2 is experiencing intermittent connectivity issues. How do you use AWS tools and Linux networking commands to diagnose the issue?
2. You need to deploy a configuration change to 200 Linux servers simultaneously with the ability to roll back if issues are detected. How do you design and execute this deployment?
3. A cloud-hosted Linux server has been compromised. How do you respond to the incident, preserve evidence, and restore service?
4. An application deployment via CI/CD pipeline has caused a production outage. How do you roll back the deployment and implement safeguards to prevent recurrence?
5. You need to migrate a legacy on-premises Linux application to AWS with minimal downtime. How do you plan and execute the migration?

---

## Troubleshooting Questions

1. An EC2 instance is running but you cannot SSH to it. How do you diagnose whether the issue is security group, network ACL, SSH daemon, or OS-level?
2. An Ansible playbook is failing on some hosts but succeeding on others. How do you diagnose the inconsistency?
3. A Terraform apply is failing with a state lock error. How do you safely resolve the lock and continue?
4. A CI/CD pipeline is failing at the deployment stage but the build and test stages pass. How do you diagnose the deployment failure?
5. An AWS EC2 instance is showing high CPU credit consumption and performance is degrading. How do you diagnose and resolve this for a T-series burstable instance?

---

## Security Questions

1. How do you implement the principle of least privilege for IAM roles and policies in AWS for Linux workloads?
2. How do you ensure that sensitive data such as passwords and API keys are never stored in Git repositories or CI/CD pipeline logs?
3. How do you implement automated security compliance checking for Linux instances in a cloud environment?

---

## Monitoring & Performance Questions

1. How do you configure the AWS CloudWatch agent to collect custom Linux metrics and logs from EC2 instances?
2. How do you implement distributed tracing and log aggregation for a microservices application running on Linux?
3. How do you use cloud-native monitoring tools alongside traditional Linux monitoring tools for comprehensive observability?

---

## Automation Questions

1. How do you write an Ansible playbook to enforce a security baseline configuration across all Linux servers in an inventory?
2. How do you implement automated instance patching using AWS Systems Manager Patch Manager for a fleet of Linux servers?

---

## Real-Time Production Issues

1. A production AWS environment has experienced an availability zone failure, taking down half of your Linux instances. How do you respond and restore service?
2. A Terraform state file has been accidentally deleted, and you have infrastructure running that Terraform no longer knows about. How do you recover the state?
3. An automated deployment pipeline has deployed a broken configuration to production. The rollback mechanism is also failing. How do you manually recover the production environment?
4. Cloud costs have suddenly spiked due to unexpected resource usage on Linux instances. How do you identify the cause and implement cost controls?
5. After a cloud provider maintenance event, several Linux instances have rebooted and are not coming back to a healthy state. How do you diagnose and recover them?
