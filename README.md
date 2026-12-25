# Jenkins Remoting Using Docker

A hands-on project demonstrating Jenkins Controller-Agent communication using Docker Desktop, Jenkins Remoting, and a Jenkins Pipeline.

## Project Objectives

- Set up a Jenkins Controller using Docker.
- Configure a separate Jenkins Agent container.
- Establish Controller-Agent communication using WebSocket.
- Execute build tasks on a remote Jenkins Agent.
- Verify the execution environment using a Jenkins Pipeline.

## Technologies Used

- Jenkins
- Docker Desktop
- Docker Compose
- Java JDK 21
- Jenkins Remoting
- Git and GitHub
- Groovy (Jenkinsfile)

## Architecture

```text
              Developer
                  |
                  v
           Jenkins Controller
             Port: 8080
                  |
          WebSocket Connection
                  |
                  v
            Jenkins Agent
              agent-2
             linux-agent
                  |
                  v
          Build Execution
```

## Project Structure

```text
CodeAlpha_Jenkins_Remoting/
│
├── Jenkinsfile
├── README.md
├── .gitignore
│
├── docs/
│   └── architecture.md
│
└── screenshots/
```

## Jenkins Configuration

| Setting | Value |
|---|---|
| Controller | jenkins-controller |
| Agent | agent-2 |
| Agent Label | linux-agent |
| Docker Network | jenkins-net |
| Java Version | JDK 21 |
| Connection | WebSocket |

## Pipeline Stages

1. **Environment Information** – Displays the Agent hostname, username, working directory, and Java version.
2. **Build Verification** – Verifies Controller-Agent communication.
3. **Post Build** – Displays the build success or failure message.

## Expected Outcome

The Jenkins Pipeline executes on the remote Docker-based Agent and confirms successful Controller-Agent communication.

## Author

Omshri Singh

## Internship

CodeAlpha – Jenkins Remoting Task
