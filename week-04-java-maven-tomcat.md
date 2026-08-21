# Week 4: Java, Maven and Tomcat

Page: <https://cosc2767-systems-deployment-and-opertations-guide.pages.dev/sub_pages/week-4-java-maven-tomcat-lab.html>

## Concise description

Learn the manual Java delivery chain: JSP/source -> Maven build -> WAR artifact -> Tomcat deployment -> browser. The lab installs Corretto Java 21, Maven, and Tomcat 9 on Amazon Linux 2023 before progressively automating the server.

Replace placeholder Maven/Tomcat versions with current releases. The fixed `JAVA_HOME` shown is x86-64-specific; derive it from `readlink -f $(command -v javac)` on other architectures. Running everything as root and exposing Tomcat Manager are classroom shortcuts, not production practice.

## Challenge 1: Display dynamic content

**Goal.** Add server-generated current date/time to `src/main/webapp/index.jsp`, rebuild, redeploy, and verify it changes.

```jsp
<%@ page contentType="text/html;charset=UTF-8" %>
<!doctype html>
<html><head><title>Dynamic Date and Time</title></head>
<body>
  <h1>Hello, World!</h1>
  <p>Current server date and time: <%= new java.util.Date() %></p>
</body></html>
```

```bash
cd /root/helloWorld
mvn clean package
test -s target/helloWorld.war
/opt/tomcat/bin/shutdown.sh
rm -rf /opt/tomcat/webapps/helloWorld
install -m 0644 target/helloWorld.war /opt/tomcat/webapps/helloWorld.war
/opt/tomcat/bin/startup.sh
curl -fsS http://127.0.0.1:8080/helloWorld/
```

The JSP expression runs on Tomcat, unlike browser-side JavaScript. Removing the expanded old app prevents stale files masking a changed WAR.

**Alternative.** A servlet/controller plus JSP Expression Language separates logic from presentation and is better for maintainable applications. Spring Boot is common in modern Java, but adds framework complexity before students understand WAR/Tomcat basics.

## Challenge 2: Run Tomcat on port 80

**Goal.** Change the HTTP connector in `/opt/tomcat/conf/server.xml` from 8080 to 80, allow TCP 80 in the security group, restart, and access the app without an explicit port.

```xml
<Connector port="80" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443"
           maxParameterCount="1000" />
```

```bash
/opt/tomcat/bin/shutdown.sh
/opt/tomcat/bin/startup.sh
ss -ltnp | grep ':80 '
curl -fsS http://127.0.0.1/helloWorld/
```

Ports below 1024 are privileged. The lab's root process can bind port 80; an unprivileged systemd Tomcat service needs `CAP_NET_BIND_SERVICE`.

**Alternative.** Keep Tomcat on 8080 and put Nginx, Apache, an ALB, or another reverse proxy on 80/443. This is preferable in production for TLS, headers, logs, multiple apps, and least privilege, but is more configuration than the connector exercise requires.

## Challenge 3: Automate deployment with Bash

**Goal.** An executable `deploy.sh` must enter the project, clean/build it, copy the WAR, restart Tomcat, stop on failure, and verify the new app.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
project=/root/helloWorld
tomcat=/opt/tomcat
cd "$project"
mvn clean package
test -s target/helloWorld.war
"$tomcat/bin/shutdown.sh" || true
rm -rf "$tomcat/webapps/helloWorld"
install -m 0644 target/helloWorld.war "$tomcat/webapps/helloWorld.war"
"$tomcat/bin/startup.sh"
for _ in {1..30}; do
  curl -fsS http://127.0.0.1:8080/helloWorld/ >/dev/null && exit 0
  sleep 1
done
exit 1
```

Run `chmod +x deploy.sh && ./deploy.sh`. `set -e` is critical: without it, a failed Maven build may leave and redeploy a stale WAR. Use port 80 in the health URL if Challenge 2 is active.

**Alternative.** Tomcat Manager API, Maven Cargo, Ansible, or CI/CD tools provide remote, auditable deployments. Bash is best here because it makes every manual stage visible before Jenkins is introduced.

## Challenge 4: Run Tomcat as a service

**Goal.** Start Tomcat automatically after EC2 reboot. Use systemd if possible; the page accepts root cron `@reboot` as a simpler alternative.

Create a non-login service user, grant it the Tomcat tree, and create `/etc/systemd/system/tomcat.service`:

```ini
[Unit]
Description=Apache Tomcat 9
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=tomcat
Group=tomcat
Environment="JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto.x86_64"
Environment="CATALINA_HOME=/opt/tomcat"
ExecStart=/opt/tomcat/bin/catalina.sh run
ExecStop=/bin/kill -TERM $MAINPID
SuccessExitStatus=143
Restart=on-failure
# Needed only when Tomcat binds port 80:
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo useradd --system --home-dir /opt/tomcat --shell /sbin/nologin tomcat
sudo chown -R tomcat:tomcat /opt/tomcat
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat
sudo systemctl status tomcat
```

Reboot and verify `systemctl is-enabled tomcat`, `systemctl is-active tomcat`, and the HTTP endpoint.

**Alternative.** `@reboot /opt/tomcat/bin/startup.sh` meets basic startup needs but lacks dependency ordering, supervision, status, and integrated logs. Cloud-init, containers, or an immutable AMI are useful when provisioning whole fleets.

## Challenge 5: Resolve “mvn: command not found”

**Goal.** Explain why Maven works in `sudo su -` but not `ec2-user` or `sudo su`, compare `PATH`, and make Maven/environment variables consistently available.

Root cause: login shells read `.bash_profile`; non-login interactive shells read `.bashrc`; different users have different files. Maven was configured only in root's login profile.

Create `/etc/profile.d/maven.sh`:

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto.x86_64
export M2_HOME=/opt/maven
export M2="$M2_HOME/bin"
export PATH="$PATH:$JAVA_HOME/bin:$M2"
```

