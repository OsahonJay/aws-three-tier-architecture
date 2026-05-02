# AWS Three-Tier Architecture — Sloff Electronics

Testing Jenkins

A production-grade AWS Three-Tier Architecture built from scratch for **Sloff Electronics**, a fictional UK-based online electronics retailer. Completed as part of the **CloudBoosta Academy Cloud Engineering Bootcamp 2026**, Group B.

## Live URL
**http://sloffelectronics.ddns.net** (resources decommissioned post-demonstration)

---

## The Problem

Sloff Electronics was running its entire platform on a single cloud server:

- Website crashed on Black Friday — no ability to scale under load
- Database exposed on the public internet — direct GDPR violation
- One server failure = complete outage with no recovery path
- Fixed capacity unable to grow with business demand

---

## Architecture Overview

```
User → Internet Gateway → ALB → Web Tier (EC2 × 2) → App Tier (EC2 × 2) → RDS MySQL
                                      ↕                      ↕
                               Auto Scaling            Auto Scaling
                                  (2–4)                   (2–4)
                                                           ↓
                                                    RDS Standby (Multi-AZ)
```

### Infrastructure Components

| Component | Detail |
|---|---|
| VPC | sloff-vpc — 10.0.0.0/16 — eu-west-2 |
| Subnets | 6 across eu-west-2a and eu-west-2b (public, private app, private DB) |
| Internet Gateway | sloff-igw |
| NAT Gateway | sloff-nat — public-subnet-1 — Elastic IP |
| Load Balancer | Sloff-alb — internet-facing — HTTP:80 — alb-sg |
| Web Servers | 2 × EC2 (Apache) — public subnets — web-sg — Auto Scaling Group |
| App Servers | 2 × EC2 — private subnets — no public IP — app-sg — Auto Scaling Group |
| Database | RDS MySQL 8.4.7 — Multi-AZ — private subnets — db-sg — no public access |
| S3 | sloff-electronic-assets — hosts website HTML — public read |
| IAM | sloff-ec2-role — SSM + CloudWatch policies |
| DNS | sloffelectronics.ddns.net — No-IP DDNS — A record → ALB IP |

---

## Security Group Design

Each tier only accepts traffic from the layer directly above it.

| SG | Attached To | Inbound |
|---|---|---|
| alb-sg | ALB | HTTP 80, HTTPS 443 from 0.0.0.0/0 |
| web-sg | Web EC2 | HTTP/HTTPS from alb-sg · SSH from My IP |
| app-sg | App EC2 | TCP 8080 from web-sg · SSH from My IP |
| db-sg | RDS | MySQL 3306 from app-sg only |

---

## S3 Website Deployment

EC2 user data has a 16KB hard limit. The website HTML is 35KB. Solution: host in S3, pull at boot.

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
curl -o /var/www/html/index.html \
  https://sloff-electronic-assets.s3.eu-west-2.amazonaws.com/sloff_interactive.html
```

---

## Validation Results

| Test | Method | Result |
|---|---|---|
| ALB load balancing | Browser refresh via ALB DNS | ✅ PASS — traffic alternated between eu-west-2a and eu-west-2b |
| RDS connectivity | SSH agent forwarding + mysql CLI | ✅ PASS — MySQL monitor prompt returned |
| Fault tolerance | Stopped Apache on web-server-1 | ✅ PASS — site kept serving from web-server-2 |
| Auto Scaling scale-out | Increased desired capacity to 3 | ✅ PASS — third instance launched and registered healthy |
| NAT Gateway | Package install on private EC2 | ✅ PASS — mariadb105 installed successfully |
| Database isolation | RDS config + direct access attempt | ✅ PASS — no public endpoint |
| S3 deployment | curl from EC2 to S3 URL | ✅ PASS — file downloaded and served by Apache |
| Multi-AZ standby | RDS console | ✅ PASS — standby confirmed in eu-west-2b |
| Interactive website | Browser via ALB DNS | ✅ PASS — cart, filters, and checkout functional |

---

## Key Lessons Learned

1. **Route tables need explicit subnet associations** — subnets do not automatically inherit routes from the VPC. It fails silently.
2. **NAT Gateway must be in a public subnet** — placing it anywhere else immediately breaks all outbound access for private instances. No error message.
3. **Check security group outbound rules too** — they can silently block package installs.
4. **SSH Agent Forwarding (-A)** is the correct way to reach private instances via a jump host. Never copy `.pem` files onto EC2.
5. **EC2 user data has a 16KB hard limit** — host large files in S3 and pull them at boot with curl.
6. **ACM certificate validation requires DNS zone ownership** — ddns.net subdomains are ineligible since No-IP owns the zone.
7. **Every architectural decision should map to a business requirement** — Multi-AZ answers the availability question, private subnets answer GDPR, Auto Scaling answers Black Friday.

---

## Project Files

| File | Description |
|---|---|
| `sloff_interactive.html` | Sloff Electronics interactive e-commerce website |
| `Sloff_Final_Submission.docx` | Full project documentation (13 pages) |
| `Sloff_Presentation_Final.pptx` | 14-slide presentation |
| `Cloud_Architecture.png` | Full architecture diagram |
| `README.md` | This file |

---

## Team

**CloudBoosta Academy  Group B**

- Osahon Igbogbo
- Emmanuel Onuoha
- Bolarinwa Akinde
- Chinedu Izuelu
- Israel Olayinka

April 2026
