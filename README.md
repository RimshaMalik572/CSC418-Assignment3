# CSC418 Assignment 3: Jenkins CI for the Assignment Submission Portal

**Registration number:** FA23-BAI-034

The portal accepts a student name, registration number, assignment title and submission URL. It validates the input, saves valid submissions and displays them. Jenkins tests every change and sends a JSON report to a local receiver.

## Architecture

| Component | Name |
|---|---|
| Controller container | `fa23-bai-034-jenkins-controller` (1.5 CPU, 2 GB) |
| Agent container | `fa23-bai-034-jenkins-agent` (1 CPU, 1 GB) |
| Agent node and label | `fa23-bai-034-linux` |
| Pipeline job | `fa23-bai-034-assignment-pipeline` |
| Controller volume | `fa23-bai-034-jenkins-home` |
| Agent workspace volume | `fa23-bai-034-agent-workspace` |
| Docker network | `fa23-bai-034-jenkins-network` |

The Controller has 0 built-in executors. It schedules jobs and keeps build history, while the Agent runs the builds.

## Prerequisites

- Docker Desktop (WSL 2 backend)
- Node.js and Git

The project is written in Node.js and has no external packages.

## Run the application locally

```powershell
git clone https://github.com/RimshaMalik572/CSC418-Assignment3.git
cd CSC418-Assignment3
node server.js
```

Open http://localhost:3000. To run the tests, keep the server running and use a second terminal:

```powershell
npm test
```

## Start the report receiver

Run this on the host computer, outside Docker, **before** running the pipeline:

```powershell
node receiver.js
```

It listens on port 5001. The Agent sends reports to `http://host.docker.internal:5001/report`.

## Jenkins setup

1. Start the Controller: `docker compose up -d controller`
2. Open http://localhost:8080. Get the initial password with:
   `docker exec fa23-bai-034-jenkins-controller cat /var/jenkins_home/secrets/initialAdminPassword`
3. Install the suggested plugins and create an admin user.
4. Set the Built-In Node **Number of executors** to `0`.
5. Create a permanent agent named `fa23-bai-034-linux` with the same label, 1 executor, remote root `/home/jenkins/agent`, launched by connecting to the Controller (WebSocket).
6. Create a `.env` file containing `AGENT_SECRET=<secret shown on the agent page>`. Never commit this file.
7. Start the Agent: `docker compose up -d --build agent`
8. Create the Pipeline job `fa23-bai-034-assignment-pipeline` using **Pipeline script from SCM** (Git, this repository, branch `*/main`, script path `Jenkinsfile`).
9. Run the job once to register SCM polling.

## Pipeline stages

1. **Checkout:** gets the revision that triggered the build
2. **Environment Check:** shows job name, build number and Agent name
3. **Install Dependencies:** runs `npm install`
4. **Test:** starts the server and runs the automated tests
5. **Generate Report:** creates `test-report.json` from the actual results
6. **Archive Artifacts:** keeps `test-report.json`, `test-results.tap` and `server.log`
7. **Send Report:** posts the JSON report to the receiver

The job is triggered by **SCM Polling** (about every 2 minutes). A failed test marks the build as `FAILURE`, and the report is still generated, archived and sent.

## Test cases

| Test case | Expected result |
|---|---|
| Complete details and valid URL | Saved successfully |
| Missing registration number | Rejected |
| Invalid submission URL | Rejected and not saved |

## Queue demonstration

```powershell
docker stop fa23-bai-034-jenkins-agent
# Click "Build Now": the build waits in the queue
docker start fa23-bai-034-jenkins-agent
# The queued build runs
```

## Resource monitoring

```powershell
docker stats --no-stream fa23-bai-034-jenkins-controller fa23-bai-034-jenkins-agent
```