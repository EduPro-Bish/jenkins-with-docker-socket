# Jenkins with Docker CLI — Mac Setup

## Step A — Stop and remove the current container

```bash
docker stop jenkins
docker rm jenkins
```

This is safe — `jenkins_home` is a named volume, not tied to the container, so your jobs, build history, and credentials all survive.

---

## Step B — Build a custom Jenkins image with Docker CLI included

On your Mac, in a terminal:

```bash
mkdir -p ~/jenkins-docker
cd ~/jenkins-docker
```

Create a file named `Dockerfile` in that folder with this content:

```dockerfile
FROM jenkins/jenkins:lts-jdk17
USER root

# Install Docker CLI (just the client, not the daemon — we'll talk to the host's daemon via the mounted socket)
RUN apt-get update && \
    apt-get install -y ca-certificates curl gnupg && \
    install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg && \
    chmod a+r /etc/apt/keyrings/docker.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" > /etc/apt/sources.list.d/docker.list && \
    apt-get update && \
    apt-get install -y docker-ce-cli docker-compose-plugin && \
    rm -rf /var/lib/apt/lists/*

USER jenkins
```

Build it:

```bash
docker build -t jenkins-with-docker .
```

---

## Step C — Run the new container, with `docker.sock` mounted

On macOS with Docker Desktop, the correct socket path to mount is:

```bash
docker run -d \
  --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --group-add $(stat -f '%g' /var/run/docker.sock) \
  jenkins-with-docker
```

### What's different from a Linux setup, and why

- **No `/usr/bin/docker:/usr/bin/docker` mount** — that binary is now baked into the image itself in Step B, so we don't need to borrow it from the host. On Mac, the host binary isn't even Linux-compatible anyway, so that approach would've failed regardless.
- **`--group-add $(stat -f '%g' /var/run/docker.sock)`** — on Docker Desktop for Mac, the socket inside the VM has a specific group ID. This lets the `jenkins` user inside the container actually use it, instead of getting a permission-denied error.
- **Same `jenkins_home` volume reused** — your existing job, `docker-demo-app`, will still be there.

---

## Verify it worked

Check the container is running:

```bash
docker ps
```

You should see your new `jenkins` container. Visit `http://localhost:8080` — same Jenkins UI, same job, as before (since `jenkins_home` was preserved).

Then confirm Docker is reachable from inside the container:

```bash
docker exec jenkins docker ps
```

If that lists your Docker containers (instead of erroring), the fix worked.

---
