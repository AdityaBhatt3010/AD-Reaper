# Changelog

All notable changes to **AD REAPER** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses Semantic Versioning.

## [2.0.0] - 2026-12-06

### Added

- Added a dedicated **Silver Ticket** section covering service-ticket forgery, service-account key material, SPN requirements and service-level impact.
- Added a dedicated **Diamond Ticket** section explaining legitimate TGT acquisition, PAC modification, ticket reconstruction and detection considerations.
- Expanded the **Golden Ticket** section with additional explanations of `krbtgt` key material, domain SIDs, ticket generation and the security implications of compromised Kerberos secrets.
- Added **Rubeus** to the documented toolset, including its role in Kerberos interaction, ticket inspection and ticket-manipulation research.
- Added parameterized Rubeus and Mimikatz command examples for Silver Ticket demonstrations.
- Added a parameterized Rubeus command example for Diamond Ticket research.
- Added a comparison of Silver, Golden and Diamond Tickets, highlighting their requirements, scope, key material and defensive considerations.
- Expanded the Kerberos coverage to connect Kerberoasting, service-account compromise and ticket-forgery techniques.
- Added further defensive observations and detection considerations throughout the Kerberos sections.

### Changed

- Reorganized the tool and technique overview to include Rubeus, Silver Ticket, Golden Ticket and Diamond Ticket.
- Updated the Table of Contents to reflect the expanded documentation.
- Reworked the Kerberos sections while retaining the existing demonstrations and relevant recorded output.
- Updated the document's introduction, scope, conclusion and disclaimer to better distinguish home-lab demonstrations, external-lab PoCs and illustrative command templates.
- Reworked the documentation layout, converting tables into GitHub-compatible Markdown tables.
- Standardized prose formatting by removing unnecessary mid-sentence line breaks.
- Updated the references section to include Rubeus.

### Documentation

- Clarified the differences between Silver, Golden and Diamond Tickets, including their respective requirements and potential scope.
- Explained why a Silver Ticket is associated with a specific service and host, while a Golden Ticket involves forged TGTs.
- Expanded the explanation of Diamond Tickets and their relationship with legitimately issued TGTs and PAC modification.
- Clarified that the Silver and Diamond Ticket commands are illustrative templates and do not represent completed PoCs in the AD Genesis lab.
- Retained the external-lab Golden Ticket demonstration while clarifying that the recorded output establishes ticket generation, not successful injection or authentication.
- Improved the distinction between observed command output, external-lab demonstrations and environment-specific examples.
- Updated the closing documentation to reflect the expanded scope and future research directions of AD REAPER.

## [1.1.0] - 2026-12-01

### Added

- Added a PowerView section covering its role in Active Directory reconnaissance and the demonstrated enumeration of domain users, groups, network shares and computer objects.
- Added a Mimikatz section explaining the tool and documenting the external-lab LSA enumeration PoC.
- Added an NTLM hash-cracking walkthrough using Hashcat mode `1000` and the RockYou wordlist, including the `--show` command.
- Added a Golden Ticket section explaining the role of the `krbtgt` account, the domain SID, ticket generation and the security implications of compromised Kerberos key material.
- Added screenshots and image references for the new demonstrations (`AD/7/18.png` through `AD/7/23.png`).
- Added the [Kerberos](https://github.com/AdityaBhatt3010/Kerberos) repository to the related projects.

### Changed

- Reorganized the tool and technique walkthroughs into the following sequence:
  1. CrackMapExec
  2. BloodHound
  3. Impacket
  4. Mimikatz
  5. Kerberoasting
  6. Golden Ticket
  7. PowerView
- Documented Hashcat as a subsection within the Mimikatz material rather than as a separate main tool section.
- Updated the README's introduction, tool overview, table of contents and references to follow the revised sequence.
- Updated the cover artwork to reflect the expanded toolset and retain the AD REAPER phoenix-inspired visual identity.

### Documentation

- Clarified that the PowerView, Mimikatz, NTLM hash-cracking and Golden Ticket demonstrations were conducted in separate external lab environments and were not part of the AD Genesis lab.
- Distinguished Golden Ticket generation from ticket injection and successful use; the recorded output confirms ticket-file generation but does not independently demonstrate successful authentication with that ticket.
- Expanded explanations of NTLM hashes, RIDs, `krbtgt`, Kerberos TGTs, group identifiers and the demonstrated PowerView enumeration commands.

## [1.0.0]

- Initial AD REAPER documentation covering CrackMapExec, BloodHound, Impacket and Kerberoasting, alongside the lab setup, reconnaissance and Active Directory enumeration workflow.

### Added

- Initial stable release of AD REAPER.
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

## [Unreleased]

Future improvements and additions will be documented here.

---
