> **Goal of this section:**  
> You'll get to know Windows from the inside: its editions, its file system (NTFS) and the most important folders in it, permissions, and the types of user accounts and UAC. This is the foundation you need before Active Directory and Windows logs, because most of the machines you'll investigate as a SOC analyst run Windows.

---

## Table of Contents

- [Overview](#overview)
- [Windows Editions](#windows-editions)
- [The Desktop and File Explorer](#the-desktop-and-file-explorer)
- [The NTFS File System](#the-ntfs-file-system)
- [Important Windows Folders](#important-windows-folders)
- [NTFS Permissions](#ntfs-permissions)
- [Alternate Data Streams (ADS)](#alternate-data-streams-ads)
- [User Accounts](#user-accounts)
- [User Account Control (UAC)](#user-account-control-uac)
- [SOC Analyst Perspective](#soc-analyst-perspective)
- [Summary](#summary)

---

## Overview

**Windows** is the operating system running on most employee machines in companies around the world, and also on a large share of servers (Windows Server). That's why most of the attacks you'll see in the SOC, such as phishing, ransomware, and credential theft, target Windows machines.

In Linux Fundamentals you learned to work with the system from the terminal. Here you'll see the same ideas in Windows: where the files are, who the users are, and who has permission on what.

> [!NOTE]
> If Linux is like an open workshop with all its tools in front of you in the terminal, Windows is like a modern car: most things have a button in the interface, but under the hood the same mechanics are there, and as an analyst you need to know how to open the hood.

---

## Windows Editions

| Edition | Where It's Used | Security Notes |
|---|---|---|
| **Windows Home** | Personal machines | Can't join a domain, and has no Group Policy Editor |
| **Windows Pro** | Small and medium businesses | Supports domain join, BitLocker, and Group Policy |
| **Windows Enterprise** | Large companies | Extra security features and stronger central management |
| **Windows Server** | Servers | Runs roles like Active Directory, DNS, DHCP, and File Server |

> [!IMPORTANT]
> When you investigate an alert, the first thing to know is **whether the machine is a workstation or a server**. An unusual login on an employee's laptop is very different from an unusual login on a **domain controller**.

---

## The Desktop and File Explorer

The main parts of the Windows interface:

| Element | What It Does |
|---|---|
| **Desktop** | The main screen; any file on it actually lives in `C:\Users\<username>\Desktop` |
| **Start Menu** | Opens programs and settings, and search |
| **Taskbar** | Open programs and notifications |
| **File Explorer** | Browsing files and folders (shortcut `Win + E`) |

> [!TIP]
> Windows hides a lot by default. In File Explorer → **View**, enable **File name extensions** and **Hidden items**. Without extensions, a file named `invoice.pdf.exe` appears to the user as `invoice.pdf`, and that's an old phishing trick that still works.

---

## The NTFS File System

A **file system** is the way an operating system organizes files on the disk. Modern Windows uses **NTFS (New Technology File System)**.

| Feature | NTFS | FAT32 |
|---|---|---|
| **Maximum size of one file** | Huge (practically no limit) | 4 GB |
| **Permissions** | Yes, per file and folder | No |
| **Journaling** | Yes, it logs changes so it can recover if the machine loses power | No |
| **Encryption** | Supports EFS and BitLocker | No |
| **Alternate Data Streams** | Yes | No |
| **Used for** | The system drive of any modern Windows | Old USB flash drives |

### Drive Letters

Windows gives each disk or partition a letter:

- `C:\` is the **system drive** where Windows is installed.
- `D:\` and `E:\` for other disks, partitions, or USB drives.

> [!NOTE]
> In Linux everything is under `/` (root). In Windows each drive has its own root, and paths use a **backslash** `\`, not `/`: for example `C:\Users\ahmed\Documents`.

---

## Important Windows Folders

| Folder | What's In It |
|---|---|
| `C:\Windows` | The operating system's own files |
| `C:\Windows\System32` | The most important system programs and files (`cmd.exe`, `powershell.exe`, drivers) |
| `C:\Program Files` | Installed 64-bit programs |
| `C:\Program Files (x86)` | Installed 32-bit programs on 64-bit Windows |
| `C:\Users\<username>` | Each user's profile: Desktop, Documents, Downloads |
| `C:\Users\<username>\AppData` | Program settings and data for that user (hidden folder) |
| `C:\ProgramData` | Program data shared by all users (hidden) |
| `C:\Windows\Temp` and `%TEMP%` | Temporary files |

Inside `AppData` there are 3 folders:

| Subfolder | Used For |
|---|---|
| **Roaming** | Settings that move with the user if they log in to another machine in the domain |
| **Local** | Data specific to this machine only (cache, temporary files) |
| **LocalLow** | Like Local, but for programs running with low privileges |

> [!WARNING]
> Malware loves folders like `AppData`, `Temp`, and `ProgramData`, because a normal user can write to them without admin rights, and most people never look inside. An `.exe` running from `C:\Users\<user>\AppData\Local\Temp` is a sign worth investigating.

---

## NTFS Permissions

In Linux you have `r`, `w`, and `x`. In NTFS, permissions are more detailed, and you see them from: right-click the file → **Properties** → **Security**.

| Permission | What It Allows |
|---|---|
| **Full Control** | Everything, including changing the permissions themselves and taking ownership |
| **Modify** | Read, write, and delete |
| **Read & Execute** | Read and run programs |
| **List Folder Contents** | See the contents of the folder |
| **Read** | Open and read the file only |
| **Write** | Write and add files |

### Inheritance

Any new file or folder inherits permissions from the folder above it by default. This makes management easier, but it can also give more access than needed if the parent folder is set up wrong.

> [!IMPORTANT]
> Just like Linux permissions follow the principle of least privilege, the same idea applies here: a folder with HR data should be **Read** only for most people, and **Modify** for the HR team only. If `Everyone` has **Full Control** on a sensitive folder, that's a serious misconfiguration.

---

## Alternate Data Streams (ADS)

A feature of NTFS that lets a single file hold more than one **stream** of data. The main stream is the content you see, but there can be other hidden streams.

A real and useful example: when you download a file from the internet, Windows adds a stream called `Zone.Identifier` saying the file came from the internet, and that's why you get a warning before running it. This feature is called **Mark of the Web (MotW)**.

```text
report.docx                    <- The content you see
report.docx:Zone.Identifier    <- Hidden stream: ZoneId=3 (Internet)
```

> [!WARNING]
> Attackers can hide an entire payload inside an ADS of a normal file, and the file's visible size in File Explorer stays the same. The `dir /r` command in CMD reveals hidden streams.

---

## User Accounts

### Types of Accounts

| Account Type | Permissions |
|---|---|
| **Standard User** | Uses programs and edits their own files, but can't install system-wide programs or change sensitive settings |
| **Administrator** | Full control of the machine: install programs, create users, change any setting |

### Important Built-in Accounts

| Account | Description |
|---|---|
| **Administrator** | The original admin, disabled by default in modern Windows |
| **Guest** | A guest account with very few permissions, disabled by default |
| **SYSTEM** | Not an account a human logs in with; it's the account the operating system itself runs as, and on the machine its privileges are **higher than the Administrator's** |

### Managing Users

- From **Settings** → **Accounts** for simple management.
- From **Local Users and Groups** (type `lusrmgr.msc` in Run with `Win + R`) for detailed management; this isn't available in Windows Home.

### The SID

Every user and group has a unique number called a **SID (Security Identifier)** like `S-1-5-21-...-1001`. Windows works with the SID, not the name, so if you rename a user, the SID stays the same.

> [!TIP]
> The original Administrator account's SID always ends in **500**, and the Guest's ends in **501**. If you see activity in the logs from the account with RID 500 and that account is supposed to be disabled, it's worth investigating.

---

## User Account Control (UAC)

Even if you're an administrator, Windows doesn't run everything with admin rights all the time. When a program needs elevated rights, a **UAC** screen asks you: "Do you want to allow this app to make changes to your device?"

```mermaid
flowchart LR
    A["Program asks for admin rights"] --> B{"User is admin?"}
    B -->|"Yes"| C["UAC prompt: Yes or No"]
    B -->|"No"| D["UAC asks for admin username and password"]
    C -->|"Yes"| E["Program runs elevated"]
    D -->|"Correct credentials"| E
```

> [!IMPORTANT]
> UAC protects against a malicious program silently getting admin rights. That's why there are attack techniques called **UAC Bypass** whose goal is to get past this screen, and they're among the things an EDR looks for.

---

## SOC Analyst Perspective

| Threat | MITRE ATT&CK Reference |
|---|---|
| Creating a new local account so the attacker can stay on the machine | T1136.001 - Create Account: Local Account |
| Hiding a payload in an Alternate Data Stream | T1564.004 - Hide Artifacts: NTFS File Attributes |
| Bypassing UAC | T1548.002 - Abuse Elevation Control Mechanism: Bypass User Account Control |

### Detection & Best Practices

- Watch for **Event ID 4720** (a user account was created) and **Event ID 4732** (a member was added to a local group such as Administrators) in the Security log.
- Any unknown program running from `AppData`, `Temp`, or `ProgramData` is worth investigating.
- Know who the administrators are on each machine, and escalate any unexpected new admin immediately.
- Regular employees should work with **standard accounts**, and the admin account should only be used when needed.

> [!TIP]
> When you find a suspicious file, record its **full path**. The same file name `svchost.exe` is probably normal in `C:\Windows\System32`, but in `C:\Users\Public` it's most likely malware impersonating a system program.

---

## Summary

- **Windows** is the most widespread operating system in companies, which makes it the first target of most attacks.
- Windows Server runs sensitive roles like **Active Directory**, so you need to tell workstations and servers apart in any investigation.
- **NTFS** is the Windows file system, and it supports **permissions**, **journaling**, **encryption**, and **Alternate Data Streams**.
- Folders like `AppData`, `Temp`, and `ProgramData` are writable by normal users, which makes them a favourite place for malware.
- **NTFS permissions** (Full Control, Modify, Read & Execute, Read, Write) are inherited from the parent folder, and excess permissions on sensitive data are a risk.
- There are **standard** and **administrator** accounts, the **SYSTEM** account has the highest privileges on the machine, and every account has a unique **SID**.
- **UAC** asks for approval before any change with admin rights, and attackers try to get past it with **UAC Bypass** techniques.
