# COSC2767 Weekly Tutorial Labs

The [public course site](https://cosc2767-systems-deployment-and-opertations-guide.pages.dev) lists Weeks 1-11. Week 7 is available only through RMIT Canvas, and no Week 12 page exists on the public site.

## Weekly Guides

- [Week 1: Tools and Environment Setup](week-01-tools-environment-setup.md) covers Ubuntu and Fedora virtual machines, SSH networking, Apple Silicon considerations, and safe AWS Academy Learner Lab use. The public lab has no explicitly titled challenges.
- [Week 2: Linux and CLI Commands](week-02-linux-cli-commands.md) develops Bash skills across filesystem work, text processing, scripting, permissions, packages, datasets, and log analysis. Its challenges progress from command foundations to automation and command-line investigation.
- [Week 3: Git and AWS](week-03-git-aws.md) introduces Amazon Linux EC2 administration and Git/GitHub workflows including branches, remotes, authentication, merges, conflicts, and pull requests. Challenges cover local, remote, assigned-repository, and partner workflows.
- [Week 4: Java, Maven and Tomcat](week-04-java-maven-tomcat.md) follows the JSP-to-WAR-to-Tomcat delivery chain on Amazon Linux. Challenges add dynamic output, port configuration, deployment automation, service management, environment diagnosis, and full setup automation.
- [Week 5: Jenkins for CI and CD](week-05-jenkins-ci-cd.md) replaces manual Java delivery with Jenkins-driven checkout, build, testing, and remote deployment. Challenges focus on webhooks, private repository credentials, and quality gates.
- [Week 6: Docker](week-06-docker.md) containerizes the Tomcat delivery workflow and introduces durable runtime data and Swarm desired state. Challenges address volume persistence and replicated self-healing services.
- [Week 7: Personal Development Week](week-07-personal-development.md) records the public site's direction to use Canvas for readings and self-directed activities. No public description or challenges are available.
- [Week 8: Ansible](week-08-ansible.md) extends the Jenkins and Docker workflow with inventories, managed nodes, playbooks, staged deployment, health checks, and immutable promotion. Challenges cover repeatable EC2 node setup and broader multi-environment automation.
- [Week 9: Docker Compose and Docker Swarm](week-09-docker-compose-swarm.md) moves a voting application from manually linked containers to Compose and then a multi-node Swarm behind an AWS load balancer. Its challenge introduces high-level application metrics and failure observation with Prometheus.
- [Week 10: Kubernetes](week-10-kubernetes.md) introduces Minikube, Pods, Deployments, Services, labels, troubleshooting, and the voting application. The page uses guided checkpoints and bonus activities rather than explicitly titled challenges.
- [Week 11: Amazon EKS](week-11-amazon-eks.md) moves Kubernetes to an AWS-managed control plane with worker nodes, IAM access, public services, diagnostics, and cost-aware cleanup. Its least-privilege and Nginx work is presented as guided activity rather than explicitly titled challenges.
- [Week 12: Not Published](week-12-not-published.md) documents that the public tutorial list ends at Week 11 and provides no Week 12 source material. It directs readers to Canvas or the course coordinator instead of inventing content.

## Cross-week operational principles

- Prefer least privilege: narrowly scoped security groups, IAM roles, repository credentials, Unix modes, and service users.
- Make automation fail fast and verify outcomes; a command completing is not proof that an application is healthy.
- Separate build artifacts from runtime state. WARs/images should be reproducible and immutable; logs/data belong in durable external storage.
- Use immutable image versions/digests, not `latest`, when rollback and auditability matter.
- Distinguish rerunnable scripts from idempotent desired-state automation.
- Never disable SSH host verification, expose admin interfaces, embed passwords in User Data, or grant delete/admin token scopes in production.
- Clean AWS resources in dependency order and verify deletion; stopping a lab session does not guarantee all chargeable resources stop.
