# CSC418 Assignment 3: Jenkins CI for the Assignment Submission Portal

## Run locally (Node.js)
- `node server.js`, then open http://localhost:3000
- With the server running, run `node --test` in a second terminal
- Report receiver (on the host, outside Docker): `node receiver.js` (port 5001)

## Jenkins setup (Docker Desktop)
1. `docker compose up -d controller`, then open http://localhost:8080
2. Get the initial password: `docker exec fa23-bai-034-jenkins-controller cat /var/jenkins_home/secrets/initialAdminPassword`
3. Install the suggested plugins
4. Set the Built-In Node executors to 0
5. Create the permanent agent `fa23-bai-034-linux` (same label, 1 executor, remote root `/home/jenkins/agent`)
6. Create a `.env` file containing `AGENT_SECRET=<secret>` (never commit it)
7. `docker compose up -d --build agent`
8. Create the Pipeline job `fa23-bai-034-assignment-pipeline` using "Pipeline script from SCM" (this repository, branch `*/main`, script path `Jenkinsfile`)
9. Run it once to register SCM polling