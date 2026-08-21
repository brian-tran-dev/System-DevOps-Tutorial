# Week 8: Ansible

Page: <https://cosc2767-systems-deployment-and-opertations-guide.pages.dev/sub_pages/week-8-ansible-lab.html>

## Concise description

Extend `GitHub -> Jenkins -> Docker` with an agentless Ansible controller. Learn inventory groups, SSH/become prerequisites, playbooks that build/push/deploy containers, Jenkins integration, bootstrapping managed EC2 nodes, staged environments, health checks, and immutable release promotion.

## Challenge: Automating Ansible managed-node setup with EC2 User Data

The page calls this an “Ansible Slave” setup; current terminology is **controller** and **managed node**.

**Goal.** Launch an Amazon Linux 2023 `t3.micro` using EC2 User Data; set hostname `ansible-slave`; install/enable Docker; create `ansibleadmin`; grant Docker and passwordless sudo access; install the controller public key; add its private IP to inventory; prove Ansible ping/uptime. The page also asks for an AWS CLI launch alternative.

Use SSH keys rather than the page's plaintext default password and enabled password authentication:

```bash
#!/bin/bash
set -euxo pipefail
PUBLIC_KEY='ssh-rsa AAAA...controller-public-key...'
hostnamectl set-hostname ansible-slave
dnf install -y docker
systemctl enable --now docker
id ansibleadmin >/dev/null 2>&1 || useradd --create-home ansibleadmin
usermod -aG docker ansibleadmin
printf '%s\n' 'ansibleadmin ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/ansibleadmin
chmod 0440 /etc/sudoers.d/ansibleadmin
visudo -cf /etc/sudoers.d/ansibleadmin
install -d -m 0700 -o ansibleadmin -g ansibleadmin /home/ansibleadmin/.ssh
printf '%s\n' "$PUBLIC_KEY" > /home/ansibleadmin/.ssh/authorized_keys
chown ansibleadmin:ansibleadmin /home/ansibleadmin/.ssh/authorized_keys
chmod 0600 /home/ansibleadmin/.ssh/authorized_keys
```

Inventory:

```ini
[ansibleslaves]
10.0.1.25

[ansibleslaves:vars]
ansible_user=ansibleadmin
ansible_become=true
```

```bash
ansible-inventory --graph
ansible ansibleslaves -m ping
ansible ansibleslaves -a uptime
ansible ansibleslaves -b -a 'docker --version'
```

The page inconsistently uses singular `ansibleslave`; use the exact inventory group name (`ansibleslaves`). Launching with CLI uses `aws ec2 run-instances ... --user-data file://user-data.sh`; AMI IDs are region-specific.

Do not put passwords/secrets in User Data, which is retrievable through APIs/metadata permissions. Restrict SSH to the controller or your IP rather than `Anywhere`. Docker-group membership and unrestricted passwordless sudo are effectively root access and are lab conveniences.

**Alternative.** Manual SSH setup is suitable for diagnosis but defeats repeatability. Launch Templates/Auto Scaling are better for fleets, Terraform/CloudFormation for full infrastructure, Packer for hardened immutable images, and SSM for private SSH-free administration; each adds scope beyond learning basic User Data plus Ansible.

## Advanced Challenge: Expand your automation skills

**Goal.** Complete six related tasks: launch multiple EC2 nodes with AWS CLI; group them as `test-servers` and `production-servers`; make Jenkins deploy to test first; run `curl`/HTTP checks; promote only on success; simulate an end-to-end GitHub-to-production release; optionally design blue-green deployment through an ELB.

Use immutable build tags, not `latest`:

```bash
IMAGE='<docker-user>/myapp:'"$BUILD_NUMBER"
docker build -t "$IMAGE" .
docker push "$IMAGE"
```

Inventory:

```ini
[test-servers]
10.0.1.31
10.0.1.32

[production-servers]
10.0.2.31
10.0.2.32

[test-servers:vars]
ansible_user=ansibleadmin
ansible_become=true

[production-servers:vars]
ansible_user=ansibleadmin
ansible_become=true
```

Install `community.docker`, then use a desired-state playbook:

```yaml
---
- name: Deploy immutable application image
  hosts: all
  become: true
  tasks:
    - community.docker.docker_image:
        name: "{{ image }}"
        source: pull
    - community.docker.docker_container:
        name: mywebapp-container
        image: "{{ image }}"
        state: started
        restart_policy: unless-stopped
        published_ports: ["8080:8080"]
    - ansible.builtin.uri:
        url: http://127.0.0.1:8080/simpleWebProject/
        status_code: 200
      register: health
      retries: 12
      delay: 5
      until: health.status == 200
```

Fail-fast promotion:

```bash
set -euo pipefail
ansible-playbook deploy.yml --limit test-servers -e "image=$IMAGE"
ansible test-servers -m uri -a 'url=http://127.0.0.1:8080/simpleWebProject/ status_code=200'
ansible-playbook deploy.yml --limit production-servers -e "image=$IMAGE"
```

For blue-green, define `production-blue` and `production-green`, deploy/test the inactive group, then switch the ELB target group; retain the prior immutable tag/group for rollback. A fixed `sleep 15` is inferior to retries/health checks, and shell `docker stop/rm/run` plus `ignore_errors` is rerunnable but not truly idempotent.

**Alternative.** Static inventory clearly teaches groups but AWS dynamic inventory is better when IPs change. ECS/Kubernetes provide native rollout scheduling but are excessive for an Ansible promotion exercise. Terraform can provision every environment reproducibly, while Ansible remains better focused on host/application configuration here.
