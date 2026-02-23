# Network-Wide DNS Security Server

## Project Overview

Self-hosted **AdGuard DNS** server providing network-wide advertisement blocking, malicious domain filtering, DNS sinkholing, and C2 (Command and Control) communication blocking.

---

## Architecture

| Component | Details |
|-----------|---------|
| Platform | Proxmox VM (Ubuntu) |
| DNS Server | AdGuard Home |
| Encryption | DNS-over-HTTPS (DoH) |
| Scope | Network-wide protection |

---

## Security Capabilities

| Capability | Description |
|-----------|-------------|
| Malicious Domain Filtering | Block known malware, phishing, and exploit domains |
| DNS Sinkholing | Redirect malicious DNS queries to prevent communication |
| C2 Blocking | Prevent command and control callbacks from compromised hosts |
| DoH Encryption | DNS-over-HTTPS to prevent DNS hijacking and eavesdropping |
| DNS Log Analysis | Monitor query logs to identify suspicious domain lookups |
| Ad Blocking | Network-wide advertisement and tracker blocking |

---

## Deployment

1. Deployed Ubuntu VM on Proxmox
2. Installed and configured AdGuard Home
3. Configured upstream DNS with DoH encryption
4. Applied blocklists for malware, phishing, and C2 domains
5. Set as primary DNS for all network clients
6. Configured logging and monitoring for threat hunting

---

## Blocklist Categories

- Malware and ransomware domains
- Phishing and social engineering domains
- C2 server domains
- Cryptojacking domains
- Ad and tracking domains

---

## Skills Demonstrated

- DNS security and configuration
- Threat prevention at the DNS layer
- DNS-over-HTTPS implementation
- Log analysis for threat detection
- Network-wide security controls
