# Troubleshooting notes

## RabbitMQ unavailable in the application

**Symptom:** The VProfile application showed a RabbitMQ unavailable message.

**Checks performed:**
- `systemctl status rabbitmq-server` — service was active.
- `ss -lntp | grep 5672` — RabbitMQ was listening on port 5672.
- `nc -zv <rabbitmq-private-ip> 5672` from Tomcat — TCP connection succeeded.
- Application configuration used the hostname `rmq01`.
- Hostname resolution was missing on the Tomcat server.

**Resolution:** Added the RabbitMQ private-IP mapping to `/etc/hosts`, verified resolution with `getent hosts rmq01`, and tested the connection using the hostname.

**Lesson:** Validate DNS/name resolution separately from raw IP connectivity.

## S3 AccessDenied

S3 bucket listing and object download are separate operations and can require different permissions. For a controlled deployment, review:
- `s3:ListBucket` on the bucket ARN.
- `s3:GetObject` on the relevant object ARN.
- Bucket policy and explicit denies.
- Object ownership and encryption requirements.
- The actual role returned by `aws sts get-caller-identity`.

Do not make an artifact bucket public just to bypass an IAM issue. Use least privilege.