```bash
sudo chmod 0644 /etc/profile.d/maven.sh
sudo ln -sfn /opt/maven/bin/mvn /usr/local/bin/mvn
grep -qxF 'source /etc/profile.d/maven.sh' /root/.bashrc ||
  echo 'source /etc/profile.d/maven.sh' | sudo tee -a /root/.bashrc
source /etc/profile.d/maven.sh
hash -r
mvn -v
sudo -iu root mvn -v
sudo -iu ec2-user mvn -v
sudo bash -ic 'printf "%s\n" "$JAVA_HOME"; mvn -v'  # like interactive sudo su
sudo bash -lc 'printf "%s\n" "$JAVA_HOME"; mvn -v'  # like login sudo su -
```

The `.bashrc` line covers root's non-login interactive `sudo su` shell; `/etc/profile.d` covers login shells such as `sudo su -`. The symlink exposes only `mvn`; the profile file supplies `JAVA_HOME`, `M2_HOME`, and `M2`. Compare `env`/`PATH` in `ec2-user`, `sudo su`, and `sudo su -`. Systemd does not normally read shell profiles, so services need explicit `Environment=` values.

**Alternative.** Duplicating variables in every `.bash_profile`/`.bashrc` works but drifts. A package-manager Maven install handles global paths cleanly but may supply a different version. SDKMAN is useful for per-developer version switching, not shared services.

## Challenge 6: Automate the complete setup

**Goal.** On a fresh EC2 instance, one fail-fast script must install Java/Maven/Tomcat, configure paths/ports/users/service, generate and modify the Maven webapp, build/deploy it, and expose `http://<EC2-IP>/<website>/` on port 80.

A concise implementation outline is:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
exec > >(tee -a /var/log/java-maven-tomcat-setup.log) 2>&1
: "${MAVEN_VERSION:?Set a current Maven 3 version}"
: "${TOMCAT_VERSION:?Set a current Tomcat 9 version}"
app=${APP_NAME:-helloWorld}

dnf install -y java-21-amazon-corretto-devel curl tar gzip
JAVA_HOME=$(dirname "$(dirname "$(readlink -f "$(command -v javac)")")")
curl -fL "https://dlcdn.apache.org/maven/maven-3/$MAVEN_VERSION/binaries/apache-maven-$MAVEN_VERSION-bin.tar.gz" -o /tmp/maven.tgz
mkdir -p /opt/maven
tar -xzf /tmp/maven.tgz -C /opt/maven --strip-components=1
ln -sfn /opt/maven/bin/mvn /usr/local/bin/mvn
export JAVA_HOME M2_HOME=/opt/maven PATH="$PATH:/opt/maven/bin"

curl -fL "https://dlcdn.apache.org/tomcat/tomcat-9/v$TOMCAT_VERSION/bin/apache-tomcat-$TOMCAT_VERSION.tar.gz" -o /tmp/tomcat.tgz
mkdir -p /opt/tomcat
tar -xzf /tmp/tomcat.tgz -C /opt/tomcat --strip-components=1
sed -i 's/port="8080" protocol="HTTP\/1.1"/port="80" protocol="HTTP\/1.1"/' /opt/tomcat/conf/server.xml

cd /root
mvn archetype:generate -DgroupId=vn.edu.rmit -DartifactId="$app" \
  -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false
# Write the dynamic index.jsp shown in Challenge 1 here.
cd "/root/$app"
mvn clean package
test -s "target/$app.war"
install -m 0644 "target/$app.war" "/opt/tomcat/webapps/$app.war"
# Create/enable the systemd unit from Challenge 4, then health-check the URL.
```

The script must create the `tomcat` service user, ownership, `/etc/profile.d/maven.sh`, and systemd unit from prior solutions; enable/start it and poll `http://127.0.0.1/$app/`. The AWS security group must separately allow TCP 80; an in-instance script cannot do that without AWS credentials/IAM permission.

**Alternative.** EC2 User Data/cloud-init is better for first boot; Ansible for idempotent multi-host configuration; Packer for immutable AMIs; Terraform for AWS infrastructure; Docker for portable application packaging. A single Bash script best integrates this week's manual lessons but is harder to maintain at scale.
