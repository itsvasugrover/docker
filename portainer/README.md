# Portainer Docker Compose Setup

A simple and generic Docker Compose configuration for running Portainer, a lightweight management UI for Docker environments.

## Overview

This setup deploys Portainer Community Edition (CE) LTS version in a containerized environment. Portainer provides a web-based interface for managing Docker containers, images, networks, and volumes.

## Features

- **Portainer CE LTS**: Uses the Long Term Support version for stability
- **Persistent Data**: Data is stored in a named Docker volume
- **Docker Socket Access**: Full access to Docker daemon for container management
- **HTTPS Support**: Secure access via port 9443
- **HTTP Access**: Alternative access via port 8050
- **Custom Network**: Isolated network for better security

## Prerequisites

- Docker installed and running
- Docker Compose installed
- At least 4GB of available RAM
- At least 2GB of available disk space

## Quick Start

1. **Clone or download** this repository to your local machine

2. **Navigate to the directory**:
   ```bash
   cd portainer
   ```

3. **Start Portainer**:
   ```bash
   docker-compose up -d
   ```

4. **Access Portainer**:
   - **HTTPS**: Open your browser and go to `https://localhost:9443`
   - **HTTP**: Open your browser and go to `http://localhost:8050`

5. **Initial Setup**:
   - On first access, you'll be prompted to create an admin user
   - Choose a strong password for the admin account

## Configuration

### Ports

- **9443**: HTTPS port (recommended for production)
- **8000** (internal) / **8050** (external): HTTP port

### Volumes

- `portainer_data`: Named volume for storing Portainer data and configurations

### Networks

- `portainer_network`: Custom bridge network for isolation

## Environment Variables

You can customize the deployment by setting environment variables in the `docker-compose.yaml`:

```yaml
services:
  portainer:
    environment:
      - TZ=America/New_York  # Set timezone
```

## Security Considerations

⚠️ **Important Security Notes:**

1. **Docker Socket Access**: This setup mounts the Docker socket (`/var/run/docker.sock`) into the container, giving Portainer full access to your Docker daemon. This is required for functionality but represents a security risk.

2. **Network Exposure**: By default, Portainer is accessible from any network interface. Consider restricting access in production environments.

3. **HTTPS Recommended**: Always use HTTPS (port 9443) in production environments.

4. **Firewall**: Configure your firewall to restrict access to Portainer ports.

### Production Recommendations

For production deployments, consider:

- Using a reverse proxy (nginx, traefik) for SSL termination
- Implementing authentication and authorization
- Restricting network access
- Regular backups of the `portainer_data` volume

## Usage

Once Portainer is running:

1. **Connect to Docker Environment**:
   - Portainer will automatically detect the local Docker environment
   - You can add remote Docker hosts or Kubernetes clusters

2. **Manage Resources**:
   - View and manage containers, images, networks, and volumes
   - Create and deploy stacks using Docker Compose
   - Monitor resource usage and logs

3. **User Management**:
   - Create additional users and teams
   - Set up role-based access control

## Stopping and Removing

To stop Portainer:
```bash
docker-compose down
```

To stop and remove all data (including the volume):
```bash
docker-compose down -v
```

## Troubleshooting

### Common Issues

1. **Port Already in Use**:
   - Change the port mappings in `docker-compose.yaml`
   - Check if other services are using ports 9443 or 8050

2. **Permission Denied**:
   - Ensure Docker daemon is running
   - Check user permissions for Docker socket access

3. **Container Won't Start**:
   - Check Docker logs: `docker-compose logs portainer`
   - Verify system resources (RAM, disk space)

4. **Cannot Access Web UI**:
   - Verify container is running: `docker-compose ps`
   - Check firewall settings
   - Try accessing via different ports

### Logs

View Portainer logs:
```bash
docker-compose logs -f portainer
```

### Reset

To completely reset Portainer:
```bash
docker-compose down -v
docker-compose up -d
```

## Updating

To update Portainer to the latest LTS version:

1. Pull the latest image:
   ```bash
   docker-compose pull
   ```

2. Restart the container:
   ```bash
   docker-compose up -d
   ```

## Support

- **Portainer Documentation**: [https://docs.portainer.io](https://docs.portainer.io)
- **Portainer Community**: [https://forum.portainer.io](https://forum.portainer.io)
- **GitHub Issues**: [https://github.com/portainer/portainer/issues](https://github.com/portainer/portainer/issues)

## License

This Docker Compose setup is provided as-is. Portainer itself is licensed under the zlib license.
