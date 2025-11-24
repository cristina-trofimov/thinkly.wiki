## Centralized Local Logging System
This page outlines the architecture and usage of our unified logging system, which centralizes all application and frontend logs into a single, color-coded stream for development and a clean, rotating file for long-term storage.

### 1. Architecture and Data Flow
The system achieves centralization by ensuring all log events, regardless of their source (backend code or frontend UI), are processed by a single, server-side Python logger `logging.getLogger`.

| Component | Role |
|-----------|------|
| **Frontend (React/TS)** | Captures client-side events, errors, and actions using `logFrontend` api calling function. |
| **FastAPI Endpoint** | Receives the structured log payload at `/log/client-log`. |
| **Python Logging Module** | Directs the formatted log message to the configured handlers. |
| **ColoredFormatter** | Applies ANSI color codes for terminal output. |

### 2. Log Levels and Color Codes
We utilize the standard five severity levels. The console output is customized to show different colors for quick visual identification of errors.

| Level | Severity | Purpose | Console Color |
|-------|----------|---------|---------------|
| `CRITICAL` | Highest | Catastrophic failures; system integrity compromise. | BOLD RED |
| `ERROR` | High | Execution failure, uncaught exceptions, critical processing errors. | RED |
| `WARNING` | Medium | Unexpected conditions, security audit events (e.g., login failure, deprecated feature use). | YELLOW |
| `INFO` | Standard | Routine operations, successful resource loading, user state changes. | GREEN |
| `DEBUG` | Lowest | Detailed information for deep troubleshooting and tracing variables. | GRAY |

### 3. Backend Usage (FastAPI Python)
#### Setup
To use the logger in any Python endpoint files (`.py` file):

```
import logging

# Initialize the logger for the current module 
logger = logging.getLogger(__name__)
```
#### Examples
Use the appropriate method for the severity of the event:
```
logger.debug("This is a DEBUG log.")
logger.info("This is a INFO log.")
logger.error("This is a ERROR log.")
logger.warning("This is a WARNING log.")
logger.critical("This is a CRITICAL log.")
```

### 4. Frontend Usage (React/TypeScript)
All frontend logging must be done via the `logFrontend` function, which ensures the log is correctly packaged and sent to the FastAPI ingestion endpoint.

#### Payload Structure
You must pass a `LogPayload` object containing the following fields:

```
type LogLevel = 'DEBUG' | 'INFO' | 'WARNING' | 'ERROR' | 'CRITICAL';

interface LogPayload {
    level: LogLevel;
    message: string;
    component: string; // The React component logging the error
    url: string;       // window.location.href
    stack?: string;    // Optional, used for error stack traces
}
```
#### Setup
To use the logger in any React Typescript file:
```
import { logFrontend } from '../api/logFrontend'; 
```

#### Examples
Use the appropriate level for the severity of the event (see `LogLevel` from the `LogPayload`):
```
logFrontend({
        level: 'INFO', 
        message: `Loaded successfully`,
        component: 'SomePage',
        url: window.location.href,
    });

logFrontend({
        level: 'ERROR',
        message: `An error occurred. Reason: ${errorMessage}`,
        component: 'SomePage',
        url: window.location.href,
        stack: errorStack, // Include stack trace for backend logging
    });
```

### 5. Configuration (Reference)
The core configuration that enables color and handles the routing is located in: `backend/src/logging_config.py`.
<br><br>
Key settings include:
- `ColoredFormatter` class definition.
- `handlers` (`console` and `file`) defined with their appropriate formatters. The `file` handler ensures all logs are written in the file `backend/src/logs/centralLogs.log`.
- The `client_logger` is explicitly defined to catch all logs routed from the `/log/client-log` endpoint.