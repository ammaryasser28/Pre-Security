> **Goal of this section:**  
> You'll get to know the core management tools in Windows: Settings and Control Panel, Task Manager, Services, Task Scheduler, and Event Viewer, and finally the Registry. You'll understand why these exact places are the ones attackers use to stay on a machine (persistence), and how to detect it.

---

## Table of Contents

- [Overview](#overview)
- [Settings vs Control Panel](#settings-vs-control-panel)
- [Task Manager](#task-manager)
- [Services](#services)
- [Task Scheduler](#task-scheduler)
- [Event Viewer](#event-viewer)
- [The Windows Registry](#the-windows-registry)
- [Persistence: Where Attackers Hide](#persistence-where-attackers-hide)
- [Useful Run Shortcuts](#useful-run-shortcuts)
- [SOC Analyst Perspective](#soc-analyst-perspective)
- [Summary](#summary)

---

## Overview

In the previous section you got to know files and users. Here we'll see **how Windows runs things**: the programs running right now, the services running in the background, the tasks that run at set times, and the Registry that holds the settings for everything.

> [!IMPORTANT]
> Any malware that wants to stay on a machine after a restart has to register itself in one of these places: a service, a scheduled task, or a Registry Run key. That's why this section is the map of places you'll search in any investigation on a Windows machine.

---

## Settings vs Control Panel

| | Settings | Control Panel |
|---|---|---|
| **How to open it** | `Win + I` | Type `control` in Run |
| **Look** | Modern, simple interface | The classic interface |
| **Used for** | Everyday settings: Wi-Fi, updates, accounts | Advanced settings not yet moved to Settings |

The most important security items in Settings:

- **Windows Update:** security updates. An unpatched machine is the easiest target.
- **Windows Security:** Microsoft Defender Antivirus and the firewall.
- **Accounts:** users and sign-in options.

---

## Task Manager

You open it with `Ctrl + Shift + Esc`, and it shows everything running on the machine right now.

| Tab | What's In It |
|---|---|
| **Processes** | Running programs and their CPU, memory, and network usage |
| **Performance** | Overall resource usage |
| **Startup apps** | Programs that start automatically at sign-in |
| **Users** | Users signed in right now |
| **Details** | Every process by its real name, its **PID**, and the user running it |
| **Services** | Services and their status |

### Process and PID

A **process** is a program running in memory. Every process has a unique number called a **PID (Process ID)**, and has a **parent process** that started it.

```mermaid
flowchart TD
    E["explorer.exe<br/>The desktop shell"] --> W["winword.exe<br/>Microsoft Word"]
    W --> P["powershell.exe<br/>Unexpected child process"]
```

> [!WARNING]
> The relationship between parent and child is very important in an investigation. It's normal for Word to be opened from `explorer.exe`, but if Word itself starts `powershell.exe`, that's most likely a **malicious macro** in a phishing document. EDRs look for exactly these patterns.

---

## Services

A **service** is a program that runs in the background without an interface, and usually starts with the machine, even before anyone signs in. Examples: Windows Update, the Print Spooler, the DNS Client.

You open them from `services.msc`.

| Startup Type | Meaning |
|---|---|
| **Automatic** | Starts when the machine boots |
| **Automatic (Delayed Start)** | Starts a little after the machine boots |
| **Manual** | Starts when a program or user asks for it |
| **Disabled** | Never starts |

Every service runs as a specific account, usually **Local System**, **Local Service**, or **Network Service**.

> [!IMPORTANT]
> A service running as **Local System** has more privileges than the Administrator. That's why an attacker who can install a new service gets full control of the machine, and stays there after every restart.

---

## Task Scheduler

**Task Scheduler** (`taskschd.msc`) runs programs at set times or on certain events, such as: every day at 3 AM, at every sign-in, or when the machine starts.

Windows itself uses it for many things, such as updates and maintenance.

| Trigger | Example |
|---|---|
| **On a schedule** | Every day, every week, every hour |
| **At log on** | At every sign-in |
| **At startup** | When the machine boots |
| **On an event** | When a specific event is written to the logs |

> [!WARNING]
> A new scheduled task that runs PowerShell or a file from `AppData` every hour is one of the most common persistence methods. When you investigate a machine, review the recently created tasks.

---

## Event Viewer

**Event Viewer** (`eventvwr.msc`) is where Windows records all important events, and it's **the most important data source for the SOC** on Windows machines.

| Log | What It Records |
|---|---|
| **Application** | Program events: errors and crashes |
| **Security** | Sign-ins, user creation, permission changes (you need admin rights to view it) |
| **System** | Operating system events: services, drivers, and shutdown |

Each event has an **Event ID** that describes its type:

| Event ID | Log | Meaning |
|---|---|---|
| **4624** | Security | Successful logon |
| **4625** | Security | Failed logon |
| **4688** | Security | A new process was created (if this auditing is enabled) |
| **7045** | System | A new service was installed |
| **4698** | Security | A new scheduled task was created (if this auditing is enabled) |

> [!NOTE]
> This is only an introduction. Windows logs in detail, and how to read them and investigate with them, are covered in Essentials and in SEC450.

---

## The Windows Registry

The **Registry** is a central database where Windows stores the settings of the system, programs, and users. You open it with `regedit`.

### Structure

The Registry is organized like folders:

- **Hives:** the top level.
- **Keys:** like folders.
- **Values:** like files, and each value has a name, a type, and data.

| Hive | What's In It |
|---|---|
| **HKEY_LOCAL_MACHINE (HKLM)** | Settings for the whole machine, for all users |
| **HKEY_CURRENT_USER (HKCU)** | Settings for the user signed in right now |
| **HKEY_USERS (HKU)** | Settings for all users with a loaded profile |
| **HKEY_CLASSES_ROOT (HKCR)** | Linking file types to programs (`.docx` opens with Word) |
| **HKEY_CURRENT_CONFIG (HKCC)** | Current hardware settings |

An example of a full path:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

> [!WARNING]
> Editing the Registry wrongly can break Windows. In any lab, **export** the key before you edit it, and never edit it on a real work machine unless you know exactly what you're doing.

---

## Persistence: Where Attackers Hide

**Persistence** is the attacker making sure their malware runs again on its own after a restart or sign-out. Its most common locations on Windows:

| Location | Example | Tool to See It |
|---|---|---|
| **Registry Run Keys** | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | `regedit` |
| **Startup Folder** | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup` | File Explorer |
| **Services** | A new service with Startup Type = Automatic | `services.msc` |
| **Scheduled Tasks** | A task that runs at logon or every hour | `taskschd.msc` |

```mermaid
flowchart LR
    M["Malware runs once"] --> R["Adds a Run key"]
    M --> S["Installs a service"]
    M --> T["Creates a scheduled task"]
    R --> X["Restart or next login"]
    S --> X
    T --> X
    X --> M2["Malware runs again automatically"]
```

> [!TIP]
> The **Autoruns** tool from Microsoft Sysinternals shows all of these persistence locations (and more) on one screen, and highlights programs that aren't digitally signed. It's one of the first tools you open on a suspicious machine.

---

## Useful Run Shortcuts

Press `Win + R` and type:

| Command | Opens |
|---|---|
| `taskmgr` | Task Manager |
| `services.msc` | Services |
| `taskschd.msc` | Task Scheduler |
| `eventvwr.msc` | Event Viewer |
| `regedit` | Registry Editor |
| `lusrmgr.msc` | Local Users and Groups |
| `compmgmt.msc` | Computer Management (most of the tools above in one place) |
| `msinfo32` | Machine and system information |

---

## SOC Analyst Perspective

| Threat | MITRE ATT&CK Reference |
|---|---|
| Registry Run Keys / Startup Folder | T1547.001 - Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder |
| Installing a malicious service | T1543.003 - Create or Modify System Process: Windows Service |
| Scheduled task for persistence | T1053.005 - Scheduled Task/Job: Scheduled Task |

### Detection & Best Practices

- **Event ID 7045** in the System log: any newly installed service, especially if its path is in `Temp` or `AppData` or contains `powershell`.
- **Event ID 4698** in the Security log: a new scheduled task was created.
- **Event ID 4688**: a new process; check its parent process (Word starting PowerShell = a warning sign).
- Compare the current Run keys and services with a clean machine of the same type (a **baseline**) to find what's been added.

> [!IMPORTANT]
> Many important events (like 4688 and 4698) are only recorded if the **audit policy** is configured. If you search for them and don't find them, that doesn't mean the event didn't happen; the logging itself may not be enabled.

---

## Summary

- **Settings** and **Control Panel** hold the system settings, and the most important for security are Windows Update and Windows Security.
- **Task Manager** shows processes and PIDs, and the relationship between the **parent** and **child process** is one of the most important pieces of evidence in an investigation.
- **Services** run in the background, usually as **Local System**, so a malicious service gives the attacker full control.
- **Task Scheduler** runs programs at set times or on events, and it's a favourite place for persistence.
- **Event Viewer** holds the Application, Security, and System logs, and each event has an **Event ID** like 4624, 4625, and 7045.
- The **Registry** is the settings database, split into hives like **HKLM** and **HKCU**, and its **Run keys** are among the most common persistence locations.
- The **Autoruns** tool gathers all persistence locations on one screen.
