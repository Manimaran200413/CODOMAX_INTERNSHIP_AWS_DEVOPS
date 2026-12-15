# Automated Docker Deployment on AWS EC2 using Jenkins

A CI/CD deployment project in which a **Jenkins** server running on AWS EC2 connects over SSH to a separate **Docker server** (EC2), pulls a ready-made image from **Docker Hub**, and runs it as a container, so the web application is publicly available.

> Codomax Internship | Module 04 | Automated Deployment

| | |
|---|---|
| **Docker Hub image** | `manimaran04/calculator:latest` |
| **Application** | Calculator web app (Python, listens on port 5000) |
| **Cloud region** | AWS Asia Pacific (Mumbai), `ap-south-1` |
| **Live port** | `8081` (mapped to container port `5000`) |

---

## Architecture

```
Jenkins (EC2 #1)  --SSH-->  Docker server (EC2 #2)  --pull-->  Docker Hub
                                   |
                  runs container "myapp"  (host 8081 -> container 5000)
                                   |
                  Browser: http://<DOCKER_SERVER_PUBLIC_IP>:8081
```

## Environment

| | Jenkins server | Docker server |
|---|---|---|
| Name | `jenkins-server` | `docker-host` |
| Instance type | c7i-flex.large | t3.small |
| OS | Ubuntu 24.04 LTS | Ubuntu 24.04 LTS |
| Software | OpenJDK 21, Jenkins 2.580.3 | Docker 29.1.3 |
| Open ports | 22, 8080 | 22, 80, 443, 8081 |

## Tools Used

AWS EC2, Jenkins (Pipeline, SSH Agent plugin), Docker, Docker Hub, Ubuntu Linux

---

## Setup Guide

### 1. Launch two EC2 instances
Create `jenkins-server` and `docker-host` (Ubuntu) in the same region.

![EC2 instances](docs/screenshots/04-ec2-both-instances.png)

### 2. Install Java and Jenkins (on `jenkins-server`)
```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
# add the Jenkins apt repository (see https://www.jenkins.io/doc/book/installing/linux/)
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
java --version
jenkins --version
```
Open `http://<JENKINS_PUBLIC_IP>:8080`, unlock Jenkins with the initial admin password and create the admin user.

![Jenkins installed](docs/screenshots/02-jenkins-installed.png)
![Jenkins dashboard](docs/screenshots/03-jenkins-dashboard.png)

### 3. Install Docker (on `docker-host`)
```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
docker --version
```

![Docker installed](docs/screenshots/05-docker-installed.png)

### 4. Add the SSH credential in Jenkins
**Manage Jenkins > Credentials > Global > Add Credentials**

- Kind: SSH Username with private key
- ID: `docker-server-ssh`
- Username: `ubuntu`
- Private key: contents of your `.pem` key file

![Credentials](docs/screenshots/06-jenkins-credentials.png)

### 5. Install the SSH Agent plugin
**Manage Jenkins > Plugins > Available plugins > SSH Agent > Install**

![SSH Agent plugin](docs/screenshots/07-ssh-agent-plugin.png)

### 6. Create the pipeline job
**New Item > Pipeline** named `docker-web-hosting`, then paste the script below.

```groovy
pipeline {
    agent any
    environment {
        IMAGE       = 'manimaran04/calculator:latest'
        DOCKER_HOST = '<DOCKER_SERVER_PUBLIC_IP>'
        CONTAINER   = 'myapp'
    }
    stages {
        stage('Deploy to Docker server') {
            steps {
                sshagent(credentials: ['docker-server-ssh']) {
                    sh """
                    ssh -o StrictHostKeyChecking=no ubuntu@${DOCKER_HOST} '
                        docker pull ${IMAGE}
                        docker rm -f ${CONTAINER} || true
                        docker run -d --name ${CONTAINER} \\
                          --restart unless-stopped -p 8081:5000 ${IMAGE}
                        docker ps
                    '
                    """
                }
            }
        }
    }
}
```

![Pipeline script](docs/screenshots/08-pipeline-script.png)

### 7. Open port 8081
Add an inbound rule (Custom TCP, port `8081`) to the Docker server's security group.

![Security group](docs/screenshots/10-security-group.png)

### 8. Run the pipeline
Click **Build Now**. A successful run ends with `Finished: SUCCESS`.

![Console output](docs/screenshots/09-console-success.png)
![Jenkins jobs](docs/screenshots/12-jenkins-jobs.png)

---

## Result

The application is available at `http://<DOCKER_SERVER_PUBLIC_IP>:8081`.

![Application running](docs/screenshots/11-app-running.png)

### Verify on the Docker server
```bash
docker ps
docker logs myapp
curl http://localhost:8081
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `No such DSL method 'sshagent'` | Install the SSH Agent plugin and restart Jenkins |
| `Permission denied (publickey)` | Check the username (`ubuntu`) and the private key in the credential |
| `permission denied ... docker.sock` | `sudo usermod -aG docker ubuntu`, then reconnect |
| Site does not open | Allow port 8081 in the security group |
| `port is already allocated` | The pipeline removes `myapp` first; otherwise change the host port |

## Security Notes

- No keys, passwords or tokens are stored in this repository. The private key lives only in the Jenkins credential store.
- Restrict SSH (22) and Jenkins (8080) to your own IP instead of `0.0.0.0/0`.
- Stop or terminate the EC2 instances after the demo to avoid AWS charges.

## Optional: add CI with GitHub Actions

To build, test and push the image automatically on every `git push`, add `.github/workflows/ci.yml` and store `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` as repository secrets (never commit them).

```yaml
name: CI - Build, Test and Push
on:
  push:
    branches: [ main ]
jobs:
  build-test-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build image
        run: docker build -t ${{ secrets.DOCKERHUB_USERNAME }}/calculator:latest .
      - name: Smoke test
        run: |
          docker run -d --name test -p 5000:5000 ${{ secrets.DOCKERHUB_USERNAME }}/calculator:latest
          sleep 5
          curl -f http://localhost:5000
          docker rm -f test
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - name: Push image
        run: docker push ${{ secrets.DOCKERHUB_USERNAME }}/calculator:latest
```

## Author

**Manimaran P G**, Computer Science and Engineering
GitHub: `<your-github-link>` | LinkedIn: `<your-linkedin-link>`
