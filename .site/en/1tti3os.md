> **Goal of this section:**  
> You'll understand what cybersecurity actually is, the difference between offensive and defensive security, what a SOC is and how it works, and the most common career paths in the field. This is the section that shows you where you're heading before you start on networking and Linux.

---

## Table of Contents

- [What Is Cybersecurity?](#what-is-cybersecurity)
- [Why Cybersecurity Matters](#why-cybersecurity-matters)
- [Offensive vs Defensive Security](#offensive-vs-defensive-security)
- [Red, Blue, and Purple Teams](#red-blue-and-purple-teams)
- [What Is a SOC?](#what-is-a-soc)
- [A Day in the Life of a SOC Analyst](#a-day-in-the-life-of-a-soc-analyst)
- [Common Career Paths](#common-career-paths)
- [Your Learning Path From Here](#your-learning-path-from-here)
- [SOC Analyst Perspective](#soc-analyst-perspective)
- [Summary](#summary)

---

## What Is Cybersecurity?

**Cybersecurity** is protecting systems, networks, and data from anyone trying to access, change, or disrupt them without permission.

That protection isn't just antivirus software. It covers:

- **Devices:** laptops, servers, and phones.
- **Networks:** routers, switches, and Wi-Fi.
- **Data:** customer data, bank accounts, trade secrets.
- **People:** employees who could be tricked by a phishing email.

```mermaid
flowchart LR
    CS["Cybersecurity"] --> D["Devices"]
    CS --> N["Networks"]
    CS --> DA["Data"]
    CS --> P["People"]
```

> [!NOTE]
> Think of cybersecurity like the security of a large building: there are locks on the doors (the firewalls), cameras (monitoring), guards watching the cameras (the SOC), and training for the residents not to open the door to strangers (security awareness).

---

## Why Cybersecurity Matters

Every company now runs on computers and the internet: banks, hospitals, telecom companies, even small shops that sell online. If the systems go down or the data is stolen, the loss is:

| Type of Loss | Example |
|---|---|
| **Financial** | A ransomware payment, or money transferred through fraud |
| **Operational** | A hospital can't open patient records, or a factory stops |
| **Reputation** | Customers lose trust when their data leaks |
| **Legal** | Fines because the company didn't protect customer data |

> [!IMPORTANT]
> The goal of cybersecurity isn't to stop every attack 100%; that's impossible. The goal is to make attacks harder, detect them quickly if they happen, and reduce the damage they cause.

---

## Offensive vs Defensive Security

The whole field is split into two big sides:

| | Offensive Security | Defensive Security |
|---|---|---|
| **The idea** | Think like the attacker and find the weaknesses before they do | Protect systems, detect attacks, and stop them |
| **The core question** | "How can I break into this system?" | "How do I know someone is breaking in, and how do I stop them?" |
| **Examples of the work** | Penetration Testing, Red Teaming, Bug Bounty | SOC Analysis, Incident Response, Threat Hunting |
| **Works with permission?** | Must have written authorization before any test | Works on the company systems they're responsible for |

> [!WARNING]
> Any attempt to break into a system you don't have written permission from its owner to test is a **crime** in most countries, even if your intention is to "try" or "learn". Legitimate offensive security always starts with a contract and authorization.

> [!TIP]
> These courses are all aimed at **Defensive Security (Blue Team)**: you'll learn attacks so you can detect and stop them, not to carry them out.

---

## Red, Blue, and Purple Teams

In large companies, these two sides are named by colours:

```mermaid
flowchart LR
    R["Red Team<br/>Simulates real attackers"] -->|"Attacks"| T["Organization"]
    B["Blue Team<br/>Detects and responds"] -->|"Defends"| T
    P["Purple Team<br/>Red and Blue share findings"] -.-> R
    P -.-> B
```

| Team | Role |
|---|---|
| **Red Team** | Simulates a real attacker to test whether the defenses will detect them |
| **Blue Team** | The defenders: they monitor, detect, and respond to attacks |
| **Purple Team** | Not always a separate team, it's a way of working: Red and Blue sit together and share what they found so the defense improves |

---

## What Is a SOC?

A **SOC (Security Operations Center)** is the team (and often the place) that monitors a company's systems **24/7** to detect any suspicious activity and deal with it.

The SOC collects **logs** from everywhere in the company: firewalls, servers, employee machines, email. Then a tool called a **SIEM** analyzes those logs and raises **alerts** when it finds something unusual.

```mermaid
flowchart LR
    S1["Firewalls"] --> SIEM["SIEM<br/>Collects and correlates logs"]
    S2["Servers"] --> SIEM
    S3["Endpoints"] --> SIEM
    S4["Email"] --> SIEM
    SIEM --> A["Alerts"]
    A --> T1["Tier 1 Analyst<br/>Triage"]
    T1 -->|"Real incident"| T2["Tier 2 Analyst<br/>Investigation"]
    T2 -->|"Complex case"| T3["Tier 3<br/>Threat Hunting and IR"]
```

### SOC Analyst Tiers

| Tier | Role |
|---|---|
| **Tier 1 (Triage)** | Receives the alerts, separates real ones from false positives, and escalates the real ones |
| **Tier 2 (Investigation)** | Investigates incidents in detail: what happened, when, and what was affected |
| **Tier 3 (Threat Hunting / IR)** | Hunts for attackers who never triggered an alert, and leads incident response in major cases |

> [!NOTE]
> Most people start their career in the field as a **SOC Analyst Tier 1**, and that's the goal this path prepares you for.

---

## A Day in the Life of a SOC Analyst

Let me show you what a real alert looks like and how it's handled:

> **Alert:** 25 failed login attempts on the account `ahmed.hassan` in 3 minutes, followed by a successful one.

1. **Triage:** is this an employee who forgot their password, or someone running a **brute force**?
2. **Context:** whose IP did the attempts come from? Inside the company, or from another country?
3. **Decision:** if the IP is unusual and the login succeeded in the end, the account was most likely stolen.
4. **Escalate:** it's escalated to Tier 2, the account is locked, and the password is changed.
5. **Document:** every step is written in the ticket.

> [!TIP]
> To do these steps, you need to understand IP addresses and networks (Pre-Security), understand the attacks (Introduction), and know how to read logs (Essentials). Everything you study on this path has a place in your daily work.

---

## Common Career Paths

| Path | What They Do | Team |
|---|---|---|
| **SOC Analyst** | Monitors alerts and investigates them | Blue |
| **Incident Responder** | Handles the attack when it happens: contains it and cleans the systems | Blue |
| **Threat Hunter** | Searches for hidden attackers before they trigger alerts | Blue |
| **Digital Forensics Analyst** | Analyzes devices after an attack and collects evidence | Blue |
| **Penetration Tester** | Tests systems with authorization and finds the weaknesses | Red |
| **Security Engineer** | Builds and configures protection tools (firewalls, SIEM, EDR) | Blue |
| **GRC Analyst** | Policies, standards, and compliance with regulations | Governance |

---

## Your Learning Path From Here

The topics you'll study are split into 4 stages, and each stage builds on the one before it:

```mermaid
flowchart LR
    A["Pre-Security<br/>Networking, Linux, Windows"] --> B["Introduction<br/>Security concepts, crypto, attacks"]
    B --> C["Essentials<br/>Frameworks, identity, logs, web attacks"]
    C --> D["SEC450<br/>Blue Team and SOC operations"]
```

> [!IMPORTANT]
> Don't rush into the "exciting" topics like attacks before you understand networking well. Every alert you'll see in the SOC has an IP address, a port, and a protocol, and if you don't understand them you won't be able to judge the alert.

---

## SOC Analyst Perspective

| Concept | Why It Matters to You as a SOC Analyst |
|---|---|
| Offensive vs Defensive | You're on the defensive side, but you need to understand how the attacker thinks in order to detect them |
| SOC Tiers | You'll most likely start at Tier 1, so you need to master triage and correct escalation |
| Logs and SIEM | This is your main source of work: every investigation starts from a log |
| Documentation | Any step that isn't written in the ticket might as well not have happened |

> [!TIP]
> The most important skill in the SOC isn't memorizing tool names, it's asking the right questions: what happened? When? On which machine? Who? And is this normal for this company?

---

## Summary

- **Cybersecurity** is protecting devices, networks, data, and people from any unauthorized access, modification, or disruption.
- The loss from attacks is **financial, operational, reputational, and legal**, and the goal is to reduce risk and detect attacks quickly.
- The field is split into **Offensive Security** (finding weaknesses with authorization) and **Defensive Security** (detecting and stopping attacks).
- The **Red Team** simulates the attacker, the **Blue Team** defends, and the **Purple Team** is the two working together.
- The **SOC** monitors the company 24/7 using a **SIEM** that collects logs and raises alerts, and the analysts are split into **Tier 1, 2, and 3**.
- Most people start as a **SOC Analyst Tier 1**, and this whole path (Pre-Security → Introduction → Essentials → SEC450) prepares you for that role.
