# Changelog

All notable changes to **AD Reaper** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses Semantic Versioning.

## \[1.1.0\] - 2026-12-01

### Added

-   Added a PowerView section covering its role in Active Directory
    reconnaissance and the demonstrated enumeration of domain users,
    groups, network shares and computer objects.
-   Added a Mimikatz section explaining the tool and documenting the
    external-lab LSA enumeration PoC.
-   Added an NTLM hash-cracking walkthrough using Hashcat mode `1000`
    and the RockYou wordlist, including the `--show` command.
-   Added a Golden Ticket section explaining the role of the `krbtgt`
    account, the domain SID, ticket generation and the security
    implications of compromised Kerberos key material.
-   Added screenshots and image references for the new demonstrations
    (`AD/7/18.png` through `AD/7/23.png`).
-   Added the [Kerberos](https://github.com/AdityaBhatt3010/Kerberos)
    repository to the related projects.

### Changed

-   Reorganized the tool and technique walkthroughs into the following
    sequence:
    1.  CrackMapExec
    2.  BloodHound
    3.  Impacket
    4.  Mimikatz
    5.  Kerberoasting
    6.  Golden Ticket
    7.  PowerView
-   Documented Hashcat as a subsection within the Mimikatz material
    rather than as a separate main tool section.
-   Updated the README's introduction, tool overview, table of contents
    and references to follow the revised sequence.
-   Updated the cover artwork to reflect the expanded toolset and retain
    the AD Reaper phoenix-inspired visual identity.

### Documentation

-   Clarified that the PowerView, Mimikatz, NTLM hash-cracking and
    Golden Ticket demonstrations were conducted in separate external lab
    environments and were not part of the AD Genesis lab.
-   Distinguished Golden Ticket generation from ticket injection and
    successful use; the recorded output confirms ticket-file generation
    but does not independently demonstrate successful authentication
    with that ticket.
-   Expanded explanations of NTLM hashes, RIDs, `krbtgt`, Kerberos TGTs,
    group identifiers and the demonstrated PowerView enumeration
    commands.

## \[1.0.0\]

-   Initial AD Reaper documentation covering CrackMapExec, BloodHound,
    Impacket and Kerberoasting, alongside the lab setup, reconnaissance
    and Active Directory enumeration workflow.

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

---
