# Jenkins with Docker CLI — Windows Setup

## Step A — Stop and remove the current container (if one exists)

PowerShell or Git Bash (same syntax for this part):

```bash
docker stop jenkins
docker rm jenkins
```

---

## Step B — Build the custom image

Create a folder for the build files.

**PowerShell:**

```powershell
mkdir jenkins-docker
cd jenkins-docker
```

**Git Bash:**

```bash
mkdir jenkins-docker
cd jenkins-docker
```

Then create `Dockerfile` in that folder with this exact content (same as the Mac version):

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

Build it (same command, both terminals):

```bash
docker build -t jenkins-with-docker .
```

---

## Step C — Run the new container

This is where Windows differs. With Docker Desktop + WSL2 backend, the socket is exposed at the same path Linux uses (`/var/run/docker.sock`) — Docker Desktop handles that translation for you. That part is actually identical to Linux/Mac. The difference is just shell syntax for multi-line commands, and the `stat` command (which doesn't exist natively on Windows).

**PowerShell version:**

```powershell
docker run -d `
  --name jenkins `
  -p 8080:8080 -p 50000:50000 `
  -v jenkins_home:/var/jenkins_home `
  -v /var/run/docker.sock:/var/run/docker.sock `
  --group-add 999 `
  jenkins-with-docker
```

**Git Bash version:**

```bash
docker run -d \
  --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --group-add 999 \
  jenkins-with-docker
```

### Important difference from the Mac command — read this

The Mac version used `--group-add $(stat -f '%g' /var/run/docker.sock)`. Here that's replaced with a hardcoded `--group-add 999`. Here's why, and what to actually do:

- `stat -f` is macOS-only syntax; it doesn't exist on Windows/Git Bash, so that exact substitution won't work here.
- `999` is the *typical* GID for the `docker` group inside Docker Desktop's WSL2 VM, but it's not guaranteed — it can vary.

**Check yours first, don't trust the guess of 999.** Open a WSL2 terminal (or Git Bash) and run:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock alpine stat -c '%g' /var/run/docker.sock
```

Whatever number that prints, use that in place of `999` above.

---

## Verify it worked

Same checks as before:

```bash
docker ps
```

You should see the new `jenkins` container running. Then:

```bash
docker exec jenkins docker ps
```

If this lists containers instead of throwing a permission or "not found" error, it worked — Jenkins can now talk to Docker.
