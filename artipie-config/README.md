# Artipie Docker Setup

This directory provides a Docker Compose configuration to run Artipie, a binary artifact management tool.

## Prerequisites

- Docker
- Docker Compose

## Quick Start

1. Start the service:

   ```bash
   docker-compose up -d
   ```

2. The service will be available at:
   - **Main Port:** `http://localhost:8085`
   - **Dashboard/API Port:** `http://localhost:8086`

3. Stop the service:

   ```bash
   docker-compose down
   ```

## Configuration

- **docker-compose.yml**: Defines the service configuration. Be aware ports are mapped to `8085` (main) and `8086` (dashboard) on the host.
- **artipie.yml**: Artipie configuration file mapped to `/etc/artipie/artipie.yml`.
- **repo/**: Directory mapped to storing artifacts.

## Data

Artifacts are stored in the `repo/` directory in the project root. This directory is persisted between container restarts but ignored by git.

## License

This Docker Compose setup is provided as-is. Artipie and its dependencies are subject to their respective licenses. Please refer to the official Artipie documentation for more information on licensing.
