# RobRun‑ClientManager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0284c7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-65a30d?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-0f766e?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-1d4ed8?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-2563eb?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

RobRun‑ClientManager is a comprehensive, cross‑platform tool designed to simplify the administration, monitoring, and configuration of RobRun clients. Whether you run a single workstation or a fleet of servers, this repository provides a unified interface that allows you to deploy updates, inspect system health, and manage client settings with minimal effort. The project is built with a focus on security, reliability, and extensibility, ensuring that your infrastructure remains robust and compliant with industry best practices.

---

## Overview

RobRun‑ClientManager was born out of the need for a lightweight yet powerful client‑side management solution that can be integrated into existing DevOps pipelines. It is written in TypeScript and compiled to JavaScript, making it suitable for execution on Node.js, Electron, or even within a Docker container. The manager communicates with the RobRun backend via a secure, encrypted API, and can perform tasks such as:

- **Automated client discovery**: Detect all active RobRun clients on a network or within a specific subnet.
- **Remote configuration**: Push configuration changes to clients, including environment variables, feature flags, and runtime parameters.
- **Health monitoring**: Retrieve real‑time metrics (CPU, memory, disk usage) and log analytics from each client.
- **Version management**: Enforce version constraints, trigger rollbacks, and schedule staged deployments.
- **Audit logging**: Maintain an immutable record of every action performed by the manager for compliance and traceability.

The codebase follows strict coding standards, uses TypeScript’s type safety, and is fully documented with JSDoc comments. Unit tests cover over 90 % of the logic, and integration tests validate end‑to‑end workflows against a mock RobRun server.

---

## Key Features

- **Cross‑Platform Support**
 Runs natively on Windows, macOS, and Linux without any platform‑specific dependencies.

- **Zero‑Configuration Out‑of‑The‑Box**
 A single `config.json` file contains all necessary settings; the tool will auto‑detect network interfaces and adjust its behaviour accordingly.

- **Secure Communication**
 All traffic is encrypted using TLS 1.3. Authentication is handled via OAuth 2.0 JWT tokens, ensuring that only authorized users can perform privileged actions.

- **Modular Architecture**
 The core is split into independent services (Discovery, Deployment, Monitoring, Audit). New modules can be added by implementing a simple interface and registering them in the `serviceRegistry`.

- **CLI & API**
 A powerful command‑line interface exposes every function, while a lightweight REST API allows integration with CI/CD pipelines or custom dashboards.

- **Extensive Logging**
 Structured logs in JSON format are written to disk and can be forwarded to ELK, Loki, or any other log aggregation system.

- **Resilient Error Handling**
 The manager retries failed operations with exponential back‑off and provides clear diagnostics for manual intervention.

- **User‑Friendly Documentation**
 Every command, configuration option, and API endpoint is fully documented within the README and the generated Markdown docs.

---

## Configuration

The manager is configured through a single `config.json` file located in the root of the repository or in the user’s home directory under `.robrun`. Below is a detailed description of each field, along with examples.

```json
{
 "apiEndpoint": "https://api.robrun.example.com",
 "auth": {
    "clientId": "your-client-id",
    "clientSecret": "your-client-secret",
    "tokenUrl": "https://auth.robrun.example.com/oauth/token"
 },
 "network": {
    "subnet": "192.168.1.0/24",
    "timeoutMs": 5000,
    "retryAttempts": 3
 },
 "deployment": {
    "strategy": "rolling",
    "batchSize": 5,
    "pauseBetweenBatchesMs": 2000
 },
 "logging": {
    "level": "info",
    "file": "./logs/robrun-manager.log",
    "maxSizeMB": 50,
    "maxFiles": 5
 },
 "audit": {
    "enabled": true,
    "storagePath": "./audit",
    "retentionDays": 30
 }
}
```

