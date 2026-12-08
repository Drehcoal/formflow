# Phase 0 Design Worksheet: FormFlow

## 1. What the brief is asking for
(The four wishes in my own words, and my one -sentence idea)
Formflow is a three-tier containerized web application i.e frontend, backend and database,that allows users create,submit and manage forms securely deployed automatically to azure VM through Github Actions CI/CDpipeline.
Security by isolation kept database and backend API inaccessible to the public internet only frontend via port 80
stable environment was achieved by containerization of the three-tiers in docker containers so it runs identically on the laptop and in the cloud
Automated traceable releases builds and tag docker images automatically on every push to Main so deployents are repeatable and easy to rollback if something fails.
zero leaked secrets kept all passswords,api keys,ssh credentials out of git hub and docker loading them safely frm .en and github secrets.
## 2.1 Tier boundaries
(A digram, then a table: container, what is inside,who can reach it, why it is separate )
Container/tier	What’s inside	Who can reach it	Why its separate
Frontend	Web UI assets and Nginx reverse proxy	Public internet via port 80 (frontend-net)	Act as single-entry point, serving static files and forwarding “/api” traffic safely to the backend
Backend API	Application server, API routes and business logic	Only front end over port 80 (frontend-net) not reachable directly from outside	Keeps business logic and authentication hidden behind the reverse proxy so external user cannot hit internal endpoints directly  
Database	PostgreSQL database and persistent data volume	Only backend over backend-net (isolated private network)	Protects stored user records from  direct external access; even the public-facing frontend container cannot touch the database directly

## 2.2 Versioning and tagging strategy
(the tag format, how i know which tag is liveon my computer, in Github and in te VM)
Every Docker image is tagged with the short Git commit SHA (eg 'a1b2c3d') alongside 'latest' when pushed to docker hub.
I know tag is live cause on azure VM, the active 'IMAG_TAG'environment variable (and 'docker compose -f docker.prod.yml ps' / 'docker inspec') shows the exact commit SHA currently running, which matches the commit hash in Github Actions.
Pushing code to 'main' triggers github action $\rightarrow$ builds fronted and backend image $\rightarrow$ tags them with the commit SHA $\rightarrow pushes them to the docker hub $\rightarrow connects to the Azure VM via SSH to pull the new tag restart containers with 'docker compose -f docker-compose.prod.yml up -d'
Rollback steps
SSH into the Azure VM ('ssh -i /. ssh/<key> <user>@<vm_-ip>')
Go to '~formflow' and set 'export IMAGE_TAG=<previous-woking-commit-sha>'
Pull the known working images ('docker compose -f docker-compose.prod.yml pull) and restart ('docker compose - docker -compose .prod. yml up -d)
vVerify health with 'Curl http://locahost/api/health
## 2.3 Secrets handling planSecret / Variable Name	What uses it	Where it lives on my computer	Where it lives on Github	Where it lives on VM
(A table of every secret: what uses it. where it lives on my computer, in Github and on the vm)
‘POSTGRES_USER / POSTGRES_PASSWORD / POSTGRES_DB’	‘db’ and ’backend’containers	‘.env file (gitignored)	Not stored on Github (or stored in Github Secrets I injected at deploy)	VM ‘ .env file inside ‘ ~/formflow’
‘DATABASE_URL’	‘backend’ container	Local ‘ .env’ file (gitignored)	Not stored in Github	VM ‘ .env’ file inside ‘~/formflow’
‘JWT_SECRET’ * (or app secret key) *	‘backend’ container	Local ‘ .env’ file (gitignored)	Not stored in Github	VM ‘ .env’ file inside ‘~/formflow’
‘DOCKERHUB_USERNAME’ & ‘DOCKERHUB_TOKE’	Github actions CI/CD workflow	Not stored in repo (used via ‘docker login locally)	Github repository Secrets (‘settings>Secrets and variables > Actions)	Authorized public key in ‘~/. ssh/authorized_keys’ on VM
‘AZURE_VM_HOST‘AZURE_VM_USER’, ‘AZURE_SSH_KEY’	Github actions deploy job	Private SSH key in  ‘~/. ssh/’	Github Repository Secrets (Settings >and variables >Actions’)	Authorized public key in ‘~/. Ssh/authorized_keys’ on the VM
No secret code is ever hardcoded in source code. dockerfiles, or compose files, and  '.env' isexcluded via '.gitignore' so no secret is ever comiited to fit

## Notes where the build differs from this worksheet
(one line for each difference, with the reason)
Directory & Repository restructuring orignally I intialized the project inside nested folders and I didnt track nor commit the right folder and pushed another folder not the main folder to Github which prevented github action from detecting '.github/workflows/I rebuilt it tracked,commited while creating fresh docker hub and Git hub repositories so CI/CDtriggers reliably
Instead of using a single default bridge network,i explicitly configured two docker networks so 'FRONTEND' and 'DB'have zero direct network path to each other.
Instead of mannually bumping versions ('v1.0.0), the CI/CD pipelineautomatically tags images with the Git commitSHA to every deployment maps 1-to-1 to a specific commit without overwriting older tgs