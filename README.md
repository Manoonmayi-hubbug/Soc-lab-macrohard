# Intrusion Detection & Security Monitoring Using an Open-Source SOC Lab

An end-to-end virtualized Security Operations Center (SOC) lab built in Oracle VirtualBox to practice network reconnaissance, packet capture, host/application log parsing, and centralized security monitoring with a single-node **Wazuh 4.14** SIEM deployment.

## 1. Lab Architecture & Resource Tuning
To run smoothly on an **8 GB RAM** host without hitting memory exhaustion (and avoiding heavier Windows 10 or full SOAR stacks under tight timelines), the lab uses two VirtualBox VMs connected over an isolated internal network:

- **Virtual Network (`soc-net`):** Isolated internal subnet (`192.168.56.0/24`) for lab traffic, alongside interface configuration (`eth1` on Kali; `enp0s3` / `enp0s8` on Ubuntu) to eliminate packet loss.
- **SIEM & Monitored Host (`UBUNTU SIEM` — `192.168.56.10`):** Ubuntu Server running single-node Wazuh 4.14 via Docker Compose (`wazuh.manager`, `wazuh.indexer` with JVM heap capped at `512m`, and `wazuh.dashboard`).
- **Endpoint / Attacker & Agent (`Kali Linux` — `192.168.56.20`):** Enrolled as a monitored Wazuh agent and used to run network probes, port checks, and traffic captures.

## 2. Reconnaissance, Packet Capture & Log Triage
Before and alongside centralized SIEM monitoring, host and network activity were inspected directly:

- **Port & Service Discovery:** Ran **Nmap** scans and custom script **`lab_port_check.py`** from Kali against `192.168.56.10` to check reachable/open vs. closed/filtered ports.
- **Packet Capture & Inspection:** Captured live network traffic using **`tcpdump`** (saved to `soc_capture.pcap`) and analyzed packet flows and protocols in **Wireshark**.
- **Log Inspection & Parsing:** Reviewed system logs via **`journalctl`** and parsed log entries with **`parse_siem_logs.py`** (including pattern matching for events such as `cpu_lockup`).

## 3. Wazuh SIEM Agent Flow & Rule Severity Levels
- **Agent Communication Ports:**
  - **TCP `1515`:** Agent enrollment / registration with the Wazuh manager.
  - **TCP/UDP `1514`:** Encrypted event streaming and agent keep-alives from Kali (`192.168.56.20`) to the manager (`192.168.56.10`).
- **Wazuh Rule Levels (`0–16`) & Dashboard Buckets:**
  - **Level `0`:** Ignored / non-alerting parent or suppression rules.
  - **Levels `1–2`:** Low-level system/baseline events (below default alert logging threshold).
  - **Levels `3–6` (`Low`):** Routine/informational security events (e.g., standard auth/sudo/system checks).
  - **Levels `7–11` (`Medium`):** Suspicious behavior, policy/configuration events, or notable anomalies.
  - **Levels `12–14` (`High`):** Potential attacks, brute-force attempts, privilege escalation, or serious errors.
  - **Levels `15–16` (`Critical`):** Severe threats such as malware/rootkit indicators or active compromise.

## 4. Operational Notes & Troubleshooting Lessons
- **Dashboard Permissions (`agent:read`):** If the UI displays missing `agent:read` permissions after a session or VM resume, logging out and back in as `admin` (or restarting `wazuh.dashboard`) refreshes the session cleanly.
- **Manager Restart Loops & Resource Contention:** On an 8 GB host, resuming VMs while simultaneously running heavy captures (`tcpdump`) can strain CPU/memory and trigger `wazuh.manager` restarts. Stopping background captures during demos and checking `docker compose ps` keeps the stack responsive.
- **Verification Checklist:** Confirm `wazuh.manager`, `wazuh.indexer`, and `wazuh.dashboard` are `Up`, verify the Kali agent shows **Active: 1** and **Disconnected: 0**, and inspect alert counts across severity levels in the dashboard.

## 5. Repository Contents & Archival Hygiene
- `README.md` — End-to-end lab documentation and architecture notes.
- `lab_port_check.py` — Port/connectivity check script used from Kali.
- `parse_siem_logs.py` — Log parsing and keyword/pattern filtering script.
- Excluded via `.gitignore`: VirtualBox disk images (`*.vdi`, `*.vmdk`, `*.ova`, `*.iso`), Python cache (`__pycache__/`), large captures, and any sensitive credentials or tokens.
