# Jenkins Remoting – Project Architecture

## 1. Project Overview

This project demonstrates Jenkins Controller-Agent communication using Docker containers and Jenkins Remoting.

The Jenkins Controller manages jobs, while the Jenkins Agent executes build tasks remotely.

## 2. Architecture Components

| Component | Configuration |
|---|---|
| Jenkins Controller | `jenkins/jenkins:lts-jdk21` |
| Jenkins Agent | `jenkins/inbound-agent:latest-jdk21` |
| Container Platform | Docker Desktop |
| Docker Network | `jenkins-net` |
| Controller Port | 8080 |
| Agent Communication Port | WebSocket |
| Agent Name | `agent-2` |
| Agent Label | `linux-agent` |
| Java Version | JDK 21 |

## 3. Architecture Flow

1. The Jenkins Controller runs inside a Docker container.
2. The Jenkins Agent runs in a separate Docker container.
3. Both containers communicate through the `jenkins-net` Docker network.
4. The Agent connects to the Controller using WebSocket.
5. A Jenkins job is assigned to the Agent using the `linux-agent` label.
6. The Agent executes the build steps and returns the results to the Controller.

## 4. Docker Configuration

- Controller container: `jenkins-controller`
- Agent container: `jenkins-agent`
- Docker network: `jenkins-net`
- Persistent Jenkins data volume: `jenkins_home`

## 5. Expected Result

The Jenkins Agent should appear online in the Jenkins dashboard. A pipeline assigned to the `linux-agent` label should execute on the Agent successfully.

## 6. Security

- Agent secrets must not be committed to GitHub.
- Jenkins credentials should be managed securely.
- Sensitive files and environment variables should be excluded from version control.
