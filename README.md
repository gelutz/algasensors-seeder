# AlgaSensors Generator

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.6-6DB33F?logo=springboot&logoColor=white)

Mock temperature data generator for development and testing. Fetches sensors from the Manager service and sends simulated temperature readings to the Processor service at regular intervals.

## Overview

The Generator service performs two scheduled tasks:

- **Sensor Refresh** (every 3 minutes): Fetches the list of available sensors from Manager
- **Temperature Sending** (every 3 seconds): Generates and sends mock temperature readings for each sensor

Temperature values start at a random point around 25°C (±10°C) and vary randomly by 1-5°C on each cycle.

## Running

### Development

1. Load environment variables:
   ```bash
   set -a; source .env.dev; set +a
   ```
   (Works in bash/zsh)

2. Start the development server:
   ```bash
   ./gradlew bootRun
   ```

The service will start on port 8083.

### Docker Compose

Start via docker-compose from the root directory:

```bash
docker-compose up generator -d
```

## Environment

Key environment variables (see `.env.dev` for all options):

- `SPRING_APPLICATION_NAME=generator` - Service name
- `SERVER_PORT=8083` - HTTP port
- `APP_SERVICES_MANAGER_URL` - Manager service URL
- `APP_SERVICES_MANAGER_PORT` - Manager service port
- `APP_SERVICES_PROCESSOR_URL` - Processor service URL
- `APP_SERVICES_PROCESSOR_PORT` - Processor service port

## Related Services

- [Manager Service](../manager/README.md) - Device management (sensor source)
- [Processor Service](../processor/README.md) - Data processing (temperature destination)
- [Monitor Service](../monitor/README.md) - Temperature monitoring
- [Client](../client/README.md) - Web dashboard

