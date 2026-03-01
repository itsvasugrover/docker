# Jenkins Master Docker Compose Setup

This directory contains a Docker Compose configuration to run Jenkins CI/CD server in a containerized environment.

## Services

- **Jenkins**: Runs the latest Jenkins image with persistent storage and Docker socket access for building Docker images within pipelines.

## Prerequisites

- Docker and Docker Compose installed on your system
- Sufficient permissions to run Docker commands (for Docker socket access)

## Running the Setup

1. Clone this repository
2. Navigate to the directory containing `docker-compose.yml`
3. Run the following command:

```bash
docker-compose up -d
```

4. Access Jenkins at `http://localhost:8080`

## Configuration

- **Environment Variables**: The setup includes `SERVICE_URL_JENKINS_8080` for service discovery.
- **Volumes**:
  - `jenkins-home`: Persistent storage for Jenkins configuration and data
  - Docker socket mount: Allows Jenkins to run Docker commands
- **Health Check**: Monitors Jenkins availability with a curl check to the login page

## Coolify Integration

This Docker Compose setup is designed to run in Coolify, a self-hosted deployment platform. It has been tested and configured for Coolify environments.

## Standalone Usage

While this configuration is optimized for Coolify, it should run in standalone Docker environments. However, compatibility with standalone setups has not been fully verified. If you encounter issues running it outside of Coolify, please check Docker permissions and network configurations.

## License

This Docker Compose setup is provided as-is. Jenkins and its dependencies are subject to their respective licenses. Please refer to the official Jenkins documentation for more information on licensing.
