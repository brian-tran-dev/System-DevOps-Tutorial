# Week 1: Tools and Environment Setup

Page: <https://cosc2767-systems-deployment-and-opertations-guide.pages.dev/sub_pages/week-1-tools-environment-setup-lab.html>

## Concise description

Build the course environment: install Ubuntu and Fedora Server VMs, understand Debian versus Red Hat families, enable SSH through VirtualBox NAT port forwarding, handle ARM64 images on Apple Silicon, and operate AWS Academy Learner Lab without wasting its limited budget.

## Critical lessons

- Allocate about 4 GB RAM, 2 vCPUs, and at least 10 GB disk per VM. Remove the ISO after installation so the VM boots from its virtual disk.
- Install OpenSSH. Ubuntu uses service `ssh`; Fedora uses `sshd`.
- NAT allows outbound traffic but needs explicit inbound forwarding. Map Ubuntu `127.0.0.1:2222` and Fedora `127.0.0.1:2223` to guest port 22:

```bash
ssh <ubuntu-user>@127.0.0.1 -p 2222
ssh <fedora-user>@127.0.0.1 -p 2223
```

- Verify with `cat /etc/os-release`, `whoami`, and `systemctl status ssh` or `systemctl status sshd`.
- Apple Silicon requires ARM-compatible VirtualBox and ARM64 Ubuntu/Fedora images; x86-64 guest images are inappropriate.
- Learner Lab has a limited budget. Ending a session stops EC2 but may not stop NAT gateways, RDS, and other billable services. **Reset destroys resources and does not restore spent budget.**

## Challenges

There are no explicitly titled challenges on the Week 1 page.

## Alternatives

- Bridged networking makes a VM directly reachable on the LAN, but campus DHCP/firewall variability makes NAT forwarding more predictable here. Bridging is useful when other LAN devices must reach the VM.
- UTM or Parallels may support Apple Silicon guests well, but the tutorial screenshots and settings are for VirtualBox. They are useful when VirtualBox cannot run a required ARM guest.
- Vagrant automates VM creation, but it hides the manual installation and networking concepts being taught. It is valuable for repeatable development environments later.
