# Week 6: Docker

Page: <https://cosc2767-systems-deployment-and-opertations-guide.pages.dev/sub_pages/week-6-docker-lab.html>

## Concise description

Containerize the delivery chain: understand image/container lifecycle, build Tomcat images with a WAR, deploy remotely from Jenkins over SSH, persist runtime data outside a replaceable container, and use Swarm desired state for replication and self-healing.

## Challenge 1: Persist data with Docker volumes

**Goal.** Make JSP append timestamped accesses to `/usr/local/tomcat/logs/app.log`; Jenkins builds `tomcat:v3`; run `tomcat-container-final-v3` on 8088 with named volume `my-app-logs`; delete/recreate the container and prove old/new logs remain.

Add the essential JSP logic inside `<body>`:

```jsp
<%@ page import="java.io.*, java.util.Date, java.text.SimpleDateFormat" %>
<%
try {
    File logDir = new File("/usr/local/tomcat/logs");
    if (!logDir.exists()) logDir.mkdirs();
    PrintWriter outLog = new PrintWriter(
        new FileWriter("/usr/local/tomcat/logs/app.log", true));
    outLog.println(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss")
        .format(new Date()) + " - Page accessed by a user.");
    outLog.close();
} catch (IOException e) { e.printStackTrace(); }
%>
```

The remote deployment's core commands are:

```bash
cd /home/dockeradmin
docker volume inspect my-app-logs >/dev/null 2>&1 || docker volume create my-app-logs
docker build -t tomcat:v3 .
docker rm -f tomcat-container-final-v3 >/dev/null 2>&1 || true
docker run -d --name tomcat-container-final-v3 \
  -p 8088:8080 \
  -v my-app-logs:/usr/local/tomcat/logs \
  tomcat:v3
```

Before this block Jenkins must verify exactly one `target/*.war`, remove stale remote WARs, `scp` the artifact, and use verified SSH host keys. Visit `http://<Docker-IP>:8088/simpleWebProject/` 5-6 times, then:

```bash
docker exec tomcat-container-final-v3 cat /usr/local/tomcat/logs/app.log
docker rm -f tomcat-container-final-v3
docker volume inspect my-app-logs
# Run Jenkins again, then inspect app.log; old entries must remain.
```

A named volume has a lifecycle independent of the container's deleted writable layer. Do not run `docker volume rm` or prune volumes if the data matters.

**Alternative.** A bind mount gives a predictable host path but couples deployment to that host. Logging to stdout plus CloudWatch/Loki/Fluent Bit is preferable for production containers but would not demonstrate volume persistence. EFS/NFS supports multi-host shared storage but is unnecessary here.

## Challenge 2: Scale with Docker Swarm

**Goal.** In a single-node Swarm, run service `my-webapp` with three `tomcat:v3` replicas, publish 8090->8080, mount `my-app-logs`, forcibly delete one task container, and observe automatic replacement while the site remains available.

```bash
docker image inspect tomcat:v3 >/dev/null
docker volume inspect my-app-logs >/dev/null
docker swarm init --advertise-addr <Docker-server-private-IP>
docker service create \
  --name my-webapp \
  --replicas 3 \
  --publish published=8090,target=8080 \
  --mount type=volume,source=my-app-logs,destination=/usr/local/tomcat/logs \
  tomcat:v3
docker service ls
docker service ps my-webapp
curl -fsS http://127.0.0.1:8090/simpleWebProject/
```

Select only a task container and test reconciliation:

```bash
docker ps --filter label=com.docker.swarm.service.name=my-webapp
docker rm -f <one-container-id>
docker service ps my-webapp
docker service ls                 # wait for 3/3 again
```

Swarm compares actual state with the desired three replicas and schedules a replacement. Its routing mesh accepts service traffic on 8090. Three replicas on one EC2 host survive container failure, **not host failure**. In multi-node Swarm, push the image to a registry and use shared storage or centralized logs; local images/volumes do not follow tasks to another node.

**Alternative.** Multiple `docker run` commands lack desired-state recovery and routing mesh. Compose scaling is useful for single-host development but does not teach cluster orchestration. Kubernetes/ECS provide richer production scheduling but are too large a conceptual jump for this Docker-native challenge.
