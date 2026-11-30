# Changelog

All notable changes to **AD Reaper** are documented in this file.

The project follows [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-11-30

### Added
- Initial stable release of AD Reaper.
- Active Directory lab environment documentation.
- Initial reconnaissance using Nmap.
- SMB authentication testing using CrackMapExec.
- Active Directory enumeration of users, groups and computers.
- WinRM and SMB service enumeration.
- Remote execution demonstrations using Impacket:
  - PsExec
  - SMBExec
  - WMIExec
- BloodHound data collection and setup.
- Kerberoasting demonstration using Impacket's `GetUserSPNs`.
- Offline Kerberos TGS hash assessment using John the Ripper.
- Practical PoC references and screenshots throughout the documentation.

### Updated
- Added Kerberoastable service account provisioning documentation.
- Documented the `ftp svc` account and its SPN configuration.
- Updated AD Genesis compatibility requirements: **v1.1.1 or later**.
- Documented the use of `op2.json` for adding the service account without disturbing existing domain users and groups.

### Documentation
- Added lab configuration and machine reference tables.
- Added command explanations and tool references.
- Added educational and authorization disclaimers.

---
[Unreleased]

Future improvements and additions will be documented here
