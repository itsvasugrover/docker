# Artifactory Docker Compose Setup

This directory contains a Docker Compose configuration to run JFrog Artifactory Community Edition for C++ using a Derby database.

## Prerequisites

- Docker
- Docker Compose

## Usage

1. Ensure Docker and Docker Compose are installed on your system.
2. Clone or download this repository.
3. Navigate to the directory containing `docker-compose.yml`.
4. Run the following command to start Artifactory:

   ```bash
   docker-compose up -d
   ```

5. Artifactory will be available at:
   - Main interface: http://localhost:8081
   - Admin interface: http://localhost:8082

## Stopping the Service

To stop and remove the containers:

```bash
docker-compose down
```

## Configuration

The Docker Compose file sets the following environment variables:

- `JF_SHARED_DATABASE_TYPE=derby`: Uses the embedded Derby database
- `JF_SHARED_DATABASE_ALLOWNONPOSTGRESQL=true`: Allows non-PostgreSQL databases

Ports 8081 and 8082 are exposed on the host machine.

## License

This Docker Compose setup is provided as-is. JFrog Artifactory and its dependencies are subject to their respective licenses. Please refer to the official JFrog Artifactory documentation for more information on licensing.

Note: JFrog Artifactory Community Edition itself is licensed under the Apache License 2.0.

## Notes

- The container is configured to restart automatically unless stopped manually.
- This setup uses the latest available version of the Artifactory C++ CE image.
- Ports are not exposed externally; access the service through Docker networking if needed.
