
# Self-Hosted Photo Storage & Backup System

## Project Overview

I started this project because I was running out of storage on my iPhone and wanted to explore an alternative to subscription-based cloud storage services.

With several unused laptops and hard drives at home, I decided to repurpose existing hardware into a self-hosted photo storage system.

My goal was to gain greater ownership and control over my personal data while developing practical experience in Linux, networking, containerisation and system automation.

## Hardware Specifications

| Component        | Specification       |
| ---------------- | ------------------- |
| Server           | Repurposed laptop   |
| RAM              | 4 GB                |
| Primary Storage  | 1 TB Internal HDD   |
| Backup Storage   | 1 TB External HDD   |
| Operating System | Linux Mint 22.3 Xfce |

The project was developed using existing hardware, without purchasing additional equipment.

## System Architecture

<p align="left">
  <img src="screenshots/system-architecture.png" width="90%">
</p>

The system uses Docker to deploy and manage containerised applications, Tailscale to enable secure remote access, and Restic to perform automated encrypted backups to a separate external hard drive.

## Technology Stack

| Technology     | Purpose                                         |
| -------------- | ----------------------------------------------- |
| Linux Mint     | Host operating system                           |
| Docker         | Application containerisation                    |
| Docker Compose | Multi-container application deployment          |
| Runtipi        | Application deployment and management           |
| Immich         | Self-hosted photo and video management          |
| PostgreSQL     | Application database and metadata storage       |
| Redis          | Background job management and caching           |
| Tailscale      | Secure remote access through a private network  |
| SSH            | Remote server administration                    |
| Restic         | Encrypted, incremental and deduplicated backups |
| Bash           | Backup scripting and system automation          |
| Cron           | Scheduled task execution                        |
| RTCWake        | Automated system suspension and wake-up         |

## System Implementation

### Phase 1 — Server Preparation

- Installed Linux Mint on an existing laptop.
- Configured SSH for remote administration from another computer.
- Prepared the internal hard drive for application deployment and primary storage.

### Phase 2 — Application Deployment

- Installed Docker and Docker Compose to support containerised applications.
- Evaluated CasaOS as an application manager before switching to Runtipi due to installation compatibility issues.
- Deployed Immich alongside its PostgreSQL and Redis services.

### Phase 3 — Network Configuration

- Configured local network access using IP addresses and application ports.
- Implemented Tailscale for secure remote access without public port forwarding.
- Configured access across multiple devices and authorised user accounts.

### Phase 4 — Resource Optimisation

- Monitored container-level CPU and memory utilisation.
- Addressed unnecessary machine learning workloads to accommodate the server's limited hardware resources.
- Troubleshot application startup and database configuration issues.

### Phase 5 — Backup and Automation

- Configured permanent mounting of an external hard drive using UUID-based filesystem configuration.
- Implemented automated encrypted backups of Immich media and PostgreSQL database records using Restic and Bash.
- Scheduled daily backups using Cron.
- Configured automated system suspension and wake-up using RTCWake.

## Backup and Automation Strategy

### Storage Configuration

The internal 1 TB HDD serves as primary storage for the operating system, applications, photos and videos. A separate external 1 TB HDD is used as the backup destination.

Restic was selected over RAID 1 to provide encrypted backups, data deduplication and historical recovery points without restructuring existing storage.

### Automated Backup Workflow

1. Verify that the correct external hard drive is mounted.
2. Temporarily stop the Immich application.
3. Generate a PostgreSQL database dump.
4. Create an encrypted Restic snapshot of the media files and database dump.
5. Restart Immich.
6. Apply the backup retention policy.
7. Record the backup results.

## Results

## Runtipi — Application Management

<p align="left">
  <img src="screenshots/runtipi-dashboard.png" width="85%">
</p>

<p align="left">
  <img src="screenshots/runtipi-apps.png" width="85%">
</p>

Runtipi serves as a centralised application management platform for deploying, configuring and managing Docker-based applications. It simplifies server administration through a web-based interface while providing visibility into system resource utilisation.

I selected Runtipi as an alternative to CasaOS after encountering installation compatibility issues with Linux Mint.

## Tailscale — Secure Remote Access

<p align="left">
  <img src="screenshots/tailscale-dashboard.png" width="85%">
</p>

Individual family members were invited to join the private network using their own accounts. User approval requirements were enabled to ensure that new members must be authorised before joining the network.

## Immich 
### Centralised Photo Management

<p align="left">
  <img src="screenshots/immich-laptop-view.png" height="300" alt="Immich Web Interface">
  <img src="screenshots/immich-mobile-view.jpeg" height="300" alt="Immich Mobile Application">
</p>

<p align="center">
  <em>Immich web and mobile interfaces demonstrating cross-device accessibility.</em>
</p>

Immich serves as the primary photo and video management application, providing a self-hosted alternative to conventional cloud storage services. Photos and videos are stored locally on the home server while remaining accessible through both the web interface and mobile application.

Integration with Tailscale enables secure remote access, allowing users to browse and upload photos even when connected to a different network.

### User and Storage Management

<p align="left">
  <img src="screenshots/immich-admin-management.png" width="85%">
</p>

Individual user accounts were configured to allow family members to manage their own photo and video libraries independently.

Through Immich's administration interface, storage quotas can be assigned to individual users, while administrators can monitor storage consumption and overall server usage. This helps manage the limited 1 TB primary storage effectively across multiple users.

## Acknowledgements & References

This project was inspired by the home server architecture and 
implementation guide provided in the following repository:

- [Original Home Server Guide](https://github.com/Adamya-Gupta/HomeServer-Guide)

The original architecture was adapted to suit my existing hardware, 
storage requirements and personal use case, with additional 
implementations for automated backups, data protection and 
scheduled system downtime.
