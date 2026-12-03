# Kinexis DICOM Lab with Orthanc

## Project Overview

This project documents the creation of a DICOM test environment using **Ubuntu Desktop 24.04 LTS** and **Orthanc PACS**.

The primary objective was to gain a practical understanding of:

- DICOM networking
- PACS communication
- DICOM Store
- DICOM Worklists
- AE Titles
- DICOM Echo (Verification)
- Medical imaging interoperability
- Troubleshooting DICOM connectivity issues

This lab was created to better understand how medical imaging devices and applications communicate with PACS systems, as well as to simulate customer DICOM configurations in a controlled environment.

---

## Technologies Used

| Component | Purpose |
|------------|-----------|
| Ubuntu Desktop 24.04 LTS | Virtual Machine Operating System |
| Orthanc | Open-source PACS Server |
| VirtualBox / Hyper-V / VMware | Virtualization Platform |
| DICOM Protocol | Medical Imaging Communication Standard |
| Kinexis | Imaging Application |
| Wireshark (Optional) | Network Analysis |

---

## Lab Architecture

```text
+------------------------+
|     Kinexis Client     |
|                        |
| Local AE: KINEXIS      |
+-----------+------------+
            |
            |
            | DICOM Store
            |
            v
+------------------------+
|      Orthanc PACS      |
|                        |
| AE: ORTHANC            |
| Port: 4242             |
+-----------+------------+
            |
            |
            v
+------------------------+
|   Orthanc Web Viewer   |
|     Port: 8042         |
+------------------------+
```

---

## Objectives

### Primary Goals

- Build a lightweight PACS environment.
- Learn DICOM configuration.
- Understand AE Titles.
- Simulate customer PACS integrations.
- Test DICOM image uploads.
- Verify DICOM connectivity.

### Secondary Goals

- Learn Linux system administration.
- Gain familiarity with medical imaging infrastructure.
- Capture troubleshooting procedures.
- Build a portfolio project combining healthcare technology and networking.

---

# Environment Setup

## Ubuntu Installation

Create an Ubuntu Desktop virtual machine with:

| Setting | Value |
|----------|----------|
| Operating System | Ubuntu Desktop 24.04 LTS |
| CPU | 2 vCPUs |
| Memory | 4 GB |
| Storage | 25 GB |
| Network | Bridged Adapter |
