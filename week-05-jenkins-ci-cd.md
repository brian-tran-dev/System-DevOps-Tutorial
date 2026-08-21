# Week 5: Jenkins for CI and CD

Page: <https://cosc2767-systems-deployment-and-opertations-guide.pages.dev/sub_pages/week-5-jenkins-ci-cd-lab.html>

## Concise description

Replace manual delivery with `GitHub -> Jenkins checkout -> Maven test/build -> WAR -> remote Tomcat`. Separate Jenkins and Tomcat hosts reduce blast radius and resource contention. Learn jobs, plugins, credentials, triggers, remote deployment, and quality gates.

Do not expose Jenkins or Tomcat Manager broadly on the internet. Use private VPC paths where possible, strong least-privilege credentials, and a supported Jenkins LTS/Java combination. Polling every minute is only a demonstration.

## Challenge 1: Trigger Jenkins with GitHub webhooks

**Goal.** Replace Poll SCM with push-driven builds. Configure GitHub's webhook as `http://<public-Jenkins>:8080/github-webhook/`, JSON, push events; enable `GitHub hook trigger for GITScm polling`; redeliver/test and inspect logs.

1. Install Jenkins' GitHub plugin and make the endpoint reachable from GitHub.
2. Disable the every-minute Poll SCM schedule to prevent duplicate mechanisms.
3. Enable the GitHub hook trigger in the job.
4. Add the active GitHub webhook, make a real commit/push, and verify a 2xx delivery plus a Jenkins build for the pushed SHA.

For production, use `https://jenkins.example/...`, a webhook secret, and restrict Jenkins behind a reverse proxy/firewall; plain HTTP makes “SSL verification” irrelevant.

**Alternative.** Poll SCM works when GitHub cannot reach private Jenkins but creates delay and needless requests. GitHub Apps, multibranch pipelines, GitHub Actions, or a private event relay are stronger at scale but introduce concepts beyond this trigger exercise.

## Challenge 2: Authenticate a private repository with a GitHub PAT

**Goal.** Store a PAT as Jenkins `Username with password`, select it for an HTTPS Git remote, and prove Jenkins can clone without exposing the token.

```text
Kind: Username with password
Username: <GitHub username>
Password: <PAT>
ID: github-private-repo-credentials
Repository: https://github.com/<owner>/<private-repo>.git
```

Prefer a fine-grained PAT limited to this repository with Contents read permission (read/write only if the job pushes). For a classic token, `repo` is sufficient for private clone. `admin:repo_hook` is needed only to administer hooks. The page's apparent `deplete_repo` is invalid, and `delete_repo` is unnecessary and unsafe. Never place a token in a URL, Jenkinsfile, repository, or logs; set expiry and rotation.

**Alternative.** A GitHub App provides short-lived, auditable installation tokens and scales better across repositories. SSH deploy keys can be repository-scoped and read-only. PAT is simplest for this particular HTTPS authentication lesson.

## Challenge 3: Authenticate a private repository with SSH

**Goal.** Generate a Jenkins key, register its public half with GitHub, store the private half in Jenkins as `SSH Username with private key` (`git`, ID `ssh-key-github`), use an SSH remote, and verify checkout.

```bash
sudo install -d -m 0700 -o jenkins -g jenkins /var/lib/jenkins/.ssh
sudo -u jenkins ssh-keygen -t rsa -b 4096 -N '' \
  -C 'jenkins@jenkins-server' -f /var/lib/jenkins/.ssh/id_rsa
sudo cat /var/lib/jenkins/.ssh/id_rsa.pub
```

Add the public key as a read-only repository deploy key. Store the private key in Jenkins credentials, then configure:

```text
Repository: git@github.com:<owner>/<private-repo>.git
Credentials: ssh-key-github
```

Create `/var/lib/jenkins/.ssh/known_hosts` using GitHub's published, verified host-key fingerprints and test `sudo -u jenkins ssh -T git@github.com`. The page's “No host key verification” is a temporary classroom shortcut vulnerable to machine-in-the-middle attacks. An empty passphrase supports unattended jobs but increases impact if the key leaks.

**Alternative.** Ed25519 is smaller and generally preferred, but RSA 4096 exactly matches the challenge. Fine-grained PATs work where SSH egress is blocked; GitHub Apps are best for many repositories and key rotation.

## Challenge 4: Stop deployment when tests fail

**Goal.** Before build/deploy, fail if `src/main/webapp/index.jsp` is absent or lacks `<title>Hello DevOps Students!</title>`, block Tomcat deployment, preserve diagnostics, notify the team, test failure and recovery.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
cd "$WORKSPACE"
jsp=src/main/webapp/index.jsp
expected='<title>Hello DevOps Students!</title>'
[[ -f "$jsp" ]] || { echo "ERROR: $jsp not found" >&2; exit 1; }
grep -Fq "$expected" "$jsp" || {
  echo "ERROR: required component missing: $expected" >&2
  exit 1
}
echo 'Validation passed'
```

Place this before Maven and configure deployment to run only on success. Remove/change the title and push: the job must fail and the deployed app remain unchanged. Restore it and verify validation, build, and deployment all succeed. Configure Email Extension or Slack notification on failure with `$BUILD_URL`.

**Alternative.** JUnit/Maven tests produce structured evidence and are more robust; an HTML parser avoids fragile text matching; Selenium/Playwright tests behavior; a post-deploy smoke test validates the live service. Literal `grep` is intentionally minimal for demonstrating exit-code gates.
