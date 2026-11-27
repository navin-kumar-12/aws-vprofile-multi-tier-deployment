# AWS VProfile Multi-Tier Application Deployment, Auto Scaling & Monitoring

A hands-on AWS project documenting the deployment, monitoring, scaling and troubleshooting of the VProfile Java web application in a multi-tier cloud environment.

> **Repository scope:** This repository contains project documentation, architecture material and selected screenshots. It does not contain the VProfile application source code, WAR/JAR build artefacts, private keys, credentials, database dumps or AWS account configuration.

---

## Project Overview

The objective of this project was to deploy a Java-based multi-tier application on AWS and gain practical experience with the infrastructure and operational capabilities used to run an application in the cloud.

The application tier runs on Linux EC2 instances with Apache Tomcat. It communicates with separate backend services, including MariaDB and RabbitMQ. An AWS Application Load Balancer provides the application entry point. Amazon S3 is used as the location for the application deployment artefact.

In addition to deploying the application, I explored EC2 Auto Scaling and Amazon CloudWatch to understand how an environment can respond to changing workload and infrastructure conditions. I tested scaling behaviour using the configured capacity settings and scaling policies, and configured CloudWatch alarms and notification alerts for selected EC2 metrics, including CPU utilisation and network activity.

The project also included hands-on troubleshooting across AWS permissions, Linux services, backend connectivity and hostname resolution.

## Architecture

![AWS VProfile multi-tier architecture](docs/architecture.png)

### Main components

| Component | Purpose |
|---|---|
| Amazon EC2 | Compute instances for the application and backend tiers |
| Application Load Balancer (ALB) | Provides the application entry point and forwards requests to the application tier |
| EC2 Auto Scaling Group | Manages the application instance fleet within configured minimum, desired and maximum capacity |
| Auto Scaling policies | Adjust capacity according to the configured scaling policy and metric conditions |
| Amazon CloudWatch | Collects and displays metrics and evaluates configured alarms |
| CloudWatch alarms and notifications | Notify when selected metric thresholds or alarm conditions are met |
| Ubuntu and Apache Tomcat | Hosts and runs the VProfile Java web application |
| MariaDB | Relational database used by the application; the application configuration references the `accounts` database |
| RabbitMQ | Message broker used by the application over AMQP TCP port `5672` |
| Amazon S3 | Stores the application WAR deployment artefact |
| AWS IAM role / instance profile | Provides role-based AWS permissions to an EC2 instance |
| Security groups | Control network access between the load balancer, application and backend tiers |
| Private hostname resolution | Resolves backend service names such as `db01` and `rmq01` to private IP addresses |

> The architecture image may show additional services or design elements. This README describes the activities performed and tested during the lab; a component appearing in the diagram should not automatically be interpreted as a claim that every related production feature was fully configured.

---

## What I Implemented and Tested

### 1. AWS infrastructure and application deployment

- Provisioned and accessed Linux EC2 instances for the application and backend tiers.
- Connected to Linux instances over SSH using an EC2 key pair.
- Reviewed and configured security-group access for communication between the application and backend services.
- Used an Application Load Balancer as the application entry point.
- Retrieved the VProfile deployment artefact from Amazon S3.
- Inspected the Tomcat deployment and application configuration.
- Deployed and validated the application through the load balancer endpoint.

### 2. IAM and Amazon S3

- Used an EC2 IAM role / instance profile to provide AWS permissions to an instance.
- Used the AWS CLI to inspect the active AWS identity with `aws sts get-caller-identity`.
- Investigated S3 access issues while locating and retrieving the application artefact.
- Reviewed the distinction between bucket-level listing permissions and object-level read permissions.

The project uses IAM-based access rather than embedding long-lived AWS access keys in application files.

### 3. EC2 Auto Scaling

- Explored and configured an EC2 Auto Scaling Group for the application tier.
- Worked with the Auto Scaling capacity settings: minimum, desired and maximum capacity.
- Tested how the group launches or terminates EC2 instances as capacity changes under the configured scaling behaviour.
- Experimented with workload and scaling conditions to observe how the number of application instances changes.
- Reviewed how Auto Scaling works with the application tier and load-balancing architecture.

Auto Scaling behaviour depends on the scaling policy, its associated metric or condition, cooldown or warm-up settings, health checks and configured capacity limits. The exact response is therefore determined by the policy configured for the group.

### 4. Monitoring and notifications with Amazon CloudWatch

- Explored EC2 monitoring metrics in CloudWatch.
- Configured CloudWatch alarms and notification alerts for selected metric conditions.
- Worked with CPU utilisation and network-related metrics as part of infrastructure monitoring.
- Tested alarm behaviour by observing metric values and configured threshold conditions.
- Used monitoring and notifications to understand how an operator can be alerted when infrastructure metrics require attention.

CloudWatch alarms notify based on the metric, threshold, evaluation periods and actions configured for each alarm. A network metric alarm is not automatically proof of a network fault; it indicates that the selected metric crossed its configured condition.

