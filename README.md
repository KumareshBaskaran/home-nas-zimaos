# home-nas-zimaos
A self-hosted Home NAS built using repurposed desktop hardware and ZimaOS, featuring 2 TB of independently attached HDD storage, local network file access, and documented hardware, boot, and storage troubleshooting.



# Self-Hosted Home NAS with ZimaOS

A home Network Attached Storage (NAS) system built using repurposed desktop hardware to provide centralized file storage across a local network.

## Project Overview

The goal was to reuse existing hardware to create a functional home storage server for family photos, videos, and documents.

The system currently runs ZimaOS and is accessible through its web interface on the local network.

## Hardware

| Component | Specification |
|---|---|
| CPU | Intel Core i3-7100 |
| RAM | 8 GB |
| Motherboard | POWERX H110 |
| OS Drive | Blue Feather 500 GB HDD |
| Storage Drive 1 | Toshiba P300 1 TB |
| Storage Drive 2 | Toshiba V300 1 TB |
| OS | ZimaOS |

## Architecture

Family Devices (Local Network)
         |
     Home Router
         |
   ZimaOS NAS Server
         |
   +-----+------+------+
   |            |      |
500 GB HDD   1 TB    1 TB
ZimaOS       P300    V300

The storage drives are configured separately rather than combined into a single RAID array.

## Implementation

1. Inspected existing desktop hardware.
2. Troubleshot Windows startup problems.
3. Verified BIOS and UEFI configuration.
4. Investigated SSD detection failures.
5. Installed ZimaOS onto a working 500 GB HDD.
6. Accessed the ZimaOS dashboard from another computer.
7. Connected and configured two 1 TB storage drives.

## Challenges and Lessons Learned

- Troubleshooting OS boot failures.
- Understanding SATA data and power connections.
- Working with BIOS, UEFI, CSM and AHCI settings.
- Diagnosing undetected storage devices.
- Separating operating-system storage from data disks.
- Managing a headless server through a web interface.

## Current Status

- [x] ZimaOS installed
- [x] Local network dashboard access
- [x] Two 1 TB storage disks connected
- [ ] Automated backups verified
- [ ] Secure remote access verified
- [ ] Family user permissions configured and tested
- [ ] Long-term disk health monitoring configured

## Future Improvements

- Scheduled, versioned backups with restore testing
- Secure remote access using Tailscale
- Family accounts and shared folders
- Automated mobile photo backups
- Monitoring and alerts

## Screenshots

Add sanitized screenshots of the NAS dashboard,
storage configuration and hardware.

## Disclaimer

This is a personal home-lab project.
Drive health and backup reliability must be verified
before using the system for irreplaceable data.
