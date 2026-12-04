> **Goal of this section:**  
> You'll learn to use the command line in Windows in two ways: classic CMD and PowerShell. You'll know the most important commands you'll need in an investigation (who is signed in, which processes are running, who is talking to whom on the network), and you'll understand why PowerShell itself is one of the tools attackers use most.

---

## Table of Contents

- [Overview](#overview)
- [CMD vs PowerShell](#cmd-vs-powershell)
- [Essential CMD Commands](#essential-cmd-commands)
- [Investigation Commands in CMD](#investigation-commands-in-cmd)
- [PowerShell Basics](#powershell-basics)
- [The PowerShell Pipeline](#the-powershell-pipeline)
- [Investigation Commands in PowerShell](#investigation-commands-in-powershell)
- [Execution Policy](#execution-policy)
- [How Attackers Abuse PowerShell](#how-attackers-abuse-powershell)
- [SOC Analyst Perspective](#soc-analyst-perspective)
- [Summary](#summary)

---

## Overview

In Linux Fundamentals you learned commands like `ls`, `cd`, and `cat`. In Windows you have two command lines:

- **Command Prompt (CMD):** the old and simple one; type `cmd` in Run.
- **PowerShell:** the modern and more powerful one; type `powershell` in Run.

> [!TIP]
> To open either of them with admin rights: search for it in the Start Menu → right-click → **Run as administrator**. Many commands (like `netstat -b`) need admin rights.

---

## CMD vs PowerShell

| | CMD | PowerShell |
|---|---|---|
| **Introduced** | Since the MS-DOS days | 2006 |
| **Commands** | Short commands like `dir` and `copy` | **Cmdlets** in the form `Verb-Noun` like `Get-Process` |
| **Output** | Text | **Objects** with properties you can filter on |
| **Scripting** | Limited batch files (`.bat`) | Very powerful scripts (`.ps1`) |
| **Reaches** | Files and basic commands | Almost everything in Windows: the Registry, event logs, services, Active Directory |

> [!NOTE]
> PowerShell understands most well-known CMD commands (like `dir`, `cd`, and `ipconfig`), because it has **aliases** that map them to the original cmdlets. So `dir` in PowerShell is actually `Get-ChildItem`.

---

## Essential CMD Commands

| Command | What It Does | Linux Equivalent |
|---|---|---|
| `dir` | Lists a folder's contents | `ls` |
| `cd <folder>` | Enters a folder | `cd` |
| `cd ..` | Goes up one folder | `cd ..` |
| `type <file>` | Shows a file's content | `cat` |
| `copy <src> <dst>` | Copies a file | `cp` |
| `move <src> <dst>` | Moves a file | `mv` |
| `del <file>` | Deletes a file | `rm` |
| `mkdir <name>` | Creates a folder | `mkdir` |
| `cls` | Clears the screen | `clear` |
| `<command> /?` | Help for the command | `man` or `--help` |

### Examples

```cmd
dir C:\Users\ahmed\Downloads
```

Lists all files in the Downloads folder. `dir` is the command, and the path after it is the folder you want to see.

```cmd
dir /a /r
```

- `/a` shows **all** files, even hidden ones.
- `/r` shows the **Alternate Data Streams** hidden inside files.

---

## Investigation Commands in CMD

These are the commands you'll actually use when you open a suspicious machine:

| Command | Answers the Question |
|---|---|
| `whoami` | Which user am I running as? |
| `whoami /priv` | Which privileges does this account have? |
| `hostname` | What is the machine's name? |
| `systeminfo` | Windows version, latest updates, last boot time |
| `ipconfig /all` | IP, subnet, gateway, DNS, and MAC |
| `ipconfig /displaydns` | Domains the machine looked up recently (DNS cache) |
| `netstat -ano` | All open connections and the PID of each connection |
| `tasklist` | All running processes |
| `tasklist /svc` | Each process with the services inside it |
| `net user` | Local users on the machine |
| `net localgroup administrators` | Who the admins on the machine are |
| `schtasks /query /fo LIST /v` | All scheduled tasks in detail |

### Investigation Example: Who Is Talking to the Internet?

```cmd
netstat -ano
```

| Flag | Meaning |
|---|---|
| `-a` | Show all connections and ports in the Listening state |
| `-n` | Show IPs and ports as numbers (faster, and without DNS) |
| `-o` | Show the **PID** of the process that owns each connection |

If you find an `ESTABLISHED` connection to an unusual external IP on a port like `4444`, take its PID and look it up:

```cmd
tasklist /fi "PID eq 4312"
```

`/fi` means filter, and `"PID eq 4312"` means give me the process whose PID equals 4312.

---

## PowerShell Basics

Every command in PowerShell is called a **cmdlet** and is written in the form **Verb-Noun**:

| Verb | Meaning | Example |
|---|---|---|
| `Get` | Retrieve information | `Get-Process` |
| `Set` | Change a setting | `Set-ExecutionPolicy` |
| `New` | Create something new | `New-Item` |
| `Remove` | Delete | `Remove-Item` |
| `Start` / `Stop` | Start / stop | `Stop-Process` |

### The Most Important Cmdlets to Start With

| Cmdlet | What It Does |
|---|---|
| `Get-Help <cmdlet>` | Explains any cmdlet |
| `Get-Command` | All available cmdlets |
| `Get-ChildItem` | A folder's contents (like `dir`) |
| `Get-Content <file>` | A file's content (like `type`) |
| `Get-Process` | Running processes |
| `Get-Service` | Services and their status |
| `Get-LocalUser` | Local users |
| `Get-LocalGroupMember Administrators` | Members of the Administrators group |

> [!TIP]
> PowerShell isn't case-sensitive: `get-process` is the same as `Get-Process`. And use the **Tab** key to complete a cmdlet name or a path.

---

## The PowerShell Pipeline

PowerShell's real power is that output is **objects**, not text, so you can pass it from one cmdlet to the next with the pipe `|` and filter by properties.

```powershell
Get-Process | Where-Object { $_.CPU -gt 100 } | Sort-Object CPU -Descending | Select-Object -First 5 Name, Id, CPU
```

| Part | What It Does |
|---|---|
| `Get-Process` | Gets all processes |
| `Where-Object { $_.CPU -gt 100 }` | Keeps only those that used more than 100 seconds of CPU. `$_` means "the current item", and `-gt` means greater than |
| `Sort-Object CPU -Descending` | Sorts them from highest to lowest |
| `Select-Object -First 5 Name, Id, CPU` | Takes the first 5 and shows only the name, PID, and CPU |

```mermaid
flowchart LR
    A["Get-Process<br/>All processes"] --> B["Where-Object<br/>Filter"]
    B --> C["Sort-Object<br/>Order"]
    C --> D["Select-Object<br/>Pick columns"]
```

| Operator | Meaning |
|---|---|
| `-eq` / `-ne` | Equal / not equal |
| `-gt` / `-lt` | Greater than / less than |
| `-like` | Matches a wildcard pattern, like `"*temp*"` |

---

## Investigation Commands in PowerShell

```powershell
Get-NetTCPConnection -State Established
```

Shows open connections, along with the **OwningProcess** (the PID). This is the modern equivalent of `netstat -ano`.

```powershell
Get-Process | Where-Object { $_.Path -like "*\AppData\*" } | Select-Object Name, Id, Path
```

Looks for any process running from the `AppData` folder, a place few programs should run from.

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
```

Shows the last 20 events in the Security log (needs admin).

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Shows the programs registered in the current user's Run key, meaning the ones that run at every sign-in.

---

## Execution Policy

The **execution policy** decides whether PowerShell allows scripts (`.ps1`) to run.

| Policy | Meaning |
|---|---|
| **Restricted** | No scripts at all (the default on Windows client editions) |
| **RemoteSigned** | Local scripts run, and scripts downloaded from the internet must be signed |
| **AllSigned** | Every script must be signed |
| **Bypass** | Everything runs with no warning |

> [!WARNING]
> The execution policy **is not a security boundary**, and Microsoft itself says so. Any user can easily get around it, for example by running `powershell -ExecutionPolicy Bypass`. It exists to stop a script from running by accident, not to stop an attacker.

---

## How Attackers Abuse PowerShell

PowerShell is on every Windows machine and is trusted, so attackers use it instead of bringing their own tools. This approach is called **Living off the Land**.

The most common signs in the command line:

| Sign | Example | Why It's Suspicious |
|---|---|---|
| **Encoded Command** | `powershell -enc SQBFAFgA...` | The command is Base64-encoded so no one can read it easily |
| **Hidden Window** | `-WindowStyle Hidden` | The user doesn't see any window |
| **Bypass Policy** | `-ExecutionPolicy Bypass` | Getting around the policy |
| **Download and Execute** | `IEX (New-Object Net.WebClient).DownloadString('http://...')` | Downloads a script from the internet and runs it straight in memory |
| **No Profile** | `-NoProfile` or `-nop` | Avoids any settings or logging in the profile |

```mermaid
flowchart LR
    A["Phishing document"] --> B["Macro runs powershell.exe<br/>-nop -w hidden -enc ..."]
    B --> C["Downloads script from attacker server"]
    C --> D["Runs it in memory<br/>No file on disk"]
```

> [!IMPORTANT]
> This doesn't mean PowerShell is evil. Admins use it all day. What makes the difference is **who started it** (the parent process) and **what was in the command line**.

---

## SOC Analyst Perspective

| Threat | MITRE ATT&CK Reference |
|---|---|
| Running commands or scripts with PowerShell | T1059.001 - Command and Scripting Interpreter: PowerShell |
| Running commands with CMD | T1059.003 - Command and Scripting Interpreter: Windows Command Shell |
| Hiding commands with Base64 encoding | T1027 - Obfuscated Files or Information |

### Detection & Best Practices

- Enable **PowerShell Script Block Logging**, and watch **Event ID 4104** in the log named `Microsoft-Windows-PowerShell/Operational`. It records the script content itself, even if it was encoded.
- Enable **process creation auditing** with command-line logging, and watch **Event ID 4688**.
- Alert on `powershell.exe` when its parent is `winword.exe`, `excel.exe`, or `outlook.exe`.
- Any command line containing `-enc`, `DownloadString`, or `IEX` deserves immediate investigation.

> [!TIP]
> When you find an `-enc` command in an alert, decode the Base64 in a tool like **CyberChef** (From Base64, then Decode text as UTF-16LE, because PowerShell uses that encoding). You'll find the real command the attacker wanted to hide.

---

## Summary

- Windows has two command lines: simple **CMD** and modern **PowerShell**, which works with **objects**.
- The basic CMD commands (`dir`, `cd`, `type`, `copy`, `del`) have direct Linux equivalents.
- The most important investigation commands: `whoami`, `systeminfo`, `ipconfig /all`, `netstat -ano`, `tasklist`, `net localgroup administrators`, `schtasks`.
- PowerShell uses **cmdlets** in the form **Verb-Noun**, and the **pipeline** (`|`) with `Where-Object` and `Select-Object` lets you filter by properties.
- The **execution policy** prevents running scripts by accident, but it **isn't a security boundary** and is easy to get around.
- Attackers use PowerShell (**Living off the Land**) with encoded, hidden commands that download scripts and run them in memory.
- Detection relies on **Event ID 4104** (script block logging) and **4688** (process creation), and on watching the parent process and the command line.
