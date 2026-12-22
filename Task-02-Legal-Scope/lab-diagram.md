
# Isolated Ethical Hacking Lab Diagram

## Lab Architecture

```mermaid
flowchart TD
    A[Personal Computer] --> B[Web Browser]
    B -->|Localhost only| C[OWASP Juice Shop]
    C --> D[Local Docker Container]
    D --> E[Local Practice Environment]
```

## Description

- Personal Computer: Used for ethical hacking practice.
- Web Browser: Accesses the local practice application.
- OWASP Juice Shop: Intentionally vulnerable training application.
- Docker Container: Runs the application locally.

## Network Isolation

The practice application is intended to be accessible only from the local computer.

No public websites or third-party systems are included in the testing scope.