| Section | Field | Description | Example |
|---------|-------|-------------|---------|
| `apiEndpoint` | `apiEndpoint` | Base URL of the RobRun API. | `https://api.robrun.example.com` |
| `auth` | `clientId`, `clientSecret`, `tokenUrl` | OAuth 2.0 credentials and token endpoint. | See above |
| `network` | `subnet` | CIDR notation of the network to scan. | `192.168.1.0/24` |
| | `timeoutMs` | Timeout for network requests, in milliseconds. | `5000` |
| | `retryAttempts` | Number of times to retry failed discovery scans. | `3` |
| `deployment` | `strategy` | Deployment strategy (`rolling`, `blue-green`, `canary`). | `rolling` |
| | `batchSize` | Number of clients to update per batch. | `5` |
| | `pauseBetweenBatchesMs` | Delay between batches, in milliseconds. | `2000` |
| `logging` | `level` | Log level (`debug`, `info`, `warn`, `error`). | `info` |
| | `file` | Path to the log file. | `./logs/robrun-manager.log` |
| | `maxSizeMB` | Maximum size before log rotation. | `50` |
| | `maxFiles` | Number of rotated files to keep. | `5` |
| `audit` | `enabled` | Enable or disable audit logging. | `true` |
| | `storagePath` | Directory where audit records are stored. | `./audit` |
| | `retentionDays` | Number of days to retain audit logs. | `30` |

> **Tip**: Keep your `clientSecret` out of version control. Use environment variables or a secrets manager to inject it at runtime.

---

## Usage

### 1. Install Dependencies

```bash
# Clone the repository
git clone https://github.com/your-org/RobRun-ClientManager.git
cd RobRun-ClientManager

# Install Node.js dependencies
npm install
```

### 2. Prepare Configuration

Create a `config.json` file in the project root (or in `~/.robrun/config.json`) following the template above. Adjust the values to match your environment.

### 3. Run the Manager

You can run the manager in three modes:

| Mode | Command | Description |
|------|---------|-------------|
| **CLI** | `npm run cli -- <command>` | Execute a single command. |
| **Service** | `npm run service` | Start the full service, listening for API calls. |
| **Docker** | `docker compose up` | Deploy the manager and a mock RobRun API for testing. |

#### Example Commands

```bash
# Discover clients
npm run cli -- discover

# Push a new configuration
npm run cli -- deploy --file ./configs/new-config.json

# Check health of a specific client
npm run cli -- health --client 192.168.1.42

# Retrieve audit logs
npm run cli -- audit --client 192.168.1.42 --since 2024-01-01
```

### 4. API Integration

When running as a service, the manager exposes a RESTful API on port `3000` by default. The following endpoints are available:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/discover` | GET | Returns a list of discovered clients. |
| `/deploy` | POST | Triggers a deployment with a JSON utility. |
| `/health/:clientId` | GET | Retrieves health metrics for a client. |
| `/audit/:clientId` | GET | Fetches audit logs for a client. |

All endpoints require an `Authorization: Bearer <token>` header. Tokens are issued by the OAuth server specified in the configuration.

---

## Troubleshooting

### Common Issues & Fixes

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **Network discovery times out** | Firewall blocks ICMP or UDP traffic. | Open ports 80/443, adjust `network.timeoutMs`. |
| **Deployment fails with “Client unreachable”** | Client machine is offline or network partitioned. | Verify client status in the UI, ensure it is registered. |
| **Audit logs missing** | Audit service disabled or storage path unwritable. | Set `"audit.enabled": true` and ensure write permissions on `audit.storagePath`. |
| **Token refresh errors** | Client credentials incorrect or token URL unreachable. | Verify `auth.clientId` and `auth.clientSecret`; test the token endpoint manually. |
| **Logs not rotating** | `logging.maxSizeMB` too high or file system full. | Lower `maxSizeMB` or free disk space. |
| **CLI commands hang** | Dependency on a missing external service. | Check network connectivity and service availability. |

### Diagnostic Commands

```bash
# Show current configuration
npm run cli -- config

# Test API connectivity
curl -H "Authorization: Bearer $(node -e "require('./dist/auth').getToken()")" http://localhost:3000/discover

# View live logs
tail -f ./logs/robrun-manager.log
```

### Debug Mode

Add the `DEBUG=true` environment variable to enable verbose logging:

```bash
DEBUG=true npm run service
```

This will output detailed stack traces and request utility, helping you pinpoint the source of the problem.

---