### 5. Backend integration and troubleshooting

- Checked MariaDB service health, database availability, table structure and application user records.
- Checked RabbitMQ service health, listening sockets, users and virtual hosts.
- Tested connectivity from the Tomcat host to backend services using `nc`.
- Inspected the application's JDBC and RabbitMQ configuration.
- Diagnosed a RabbitMQ application error to hostname resolution: the application configuration used `rmq01`, but the Tomcat host did not initially resolve that hostname.
- Added the RabbitMQ private-IP mapping on the Tomcat host and validated name resolution and connectivity.
- Successfully accessed the deployed application through the load balancer endpoint.

---

## Troubleshooting Case Study: RabbitMQ Hostname Resolution

### Symptom

The application displayed a RabbitMQ unavailable message even though the RabbitMQ service was running.

### Investigation

1. Checked the RabbitMQ service with `systemctl` and confirmed that it was active.
2. Checked the listening socket with `ss` and confirmed that RabbitMQ was listening on TCP port `5672`.
3. Tested connectivity from the Tomcat host to the RabbitMQ private IP using `nc`; the TCP connection succeeded.
4. Inspected the application's `application.properties` and found that the broker was configured using the hostname `rmq01`.
5. Checked hostname resolution on the Tomcat host and found that the required mapping was missing.

### Resolution

Added the RabbitMQ private-IP-to-hostname mapping to `/etc/hosts` on the Tomcat host. Verified the mapping with `getent hosts rmq01`, then tested connectivity using the hostname and revalidated the application.

### Key takeaway

A successful TCP test to an IP address does not prove that the hostname configured in an application resolves correctly. Troubleshooting should validate each layer separately: service health, listening port, network path, hostname resolution, application configuration and authentication.

---

## Useful Commands

### Linux service health

```bash
sudo systemctl status rabbitmq-server
sudo systemctl status mariadb
```

### Check listening ports

```bash
sudo ss -lntp | grep 5672
```

### Test backend TCP connectivity from the application host

```bash
nc -zv rmq01 5672
nc -zv db01 3306
```

### Verify hostname resolution

```bash
getent hosts rmq01
getent hosts db01
```

### Inspect application configuration

```bash
grep -Ei 'jdbc|database|rabbitmq|amqp' \
  /var/lib/tomcat10/webapps/ROOT/WEB-INF/classes/application.properties
```

Review command output before sharing it. Configuration files may contain secrets.

### RabbitMQ diagnostics

```bash
sudo rabbitmqctl list_users
sudo rabbitmqctl list_vhosts
sudo rabbitmqctl list_permissions -p /
```

### Identify the AWS identity attached to an EC2 instance

```bash
aws sts get-caller-identity
```

### List objects in an S3 bucket

```bash
aws s3 ls s3://<your-artifact-bucket>/
```

### Inspect Auto Scaling Groups

```bash
aws autoscaling describe-auto-scaling-groups
```

### Inspect CloudWatch alarms

```bash
aws cloudwatch describe-alarms
```

---

## Repository Structure

```text
aws-vprofile-multi-tier-deployment/
├── README.md
├── docs/
│   └── architecture.png
├── screenshots/
│   └── application-login-page.png
├── troubleshooting/
│   └── README.md
├── .gitignore
└── LICENSE-NOTE.txt
```

The repository may be expanded with additional redacted screenshots and implementation notes as the project evolves.

---

## Security Considerations

Before publishing documentation or screenshots, check that they do not expose:

- PEM/private keys, SSH credentials or other private key material
- AWS access keys, secret keys or session tokens
- Database, RabbitMQ or application passwords
- Sensitive AWS account identifiers
- Private application data, customer data or database records
- Personal email addresses or other personal information

Do not make an S3 artefact bucket public to work around an access issue. Prefer IAM roles, least-privilege permissions and private network access.

---

## Project Scope and Further Improvements

This is a hands-on learning deployment and experimentation project, not a claim of a fully production-hardened platform.

Potential next improvements include:

- Provisioning the environment through Terraform.
- Building a CI/CD pipeline for application build and deployment.
- Storing application secrets in AWS Secrets Manager or Systems Manager Parameter Store.
- Replacing manually maintained `/etc/hosts` entries with private DNS or service discovery.
- Enabling HTTPS at the load balancer with a managed certificate.
- Centralising application and system logs and creating operational dashboards.
- Reviewing Auto Scaling policies, health checks, multi-AZ resilience and recovery procedures.
- Documenting alarm thresholds, notification destinations and scaling test results.

## Skills Practised

AWS EC2 · Application Load Balancer · EC2 Auto Scaling · Amazon CloudWatch · CloudWatch Alarms and Notifications · IAM Roles · Amazon S3 · Security Groups · Linux · SSH · Apache Tomcat · MariaDB · RabbitMQ · TCP Connectivity Troubleshooting · DNS and `/etc/hosts` · AWS CLI · Multi-Tier Application Deployment
