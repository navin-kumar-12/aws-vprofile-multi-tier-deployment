# AWS VProfile Multi-Tier Application Deployment

A hands-on learning project documenting the deployment and troubleshooting of the VProfile Java web application on AWS.

> **Scope:** This repository contains deployment documentation, an architecture diagram and selected application screenshots. It intentionally does **not** contain application source code, WAR files, private keys, credentials, database dumps or AWS account configuration.

## Project overview

The application was deployed as a multi-tier environment using AWS EC2 instances and backend services. The Tomcat application tier ran on Ubuntu. MariaDB and RabbitMQ ran on separate Linux EC2 instances. An AWS load balancer provided the application entry point, and Amazon S3 was used as the location for the application WAR artifact.

The project focused on understanding how the tiers communicate and on troubleshooting failures across compute, network, identity, storage, database, messaging and application layers.

## Architecture

![VProfile AWS architecture](docs/architecture.png)

### Main components

| Component | Role |
|---|---|
| Amazon EC2 | Compute instances for the application and backend tiers |
| Application Load Balancer | Application entry point; forwards requests to the Tomcat tier |
| Ubuntu + Apache Tomcat | Hosts the VProfile Java web application |
| MariaDB | Relational database used by the application (`accounts`) |
| RabbitMQ | Message broker using AMQP on TCP port `5672` |
| Memcached | Caching tier shown in the supplied architecture |
| Amazon S3 | Stores the application WAR artifact |
| IAM role / instance profile | Provides AWS API permissions to an EC2 instance |
| Security groups | Restrict traffic between the application and backend tiers |
| Private DNS / `/etc/hosts` | Resolves backend hostnames such as `db01` and `rmq01` |

## What I implemented and validated

- Connected to Linux EC2 instances over SSH using a PEM key.
- Inspected and configured security-group access for application and backend communication.
- Used an EC2 IAM role and AWS CLI to inspect the active identity and troubleshoot S3 access.
- Located the VProfile WAR artifact in S3.
- Inspected the Tomcat deployment and application configuration.
- Checked MariaDB service health, database schema and application user records.
- Checked RabbitMQ service health, listening sockets, users and virtual hosts.
- Tested connectivity from the Tomcat host to backend services using `nc`.
- Diagnosed a RabbitMQ application error to hostname resolution: the application configuration used `rmq01`, while the application server did not resolve that name.
- Added a private-IP mapping for `rmq01` on the Tomcat host and revalidated the application.
- Successfully accessed the deployed application through the load balancer endpoint.

## Troubleshooting case study: RabbitMQ unavailable

### Symptom

The application displayed a RabbitMQ error even though the RabbitMQ server was running.

### Diagnostic sequence

1. Checked the RabbitMQ service with `systemctl` and confirmed it was active.
2. Checked the listening socket with `ss` and confirmed TCP port `5672` was listening.
3. Tested connectivity from the Tomcat host to the RabbitMQ private IP using `nc`; the TCP connection succeeded.
4. Inspected the application's `application.properties` and found that it referred to the broker by hostname `rmq01`.
5. Checked hostname resolution on the Tomcat host and found that the required mapping was missing.
6. Added the private-IP mapping to `/etc/hosts` and verified it with `getent hosts rmq01`.
7. Retested connectivity using the hostname and validated the application.

### Key lesson

A successful TCP test to an IP address does not prove that an application hostname resolves correctly. Troubleshooting should validate the service, listening port, network path, application configuration, name resolution and authentication separately.

## Useful commands

```bash
# Service health
sudo systemctl status rabbitmq-server
sudo systemctl status mariadb

# Listening sockets
sudo ss -lntp | grep 5672

# Test backend TCP connectivity from the application host
nc -zv rmq01 5672
nc -zv db01 3306

# Verify private hostname resolution
getent hosts rmq01
getent hosts db01

# Inspect application properties (review output before sharing)
grep -RiE 'rabbitmq|amqp|jdbc' \
  /var/lib/tomcat10/webapps/ROOT/WEB-INF/classes/

# RabbitMQ diagnostics
sudo rabbitmqctl list_users
sudo rabbitmqctl list_vhosts
sudo rabbitmqctl list_permissions -p /

# Identify the AWS identity attached to an EC2 instance
aws sts get-caller-identity

# List objects in the project artifact bucket
aws s3 ls s3://<your-artifact-bucket>/
```

## Repository contents

```text
.
├── README.md
├── docs/
│   ├── architecture.png
│   └── VProfile_DevOps_Project_Interview_Guide.docx
├── screenshots/
│   └── application-login-page.png
└── troubleshooting/
    └── README.md
```

## Security and publishing notes

Before publishing or adding further screenshots, check that they do not expose:

- PEM/private keys or SSH credentials
- AWS access keys, secret keys or session tokens
- Database, RabbitMQ or application passwords
- Sensitive account IDs, internal IPs, public IPs or hostnames
- Personal email addresses or other personal information
- Private application data, customer data or database records

The repository does not include a public S3 bucket policy or unrestricted IAM permissions. Prefer least-privilege IAM policies and private network access.

## Limitations and honest project scope

This is a hands-on learning deployment, not a claim of a fully production-hardened platform. The architecture image includes elements such as Auto Scaling, Route 53, Memcached and DNS integration; only describe these as implemented if you personally configured and tested them. The repository documents the components and troubleshooting that were evidenced during the lab.

## Skills practised

AWS EC2 · IAM instance roles · S3 · Security Groups · Application Load Balancer · Linux · SSH · Apache Tomcat · MariaDB · RabbitMQ · TCP troubleshooting · DNS and `/etc/hosts` · AWS CLI · application deployment
