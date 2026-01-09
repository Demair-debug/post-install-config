<p align="center">
  <img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

# osTicket: Post-Installation Configuration

This repository documents **post-installation configuration** for osTicket after completing the installation in the previous repository:

- [osTicket: Prerequisites and Installation (Part 1)](https://github.com/Demair-debug/osticket-prereqs)


The focus of this repository is to perform required **post-install cleanup and basic hardening**, and to establish a clean starting point for operational configuration.

---

## Video Demonstration

Coming soon (screenshots and video tutorial will be added later).

---

## Environments and Technologies Used

- Microsoft Azure (Virtual Machines / Compute)
- Windows 10
- Remote Desktop (RDP)
- Internet Information Services (IIS)
- osTicket (v1.15.8)
- MySQL (installed during Part 1)

---

## Operating Systems Used

- Windows 10 (Primary)
- Windows 11 (Compatible)

---

## Prerequisites

This repository assumes you have already completed Part 1 and that osTicket is installed and accessible at:

- Admin / Staff Control Panel (SCP): http://localhost/osTicket/scp/login.php
- End User Portal: http://localhost/osTicket/

---

# Post-Installation Steps (Do Not Skip / In Order)

## 1) Delete the osTicket Setup Directory (Required)

After installation, the `setup` directory must be removed to prevent re-running the installer and to reduce risk.

Delete:

- `C:\inetpub\wwwroot\osTicket\setup`

<img width="1243" height="912" alt="image" src="https://github.com/user-attachments/assets/8d9ed57c-e052-4df1-8183-b0d76e356aa6" />


**Why this matters:** Leaving the setup directory in place can expose the installation workflow and may allow unintended reconfiguration.

---

## 2) Lock Down the osTicket Configuration File (Required)

After installation, restrict the osTicket configuration file so it cannot be modified by the installer or by unintended processes.

Set permissions on:

- `C:\inetpub\wwwroot\osTicket\include\ost-config.php`

Change permissions to:

- **Read-only**

This step is part of the post-install hardening process. During installation, `ost-config.php` may be given broad permissions so the web installer can write to it. After installation, we **lock it down**.

**Why this matters:** The `ost-config.php` file contains core configuration values (including database connection details). Setting it to read-only reduces risk of tampering and accidental modification.

## Step Note: Lock Down `ost-config.php` (Disable Inheritance + Set to Read-Only)


### Target file
`C:\inetpub\wwwroot\osTicket\include\ost-config.php`

---

### A) Disable Inheritance (remove inherited permissions)

1. Open **File Explorer**
2. Navigate to:  
   `C:\inetpub\wwwroot\osTicket\include\`
3. Right-click **ost-config.php** → **Properties**
4. Click the **Security** tab
5. Click **Advanced**
6. Click **Disable inheritance**
7. When prompted, select:  
   **Remove all inherited permissions from this object**

At this point, the file has **no inherited ACL entries**, and only explicitly-added permissions will apply.

---

### B) Add permissions back as Read-Only (minimum required)

> Goal: allow IIS to **read** the config, but prevent edits.

1. In the **Advanced Security Settings** window, click **Add**
2. Click **Select a principal**
3. Add the following entries (repeat Add → Select a principal for each):

#### 1) Administrators — Full Control
- Principal: `Administrators`
- Basic permissions: **Full control**
- Applies to: **This object only**

#### 2) SYSTEM — Full Control
- Principal: `SYSTEM`
- Basic permissions: **Full control**
- Applies to: **This object only**

#### 3) IIS_IUSRS — Read & execute
- Principal: `IIS_IUSRS`
- Basic permissions: **Read & execute**
- Applies to: **This object only**

<img width="1018" height="636" alt="image" src="https://github.com/user-attachments/assets/710ef770-c7cd-4d75-b704-1b048c7e21fd" />


4. Click **OK** to close each permission entry
5. Click **Enable Inheritance** 
6. Click **Apply** → **OK** to exit the Advanced Security Settings window

---

### C) Set the file attribute to Read-only (extra safety)

1. Right-click **ost-config.php** → **Properties**
2. On the **General** tab, check: **Read-only**
3. Click **Apply** → **OK**

<img width="481" height="625" alt="image" src="https://github.com/user-attachments/assets/ea55c88f-76eb-48d1-a53a-de0263a35cf5" />


---

## Validation

Confirm that osTicket still loads successfully after cleanup and permission changes:

- **Admin / Staff Control Panel (SCP) Login:**  
  http://localhost/osTicket/scp/login.php

<img width="1173" height="614" alt="image" src="https://github.com/user-attachments/assets/9dc73422-cd24-4386-9d32-6a9cc046db7f" />


- **End User Portal:**  
  http://localhost/osTicket/

<img width="1385" height="728" alt="image" src="https://github.com/user-attachments/assets/8cf70177-01a7-4083-b4ee-a552eb8ceead" />


If both pages load after cleanup, post-install hardening is complete, and the environment is ready for configuration/testing.

---

## Outcome

At this point:

- The osTicket installer directory has been removed
- The primary osTicket configuration file has been locked down
- The deployment remains functional and ready for further configuration

Next repository in this series: [osTicket: Ticket Lifecycle Examples](https://github.com/kylekincaid/ticket-lifecycle) 
