# Orthanc PACS and DICOM Integration Lab

## Overview

This project documents the creation of a virtualized DICOM testing environment using Ubuntu Desktop 24.04 LTS, VirtualBox, and Orthanc PACS.

The primary objective was to gain a practical understanding of how medical imaging applications communicate with PACS systems using the DICOM standard. The project was inspired by real-world DICOM configuration scenarios encountered while supporting DICOM-enabled ophthalmic imaging systems.

While originally created as a learning exercise to improve understanding of DICOM functionality within Keeler products such as Kinexis, the project provided valuable hands-on experience with PACS deployment, DICOM networking, troubleshooting, and interoperability.

---

## Key Outcomes

- Successfully deployed an Orthanc PACS server on Ubuntu Linux.
- Configured VirtualBox networking between the host and guest operating systems.
- Configured and verified DICOM communication services.
- Gained practical experience with AE Titles, DICOM ports, and PACS architecture.
- Successfully established communication between a DICOM client and PACS server.
- Validated connectivity using DICOM Echo (C-ECHO).
- Developed a practical understanding of both DICOM Store and DICOM Worklist workflows.
- Troubleshot firewall, networking, and PACS connectivity issues.

---

## Technologies Used

| Component | Purpose |
|------------|-----------|
| Ubuntu Desktop 24.04 LTS | Virtual Machine Operating System |
| VirtualBox | Virtualization Platform |
| Orthanc | Open-Source PACS Server |
| DICOM Protocol | Medical Imaging Communication Standard |
| Kinexis | Ophthalmic Imaging Application |
| Wireshark | Network Analysis and Troubleshooting |

---

## Lab Architecture

```text
+------------------------+
|      Kinexis Client    |
|                        |
| Local AE: KINEXIS      |
+-----------+------------+
            |
            | DICOM C-ECHO
            | DICOM C-STORE
            |
            v
+------------------------+
|      Orthanc PACS      |
|                        |
| AE Title: ORTHANC      |
| DICOM Port: 4242       |
+-----------+------------+
            |
            | HTTP
            |
            v
+------------------------+
|  Orthanc Web Explorer  |
|      Port: 8042        |
+------------------------+
```

---

## Objectives

### Primary Goals

- Build a lightweight PACS environment.
- Understand PACS architecture.
- Learn DICOM configuration.
- Understand AE Titles.
- Simulate customer PACS integrations.
- Test DICOM image uploads.
- Verify DICOM connectivity.

### Secondary Goals

- Learn Linux system administration.
- Gain familiarity with medical imaging infrastructure.
- Capture troubleshooting procedures.
- Build practical experience with healthcare interoperability standards.

---

## Environment Setup

### Virtual Machine Configuration

| Setting | Value |
|----------|----------|
| Operating System | Ubuntu Desktop 24.04 LTS |
| CPU | 2 vCPUs |
| Memory | 4 GB |
| Storage | 25 GB |
| Networking | NAT + Host-Only Adapter |

---

## DICOM Concepts Learned

### AE Titles

An AE Title (Application Entity Title) is the logical identifier used by DICOM applications when communicating across a network.

Example:

| System | AE Title |
|----------|----------|
| Kinexis | KINEXIS |
| Orthanc | ORTHANC |

---

### DICOM Store

DICOM Store allows images captured by a medical device or imaging application to be uploaded to a PACS archive.

Workflow:

```text
Kinexis
    │
    ▼
Orthanc PACS
```

---

### DICOM Worklist

DICOM Worklist allows patient demographics to be retrieved before imaging.

Workflow:

```text
PACS / RIS
    │
    ▼
Kinexis
```

Benefits include:

- Reduced manual data entry
- Fewer patient identification errors
- Faster clinical workflow

---

### DICOM Echo (C-ECHO)

DICOM Echo is used to verify communication between two DICOM systems.

Successful Echo validation confirms:

- Network connectivity
- Correct IP configuration
- Correct AE Title configuration
- PACS availability
- DICOM service accessibility

---

## Project Implementation

### Orthanc Installation

Orthanc was installed on Ubuntu Desktop using the Ubuntu package repository and configured as a lightweight PACS server.

### Network Configuration

VirtualBox was configured using:

- NAT Adapter (Internet connectivity)
- Host-Only Adapter (Host-to-VM communication)

This allowed the Windows host system to communicate directly with the Ubuntu-based PACS server.

### Firewall Configuration

Firewall rules were configured to allow DICOM traffic to reach Orthanc.

Primary ports:

| Service | Port |
|----------|----------|
| DICOM | 4242 |
| Orthanc Web Interface | 8042 |

---

## Validation and Testing

### DICOM Service Validation

The Orthanc service was confirmed to be listening on the expected DICOM port.

Expected result:

```text
0.0.0.0:4242
```

---

### DICOM Echo Test

A successful DICOM Echo test was performed between the client and Orthanc.

Result:

```text
Verify Echo Successful
```

This confirmed that communication between the DICOM client and PACS server had been successfully established.

---

## Challenges Encountered

### VirtualBox Networking

Initially only NAT connectivity was available.

**Resolution**

Implemented a Host-Only adapter to provide stable communication between the Windows host and Ubuntu virtual machine.

---

### PACS Authentication

Additional time was required to identify the active Orthanc configuration files and authentication settings.

**Resolution**

Reviewed Orthanc configuration files and validated active authentication settings.

---

### Firewall Configuration

Connectivity testing initially identified access restrictions to DICOM services.

**Resolution**

Validated firewall rules and confirmed DICOM traffic was permitted on port 4242.

---

## Skills Demonstrated

- Linux Administration
- Virtual Machine Management
- Network Configuration
- DICOM Fundamentals
- PACS Deployment
- Firewall Configuration
- Healthcare IT Systems
- Technical Troubleshooting
- Infrastructure Documentation

---

## Security Considerations

Several security considerations were identified during this project:

- DICOM communication commonly operates over TCP port 4242.
- PACS administrative interfaces should be protected by authentication.
- Access to DICOM services should be restricted using firewall rules.
- Default credentials should never be used in production environments.
- Additional protection can be achieved using TLS encryption and network segmentation.

Future improvements could include integrating Orthanc with Wazuh SIEM to monitor:

- Authentication attempts
- Service changes
- Configuration modifications
- Network activity
- PACS availability

---

## Lessons Learned

Through this project I gained practical experience with:

- Installing and administering Orthanc.
- Understanding PACS architecture.
- Configuring DICOM networking.
- Working with AE Titles.
- Troubleshooting connectivity issues.
- Managing Linux services and firewall rules.
- Understanding how medical imaging devices integrate with PACS environments.
- Interpreting DICOM Store and Worklist workflows.

---

## Future Enhancements

Planned improvements include:

- Implementing DICOM Worklists.
- Capturing and analyzing DICOM traffic using Wireshark.
- Integrating Orthanc with Wazuh.
- Implementing TLS encryption.
- Deploying Orthanc via Docker.
- Exploring HL7 integration.
- Building a multi-system PACS environment for interoperability testing.

---

## Conclusion

This project successfully demonstrated the deployment and configuration of an Orthanc PACS environment capable of supporting DICOM communications. The lab provided valuable hands-on exposure to medical imaging infrastructure, DICOM workflows, PACS integration, and network troubleshooting while developing practical skills applicable to healthcare IT, technical support, and cybersecurity.
