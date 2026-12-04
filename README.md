# Docker DevOps Practice

**Deepak Tripathi | Aspiring DevOps Engineer**

A hands-on Docker project that packages a responsive DevOps portfolio website into a custom Nginx image and deploys it on an Ubuntu AWS EC2 instance.

## Project overview

- Base image: `nginx:latest`
- Custom image: `deepak-web:v1`
- Container: `deepak-con`
- Host port: `8081`; container port: `80`
- Environment: Ubuntu, AWS EC2, Docker CE

## Deployment workflow

```mermaid
flowchart LR
    A[HTML + Dockerfile] --> B[Build image]
    B --> C[Run container]
    C --> D[Verify website]
```

## Repository files

| File | Purpose |
| --- | --- |
| Dockerfile | Builds the custom image using Nginx |
| index.html | Colorful DevOps portfolio website |
| README.md | Project setup and deployment guide |

## Run the project

Prerequisite: Docker Engine installed and running.

```bash
git clone https://github.com/deepaktripathi65-ai/docker-devops-practice.git
cd docker-devops-practice
docker build -t deepak-web:v1 .
docker run -d --name deepak-con -p 8081:80 deepak-web:v1
docker ps
curl -f http://localhost:8081
```

On the Docker host, browse to `http://localhost:8081`. If deployed on a public EC2 instance, allow inbound TCP 8081 from your own public IP in its security group and browse to `http://<EC2-PUBLIC-IP>:8081`.

## Completed hands-on exercises

- Installed and verified Docker CE on Ubuntu.
- Pulled Ubuntu and Nginx images.
- Created interactive and detached containers.
- Practiced container lifecycle operations and troubleshooting.
- Published Nginx using host-to-container port mapping.
- Deployed custom HTML using `docker cp`.
- Built a custom image with a Dockerfile.
- Ran the custom image and verified the website in a browser.

## Troubleshooting notes

- Use `docker ps -a` to check stopped containers and `docker logs deepak-con` to inspect logs.
- Use port 80 inside the Nginx container and port 8081 on the host.
- Run `docker exec deepak-con nginx -t` to check the Nginx configuration.
- Restart an existing container with `docker restart deepak-con`; rebuilding is not needed for a simple restart.

## Next learning milestones

Docker volumes, networking, Compose, and Docker Hub publishing.

## Related CI/CD projects

- [Jenkins Pipeline with Apache deployment](https://github.com/deepaktripathi65-ai/jenkins-first-pipeline)
- [Jenkins Docker website pipeline](https://github.com/deepaktripathi65-ai/jenkins-docker-project)
- [Sunrise DevOps CI/CD pipeline](https://github.com/deepaktripathi65-ai/sunrise-devops-pipeline)

## Author

[Deepak Tripathi](https://github.com/deepaktripathi65-ai)
