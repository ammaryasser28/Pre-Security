# Pre-Security — Networking, Linux & Windows Fundamentals

[![Read online](https://img.shields.io/badge/Read%20online-Blue%20Team%20Notes-2747c9?logo=bookstack&logoColor=white)](https://ammaryasser28.github.io/?t=pre-security) ![Networking](https://img.shields.io/badge/Networking-informational) ![Linux](https://img.shields.io/badge/Linux-informational) ![Windows](https://img.shields.io/badge/Windows-informational)

Foundational notes covering what you need before starting a cybersecurity path: how the field and the SOC work, networking from the OSI model to subnetting, and the Linux and Windows fundamentals every analyst uses.

📖 **Read it online:** every note in this repo is on [Blue Team Notes](https://ammaryasser28.github.io/?t=pre-security), with interactive diagrams, search across all four courses, and progress tracking.

> 🌐 **Language:** the notes are written in Arabic (Egyptian dialect), with every technical term and command kept in English. Each note also has a full English version: switch to **EN** at the top of [the site](https://ammaryasser28.github.io/?t=pre-security&lang=en).

## Learning Path

The notes are organized like a learning path: each **module** is a folder, and its **rooms** (notes) are numbered in the order to study them, from the easiest to the hardest. Every module builds on the ones before it.

> **This is the first course in the path.** After it: [Introduction to Cybersecurity](https://github.com/ammaryasser28/Introduction-To-Cyber-Security)

| # | Module | What you learn | Rooms |
|---|---|---|---|
| 01 | Introduction to Cyber Security | The big picture first: what cybersecurity is, offensive vs defensive work, and how a SOC operates | 1 |
| 02 | Network Fundamentals | What a network is, its types and topologies, and the devices that build it | 4 |
| 03 | The OSI Model — Lower Layers | The OSI model from the cable up to IP: physical, data link (LLC, MAC) and network layers | 6 |
| 04 | The OSI Model — Transport & Upper Layers | Ports, TCP and UDP, then the session, presentation and application layers | 9 |
| 05 | TCP-IP & the Packet Journey | The TCP-IP model in practice: encapsulation, IP addressing, subnetting, ARP and the journey of one packet | 6 |
| 06 | Network Protocols & Services | The protocols an analyst sees every day: DHCP, DNS, HTTP/HTTPS, FTP/SFTP, management and remote access | 6 |
| 07 | Linux Fundamentals | Working in Linux from the terminal: the file hierarchy, navigation, permissions and users | 7 |
| 08 | Windows Fundamentals | Windows from the inside: NTFS, users and UAC, services, the registry, persistence locations, CMD and PowerShell | 3 |

## Contents (42 notes)

### Module 01 — Introduction to Cyber Security

1. [What Is Cybersecurity — Careers, Red vs Blue & the SOC](01%20-%20Introduction%20to%20Cyber%20Security/01%20-%20What%20Is%20Cybersecurity%20%E2%80%94%20Careers%2C%20Red%20vs%20Blue%20%26%20the%20SOC.md)

### Module 02 — Network Fundamentals

1. [Types of Networks — Based on Area Covered](02%20-%20Network%20Fundamentals/01%20-%20Types%20of%20Networks%20%E2%80%94%20Based%20on%20Area%20Covered.md)
2. [Types of Networks — Based on Architecture](02%20-%20Network%20Fundamentals/02%20-%20Types%20of%20Networks%20%E2%80%94%20Based%20on%20Architecture.md)
3. [Network Topology](02%20-%20Network%20Fundamentals/03%20-%20Network%20Topology.md)
4. [Network Devices](02%20-%20Network%20Fundamentals/04%20-%20Network%20Devices.md)

### Module 03 — The OSI Model — Lower Layers

1. [OSI Model — Overview](03%20-%20The%20OSI%20Model%20%E2%80%94%20Lower%20Layers/01%20-%20OSI%20Model%20%E2%80%94%20Overview.md)
2. [Physical Layer](03%20-%20The%20OSI%20Model%20%E2%80%94%20Lower%20Layers/02%20-%20Physical%20Layer.md)
3. [Data Link Layer](03%20-%20The%20OSI%20Model%20%E2%80%94%20Lower%20Layers/03%20-%20Data%20Link%20Layer.md)
4. [Logical Link Control](03%20-%20The%20OSI%20Model%20%E2%80%94%20Lower%20Layers/04%20-%20Logical%20Link%20Control.md)
5. [MAC Address](03%20-%20The%20OSI%20Model%20%E2%80%94%20Lower%20Layers/05%20-%20MAC%20Address.md)
6. [Network Layer](03%20-%20The%20OSI%20Model%20%E2%80%94%20Lower%20Layers/06%20-%20Network%20Layer.md)

### Module 04 — The OSI Model — Transport & Upper Layers

1. [Transport Layer](04%20-%20The%20OSI%20Model%20%E2%80%94%20Transport%20%26%20Upper%20Layers/01%20-%20Transport%20Layer.md)
2. [Port Numbers](04%20-%20The%20OSI%20Model%20%E2%80%94%20Transport%20%26%20Upper%20Layers/02%20-%20Port%20Numbers.md)
3. [TCP](04%20-%20The%20OSI%20Model%20%E2%80%94%20Transport%20%26%20Upper%20Layers/03%20-%20TCP.md)
4. [UDP](04%20-%20The%20OSI%20Model%20%E2%80%94%20Transport%20%26%20Upper%20Layers/04%20-%20UDP.md)
5. [TCP vs UDP](04%20-%20The%20OSI%20Model%20%E2%80%94%20Transport%20%26%20Upper%20Layers/05%20-%20TCP%20vs%20UDP.md)
6. [Session Layer](04%20-%20The%20OSI%20Model%20%E2%80%94%20Transport%20%26%20Upper%20Layers/06%20-%20Session%20Layer.md)
7. [Transmission Modes](04%20-%20The%20OSI%20Model%20%E2%80%94%20Transport%20%26%20Upper%20Layers/07%20-%20Transmission%20Modes.md)
8. [Presentation Layer](04%20-%20The%20OSI%20Model%20%E2%80%94%20Transport%20%26%20Upper%20Layers/08%20-%20Presentation%20Layer.md)
9. [Application Layer](04%20-%20The%20OSI%20Model%20%E2%80%94%20Transport%20%26%20Upper%20Layers/09%20-%20Application%20Layer.md)

### Module 05 — TCP-IP & the Packet Journey

1. [TCP-IP Model](05%20-%20TCP-IP%20%26%20the%20Packet%20Journey/01%20-%20TCP-IP%20Model.md)
2. [Data Transmission & Encapsulation](05%20-%20TCP-IP%20%26%20the%20Packet%20Journey/02%20-%20Data%20Transmission%20%26%20Encapsulation.md)
3. [IP Addressing & Routing](05%20-%20TCP-IP%20%26%20the%20Packet%20Journey/03%20-%20IP%20Addressing%20%26%20Routing.md)
4. [Subnetting & CIDR](05%20-%20TCP-IP%20%26%20the%20Packet%20Journey/04%20-%20Subnetting%20%26%20CIDR.md)
5. [LAN, WAN, Routers, Switches & ARP](05%20-%20TCP-IP%20%26%20the%20Packet%20Journey/05%20-%20LAN%2C%20WAN%2C%20Routers%2C%20Switches%20%26%20ARP.md)
6. [Diagnostic Tools — Ping & Traceroute](05%20-%20TCP-IP%20%26%20the%20Packet%20Journey/06%20-%20Diagnostic%20Tools%20%E2%80%94%20Ping%20%26%20Traceroute.md)

### Module 06 — Network Protocols & Services

1. [DHCP](06%20-%20Network%20Protocols%20%26%20Services/01%20-%20DHCP.md)
2. [DNS](06%20-%20Network%20Protocols%20%26%20Services/02%20-%20DNS.md)
3. [HTTP & HTTPS](06%20-%20Network%20Protocols%20%26%20Services/03%20-%20HTTP%20%26%20HTTPS.md)
4. [FTP & SFTP](06%20-%20Network%20Protocols%20%26%20Services/04%20-%20FTP%20%26%20SFTP.md)
5. [Management Protocols — ICMP, SNMP, POP3, IMAP, Telnet & SSH](06%20-%20Network%20Protocols%20%26%20Services/05%20-%20Management%20Protocols%20%E2%80%94%20ICMP%2C%20SNMP%2C%20POP3%2C%20IMAP%2C%20Telnet%20%26%20SSH.md)
6. [Remote Access — VPN, RDP & SSH](06%20-%20Network%20Protocols%20%26%20Services/06%20-%20Remote%20Access%20%E2%80%94%20VPN%2C%20RDP%20%26%20SSH.md)

### Module 07 — Linux Fundamentals

1. [Linux Overview](07%20-%20Linux%20Fundamentals/01%20-%20Linux%20Overview.md)
2. [Linux File Hierarchy Structure](07%20-%20Linux%20Fundamentals/02%20-%20Linux%20File%20Hierarchy%20Structure.md)
3. [File System Navigation](07%20-%20Linux%20Fundamentals/03%20-%20File%20System%20Navigation.md)
4. [File Permissions](07%20-%20Linux%20Fundamentals/04%20-%20File%20Permissions.md)
5. [useradd Command](07%20-%20Linux%20Fundamentals/05%20-%20useradd%20Command.md)
6. [userdel Command](07%20-%20Linux%20Fundamentals/06%20-%20userdel%20Command.md)
7. [Switch Users (su)](07%20-%20Linux%20Fundamentals/07%20-%20Switch%20Users%20%28su%29.md)

### Module 08 — Windows Fundamentals

1. [Windows Fundamentals 1 — Desktop, NTFS File System & User Accounts](08%20-%20Windows%20Fundamentals/01%20-%20Windows%20Fundamentals%201%20%E2%80%94%20Desktop%2C%20NTFS%20File%20System%20%26%20User%20Accounts.md)
2. [Windows Fundamentals 2 — Settings, Services, Task Manager & Registry](08%20-%20Windows%20Fundamentals/02%20-%20Windows%20Fundamentals%202%20%E2%80%94%20Settings%2C%20Services%2C%20Task%20Manager%20%26%20Registry.md)
3. [Windows Fundamentals 3 — Command Line, CMD & PowerShell Basics](08%20-%20Windows%20Fundamentals/03%20-%20Windows%20Fundamentals%203%20%E2%80%94%20Command%20Line%2C%20CMD%20%26%20PowerShell%20Basics.md)

---

**Author:** Bn Yasser — Cybersecurity Instructor  
[LinkedIn](https://www.linkedin.com/in/bn-yasser/) · [GitHub](https://github.com/ammaryasser28)

⭐ If these notes help you, consider giving the repo a star.
