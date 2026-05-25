# Printer Troubleshooting Lab

## Objective

Simulate a printer-related support ticket by stopping the Windows Print Spooler service, diagnosing the issue, and restoring printing functionality.

---

## Technologies Used

- Windows 10
- Windows Services
- Microsoft Print to PDF
- VMware Workstation

---

## Scenario

A user reports that documents are not printing.

The objective was to identify the cause of the issue and restore normal printing functionality using standard IT support troubleshooting procedures.

---

## Tasks Performed

- Verified available printers
- Tested successful printing using Microsoft Print to PDF
- Opened Windows Services console
- Identified the Print Spooler service
- Stopped the Print Spooler service to simulate printer failure
- Attempted to print and verified printing issues
- Diagnosed the root cause
- Restarted the Print Spooler service
- Verified successful printing after remediation

---

## Commands Used

```cmd
net stop spooler
net start spooler
```

---

## Troubleshooting Process

1. Verified printer availability
2. Checked printer functionality
3. Inspected Windows Services
4. Identified Print Spooler service status
5. Restarted service
6. Retested printing functionality
7. Confirmed issue resolution

---

## Skills Learned

- Printer troubleshooting
- Windows service management
- Helpdesk troubleshooting methodology
- Root cause analysis
- Service recovery procedures

---

## Outcome<img width="4032" height="3024" alt="IMG_3966" src="https://github.com/user-attachments/assets/81f65615-571d-4a39-ac03-45f1c45d7cb1" />
<img width="4032" height="3024" alt="IMG_3963" src="https://github.com/user-attachments/assets/166ef8f2-d784-4443-9456-fb32e14e1987" />
<img width="4032" height="3024" alt="IMG_3962" src="https://github.com/user-attachments/assets/d805173d-befe-4dbb-8034-18de0b39ffe4" />
<img width="4032" height="3024" alt="IMG_3961" src="https://github.com/user-attachments/assets/ce6175c3-75d6-492a-ae7a-04eee66b14f1" />
<img width="3024" height="4032" alt="IMG_7D2A995F-6A06-42B5-957E-7F066D675155" src="https://github.com/user-attachments/assets/a9a1d48b-193f-4f0c-9a4c-d44641e3069d" />
<img width="4032" height="3024" alt="IMG_3965" src="https://github.com/user-attachments/assets/f5a1471c-2a68-4c47-bf9b-8a43753ee947" />


Successfully diagnosed and resolved a simulated printer failure by restoring the Print Spooler service and confirming successful printing functionality.
