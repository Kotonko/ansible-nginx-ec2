# Automated Nginx Deployment on AWS EC2 with Ansible

## Overview
This project provisions an **Ubuntu 24.04 Amazon EC2** instance (`i-0c2aff6271f4cc068`) in `us-east-1` with a least-privilege **Security Group** (`sg-0f85cdf71e505f1c2`, allowing only TCP Ports 22 and 80) and configures an **Nginx** web server using an idempotent **Ansible** playbook.

## Project Structure
* `ansible.cfg` - Ansible default inventory and SSH settings
* `inventory.ini` - Static inventory defining target EC2 host (`100.63.172.38`) and SSH key path
* `deploy_nginx.yml` - Idempotent playbook updating packages, enabling Nginx, and deploying a Jinja2 template with reload handlers
* `templates/index.html.j2` - Custom HTML landing page populated with Ansible host facts
* `screenshots/nginx-browser-proof.png` - Browser screenshot verifying the live Nginx page via EC2 Public IP

## Execution & Idempotency Verification
```bash
ansible webservers -m ping
ansible-playbook deploy_nginx.yml
```
* **Run 1:** `ok=6 changed=4 unreachable=0 failed=0` (installed Nginx, deployed custom HTML page, and reloaded service).
* **Run 2:** `ok=5 changed=0 unreachable=0 failed=0` (verified idempotency with zero configuration drift).

## Troubleshooting Log
* **Ubuntu AMI Lookup Fix:** Initial SSM parameter query returned `None` due to a truncated command line; resolved by querying Canonical's official AWS owner ID (`099720109477`) via `aws ec2 describe-images` to fetch `ami-0a951420c495183dc`.
* **Python Interpreter Discovery Warning:** Verified `/usr/bin/python3.12` compatibility on Ubuntu 24.04 with `ansible-core 2.21.2`.
