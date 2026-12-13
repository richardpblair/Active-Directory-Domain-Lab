
<p align="center">
  <img src="assets/ad-project-banner.png" alt="Active Directory Identity Management Lab" width="100%">
</p>

# Active Directory — Identity Management Lab

**Centralized identity administration, Group Policy enforcement, and role-based access control in a virtual Windows enterprise lab.**

![Category](https://img.shields.io/badge/Category-Identity_and_Access_Management-0F172A?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-258452?style=for-the-badge)
![Environment](https://img.shields.io/badge/Environment-Virtual_Lab-0891B2?style=for-the-badge)

---

## 01 — Executive Summary

This project demonstrates the implementation and administration of a Windows Active Directory environment within a controlled virtual cybersecurity lab.

I deployed a Windows Server 2022 domain controller, configured DNS integration, established Organizational Units, enrolled a Windows 11 Pro workstation, and implemented centralized security and configuration policies through Group Policy.

Department-based security groups and NTFS permissions were configured to demonstrate Role-Based Access Control (RBAC). Access control testing confirmed that an authorized Finance user could access the Finance department share, while an unauthorized Human Resources user was denied access.

The project strengthened my practical understanding of identity and access management, Windows system administration, security policy enforcement, and technical troubleshooting.

## 02 — Project Snapshot

| Category | Details |
|---|---|
| Author | Richard P. Blair |
| Project Type | Hands-on Cybersecurity Lab |
| Security Domain | Identity and Access Management (IAM) |
| Status | Initial Implementation Completed |
| Project Period | January – February 2026 |
| My Role | Lab System Administrator |
| Environment | Virtual Cybersecurity Home Lab |
| Difficulty | Intermediate |
| Server Platform | Windows Server 2022 |
| Client Platform | Windows 11 Pro |
| Primary Security Controls | Group Policy, RBAC, NTFS Permissions |

## 03 — Project Objectives

The primary objectives of this project were to:

- Deploy and configure an Active Directory domain controller.
- Establish integrated DNS services for domain operations.
- Create Organizational Units for centralized administration.
- Configure domain users and security groups.
- Enroll a Windows 11 Pro workstation into the domain.
- Implement centralized policies through Group Policy.
- Establish department-based role-based access control.
- Validate authorized and unauthorized resource access.
- Identify, troubleshoot, and resolve configuration issues.

### Success Criteria

| Criteria | Expected Outcome |
|---|---|
| Domain Services | Functional Active Directory domain |
| DNS Integration | Domain service records present |
| Workstation Enrollment | Successful domain membership |
| Workstation Security | Automatic lock after 600 seconds |
| User Policy | Centrally managed desktop wallpaper |
| Authorized Access | Finance user can access Finance share |
| Unauthorized Access | HR user is denied access to Finance share |

## 04 — Technologies and Tools

| Technology | Practical Application |
|---|---|
| Windows Server 2022 | Domain controller and resource administration |
| Windows 11 Pro | Domain-joined client workstation |
| Active Directory Domain Services | Centralized identity and directory management |
| DNS | Domain name resolution and service discovery |
| Active Directory Users and Computers | User, group, and Organizational Unit management |
| Group Policy Management | Centralized security and configuration policies |
| VirtualBox | Virtualized laboratory infrastructure |
| NTFS | File and folder access permissions |
| SMB | Network file sharing |
| PowerShell / Command Line | Policy updates and administrative troubleshooting |
| VS Code | Technical project documentation |
| Git and GitHub | Version control and project publication |
| Affinity | Technical architecture diagrams and project graphics |

## 05 — Security Concepts Demonstrated

| Security Concept | Practical Application |
|---|---|
| Identity Management | Centralized administration of domain identities |
| Authentication | Domain-based user authentication |
| Authorization | Resource access determined by security group membership and permissions |
| Role-Based Access Control (RBAC) | Department-based security groups |
| Principle of Least Privilege | Restricting access to department-specific resources |
| Security Policy Enforcement | Centralized workstation and user policies through GPOs |
| Session Security | Automatic workstation locking after inactivity |
| Access Control Validation | Testing successful and denied resource access |
| Configuration Management | Centralized administration of users and workstations |
| Security Troubleshooting | Identifying and resolving resource permission issues |

## 06 — Architecture and Topology

The laboratory environment consists of a Windows Server 2022 domain controller and a Windows 11 Pro domain-joined workstation operating within a virtual cybersecurity home lab.

Active Directory Domain Services provides centralized identity management, while integrated DNS supports domain service discovery. Group Policy provides centralized configuration management, and department-based security groups control access to shared resources.

### Logical Architecture

![Active Directory Logical Architecture](assets/ad-logical-architecture.png)

### System Inventory

| System | Operating System | Role | IP Address |
|---|---|---|---|
| CYBER-DC1 | Windows Server 2022 | Domain Controller, DNS, File Sharing | 10.0.0.40 |
| CYBERPC1 | Windows 11 Pro | Domain-Joined Workstation | 10.0.0.15 |

### Domain Configuration

| Configuration | Value |
|---|---|
| Domain Name | cyberlabstx.com |
| Forest Functional Level | Windows Server 2016 |
| Domain Functional Level | Windows Server 2016 |
| Preferred Client DNS | 10.0.0.40 |
| Identity Platform | Active Directory Domain Services |

### Organizational Unit Structure

The following Organizational Units were established to support centralized administration and targeted Group Policy application:

- Admins
- Domain Users
- Groups
- Servers
- Workstations

### Department Security Groups

- Finance
- Human Resources (HR)
- Information Technology (IT)

## 07 — Implementation

The project was implemented through five major stages.

### Stage 1 — Domain Controller Deployment

- Configured a static IP address.
- Installed Active Directory Domain Services.
- Promoted Windows Server 2022 to a domain controller.
- Established a new Active Directory forest.
- Configured and verified DNS integration.

### Stage 2 — Directory Administration

- Created Organizational Units.
- Established domain user accounts.
- Organized directory objects for centralized management.

### Stage 3 — Workstation Enrollment

- Deployed a Windows 11 Pro virtual machine.
- Configured the workstation to use the domain controller for DNS.
- Joined the workstation to the Active Directory domain.
- Moved the computer object into the Workstations OU.

### Stage 4 — Group Policy Implementation

- Configured a workstation inactivity policy of 600 seconds.
- Implemented a centrally managed desktop wallpaper policy.
- Applied policy updates using gpupdate /force.
- Troubleshot and resolved wallpaper resource permission issues.

### Stage 5 — Role-Based Access Control

- Created department-based security groups.
- Assigned fictional laboratory users to their respective groups.
- Configured department file shares.
- Applied share and NTFS permissions.
- Validated authorized and unauthorized resource access.

### Detailed Implementation Guide

The complete installation walkthrough, configuration procedures, troubleshooting notes, and original screenshots are available in the following document:

[Active Directory Implementation Guide](docs/implementation-guide.md)

## 08 — Methodology

The project followed an iterative implementation and validation approach:

1. Environment planning and preparation.
2. Infrastructure deployment.
3. Directory and identity configuration.
4. Security policy implementation.
5. Access control configuration.
6. Functional testing and validation.
7. Troubleshooting and remediation.
8. Technical documentation.

Configuration issues encountered during implementation were investigated, corrected, and retested to verify the intended functionality.

## 09 — Testing and Validation

Functional and security testing was conducted to evaluate the effectiveness of the implemented Active Directory services, Group Policy configurations, and resource access controls.

| Test ID | Test Description | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| T-001 | AD DS and DNS integration | Domain service records present | Service records verified | PASS |
| T-002 | Workstation domain enrollment | Successful domain membership | CYBERPC1 successfully joined the domain | PASS |
| T-003 | Workstation inactivity policy | Screen locks after 600 seconds | Workstation locked as expected | PASS |
| T-004 | Desktop wallpaper policy | Centrally managed wallpaper displayed | Initially failed; successful after permission remediation | PASS AFTER REMEDIATION |
| T-005 | Authorized Finance access | Finance user can access Finance share | Access granted | PASS |
| T-006 | Unauthorized HR access | HR user cannot access Finance share | Access denied | PASS |

### Validation Summary

All six documented test scenarios ultimately achieved their expected outcomes.

The desktop wallpaper policy initially failed because the domain users lacked the necessary NTFS permissions to access the network-hosted wallpaper resource. After correcting the permissions and refreshing Group Policy, the wallpaper displayed successfully.

Access control testing demonstrated that resource permissions could be enforced through department-based security group membership.

## 10 — Technical Evidence

Technical evidence was collected throughout the implementation process to document system configurations, security controls, troubleshooting activities, and validation results.

| Evidence ID | Description | Related Test | Evidence |
|---|---|---|---|
| E-001 | Logical architecture | Project infrastructure | [View Diagram](assets/ad-logical-architecture.png) |
| E-002 | AD DS and DNS configuration | T-001 | [View Evidence](screenshots/01-domain-controller/) |
| E-003 | Organizational Unit configuration | Directory administration | [View Evidence](screenshots/02-directory-administration/) |
| E-004 | Domain workstation enrollment | T-002 | [View Evidence](screenshots/03-workstation-enrollment/) |
| E-005 | Workstation inactivity policy | T-003 | [View Screenshot](screenshots/04-group-policy/01-workstation-inactivity-policy.png) |
| E-006 | Wallpaper configuration and remediation | T-004 | [View Evidence](screenshots/04-group-policy/) |
| E-007 | Department security groups | Access control implementation | [View Evidence](screenshots/05-access-control/) |
| E-008 | Department resource access testing | T-005, T-006 | [View Implementation Guide](docs/implementation-guide.md#step-5-security-groups) |


### Supporting Documentation

- [Logical Architecture Diagram](assets/ad-logical-architecture.png)
- [Detailed Implementation Guide](docs/implementation-guide.md)

Original implementation screenshots are retained within the repository to support the documented technical outcomes.

## 11 — Results and Metrics

### Project Outcome

The project successfully established a functional Active Directory laboratory environment supporting centralized identity administration, policy enforcement, and department-based resource access.

### Implementation Metrics

| Metric | Result |
|---|---|
| Active Directory Domains | 1 |
| Domain Controllers | 1 |
| Domain-Joined Workstations | 1 |
| Custom Organizational Units | 5 |
| Department Security Groups | 3 |
| Department File Shares | 3 |
| Custom Group Policies Implemented | 2 |
| Documented Test Scenarios | 6 |
| Test Scenarios Ultimately Passed | 6 |
| Documented Configuration Issues Resolved | 2 |

### Key Findings

- Active Directory functionality depends heavily on correctly configured DNS services.
- Organizational Units support targeted Group Policy application.
- Network-hosted Group Policy resources require appropriate access permissions.
- Department-based security groups simplify resource permission management.
- Positive and negative access testing provide valuable evidence of authorization behavior.

## 12 — Challenges and Troubleshooting

### Challenge 1 — Workstation Domain Enrollment

**Problem:**
The original Windows 11 Home virtual machine could not join the Active Directory domain.

**Investigation:**
Reviewed the operating system edition and its domain membership capabilities.

**Root Cause:**
Windows 11 Home does not support joining a traditional Active Directory domain.

**Resolution:**
Deployed a Windows 11 Pro virtual machine and configured its network settings to use the domain controller for DNS.

**Verification:**
Successfully joined CYBERPC1 to the domain and verified its computer object in Active Directory Users and Computers.

### Challenge 2 — Group Policy Wallpaper Deployment

**Problem:**
The centrally managed desktop wallpaper displayed a blank screen after Group Policy was applied.

**Investigation:**
Reviewed the Group Policy configuration, network resource location, and file permissions.

**Root Cause:**
Domain users lacked the necessary NTFS permissions to access the network-hosted wallpaper resource.

**Resolution:**
Modified the resource permissions to grant the required access to domain users.

**Verification:**
Refreshed Group Policy, signed out, and signed back in to confirm that the configured wallpaper displayed successfully.

### Troubleshooting Summary

These challenges reinforced the importance of identifying system dependencies, reviewing configuration requirements, investigating resource permissions, and validating corrective actions.

## 13 — Security Considerations

### Implemented Security Controls

| Risk | Potential Impact | Implemented Control |
|---|---|---|
| Unauthorized department resource access | Exposure of restricted information | Department security groups and resource permissions |
| Unattended workstation | Unauthorized session access | Automatic workstation locking after 600 seconds |
| Inconsistent workstation configuration | Configuration drift | Centralized Group Policy management |
| Individual permission assignments | Administrative complexity and excessive access | Department-based RBAC |

### Laboratory Limitations

This project represents an initial Active Directory implementation rather than a fully hardened production environment.

The following controls were not implemented or comprehensively validated within the documented project scope:

- Advanced password and account lockout policies.
- Privileged account separation.
- Comprehensive Active Directory security auditing.
- Centralized security event monitoring.
- Domain controller redundancy.
- Backup and disaster recovery testing.
- Advanced network segmentation and lateral movement controls.

### Laboratory Account Configuration

A non-expiring password setting was used during initial test-account configuration.

This was a laboratory convenience rather than a production security recommendation. Production account security should follow organizational authentication policies and applicable security guidance.

### Production Considerations

Before deploying a similar environment into production, additional security hardening, risk assessment, monitoring, access reviews, recovery planning, and security validation would be necessary.

## 14 — Lessons Learned

### Technical Knowledge

- Active Directory relies on integrated services that must function together.
- DNS configuration is essential for domain service discovery.
- Operating system capabilities must be evaluated before deployment.
- Organizational Units and security groups serve different administrative purposes.
- Share and NTFS permissions determine effective resource access.

### Security Knowledge

- Authentication and authorization are separate security functions.
- Role-based access control simplifies permission administration.
- Centralized policies support consistent security configuration.
- Positive and negative testing are essential for access control validation.
- Functional implementation does not establish comprehensive security.

### Professional Development

- Systematic troubleshooting and root cause analysis.
- Configuration management and technical validation.
- Technical diagramming and infrastructure documentation.
- Evidence-based reporting of technical results.
- Version control and professional project publication.

## 15 — Future Improvements

Future iterations of this laboratory environment will focus on additional defensive security capabilities.

- [ ] Configure and validate password and account lockout policies.
- [ ] Separate privileged and standard user accounts.
- [ ] Implement and review advanced security auditing.
- [ ] Analyze Windows authentication and security events.
- [ ] Integrate centralized logging with a SIEM platform.
- [ ] Evaluate Active Directory security configurations.
- [ ] Implement and test backup and recovery procedures.
- [ ] Conduct authorized defensive security testing.
- [ ] Document remediation activities and security improvements.

## 16 — Repository Structure

    Active-Directory-Domain-Lab/
    ├── assets/          # Project banner and visual branding
    ├── docs/            # Architecture and implementation guide
    ├── screenshots/     # Organized technical evidence
    ├── reports/         # Testing and validation reports
    ├── checklists/      # Security and publication reviews
    ├── .gitignore       # Git exclusion rules
    └── README.md       # Main project documentation

### Documentation

- [Implementation Guide](docs/implementation-guide.md)
- [Logical Architecture](assets/ad-logical-architecture.png)

## 17 — References and Resources

The following technical resources provide additional information about the technologies and security concepts demonstrated in this project.

### Microsoft Learn

- [Active Directory Domain Services Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)
- [Installing Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [DNS and Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/dns-and-ad-ds)
- [Group Policy Management Console](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/group-policy-management-console)
- [Group Policy Processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing)
- [Windows Access Control](https://learn.microsoft.com/windows/security/identity-protection/access-control/access-control)

### Related Projects

- [Virtual Cybersecurity Home Lab](https://github.com/richardpblair/Home-Lab-Setup)
- [Professional Cybersecurity Portfolio](https://richardpblair.github.io/)

## 18 — Ethical Use Disclaimer

This project was conducted for educational and professional development purposes within an authorized virtual laboratory environment.

The systems, user accounts, departmental resources, and security configurations documented in this project were established for technical learning and controlled testing.

This project is not intended to represent a fully hardened production Active Directory environment.

Any implementation of these techniques in an operational environment should follow organizational security policies, change management procedures, and appropriate authorization.

## 19 — Author

### Richard P. Blair

**Cybersecurity Student | CompTIA Certified | U.S. Army Veteran**

| Category | Details |
|---|---|
| University | Western Governors University |
| Degree | B.S. Cybersecurity and Information Assurance |
| Expected Graduation | 2027 |
| Professional Interests | Cybersecurity Operations, Identity and Access Management, Cloud Security |

### Professional Links

- [LinkedIn](https://www.linkedin.com/in/richardpblair/)
- [Cybersecurity Portfolio](https://richardpblair.github.io/)
- [GitHub](https://github.com/richardpblair)

---

> Build it. Break it safely. Understand it. Secure it. Document it.

**Discipline | Integrity | Continuous Learning**
