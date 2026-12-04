> **الهدف من الـ Section ده:**  
> هتفهم الـ Subnet Mask بيقسم الـ IP Address لجزء Network وجزء Host إزاي، وهتتعلم تقرا الـ CIDR Notation زي `/24` و`/26`، وتحسب الـ Network Address والـ Broadcast وعدد الأجهزة في أي Subnet. وهتشوف ليه المهارة دي بتقابلك كل يوم كـ SOC Analyst في الـ Firewall Rules والـ SIEM Queries.

---

## Table of Contents

- [Overview](#overview)
- [IPv4 in Binary](#ipv4-in-binary)
- [Network Part vs Host Part](#network-part-vs-host-part)
- [The Subnet Mask](#the-subnet-mask)
- [CIDR Notation](#cidr-notation)
- [Calculating a Subnet Step by Step](#calculating-a-subnet-step-by-step)
- [Splitting a Network Into Subnets](#splitting-a-network-into-subnets)
- [Same Subnet or Through the Gateway?](#same-subnet-or-through-the-gateway)
- [CIDR Cheat Sheet](#cidr-cheat-sheet)
- [SOC Analyst Perspective](#soc-analyst-perspective)
- [Summary](#summary)

---

## Overview

كل جهاز على الشبكة واخد **IP Address** زي `192.168.1.25`، ومعاه **Subnet Mask** زي `255.255.255.0`. الـ IP لوحده مش كفاية، لأن الجهاز محتاج يعرف **حدود الشبكة بتاعته**: مين الأجهزة اللي معاه في نفس الشبكة ويكلمها مباشرة، ومين اللي برة ولازم يبعتله عن طريق الـ **Default Gateway**.

الـ **Subnetting** هو تقسيم شبكة كبيرة لشبكات أصغر اسمها **Subnets**. والـ **CIDR (Classless Inter-Domain Routing)** هو الطريقة المختصرة اللي بنكتب بيها حجم الـ Subnet، زي `192.168.1.0/24`.

> [!NOTE]
> فكّر في الـ IP Address زي عنوان بيت: `192.168.1` هي اسم الشارع (الـ Network)، و`25` هي رقم البيت (الـ Host). الـ Subnet Mask هو اللي بيقولك الشارع خلص فين ورقم البيت بدأ منين.

---

## IPv4 in Binary

الـ IPv4 Address طوله **32 bit**، متقسمين على **4 Octets**، كل Octet فيه **8 bits** وقيمته من `0` لـ `255`.

```text
192      .168      .1        .25
11000000 .10101000 .00000001 .00011001
```

كل bit في الـ Octet ليه قيمة، ومجموعهم هو رقم الـ Octet:

| Bit | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th |
|---|---|---|---|---|---|---|---|---|
| **Value** | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

مثال: `25` = `16 + 8 + 1` = `00011001`.

> [!TIP]
> مش محتاج تحوّل كل IP لـ Binary في الشغل الحقيقي. محتاج بس تفهم الفكرة عشان تعرف ليه الـ Subnets بتيجي بأحجام زي 256 و128 و64 و32، لأنها كلها قوى للرقم 2.

---

## Network Part vs Host Part

الـ 32 bit بيتقسموا لجزئين:

- **Network bits:** بتحدد الشبكة نفسها، وكل الأجهزة في نفس الـ Subnet عندها نفس الـ Network bits.
- **Host bits:** بتحدد الجهاز جوه الشبكة.

```mermaid
flowchart LR
    IP["192.168.1.25 /24"] --> N["Network part: first 24 bits<br/>192.168.1"]
    IP --> H["Host part: last 8 bits<br/>.25"]
```

كل ما الـ Network bits تزيد، الـ Host bits تقل، فالـ Subnet بيصغر وعدد الأجهزة اللي يقدر يشيلها بيقل.

---

## The Subnet Mask

الـ **Subnet Mask** هو رقم 32 bit برضه، بيبدأ بـ **1s متتالية** مكان الـ Network bits، وبعدها **0s** مكان الـ Host bits.

```text
255      .255      .255      .0
11111111 .11111111 .11111111 .00000000
|<------- 24 network bits ------>|<-host->|
```

| Subnet Mask | الـ 1s | معناه |
|---|---|---|
| `255.0.0.0` | 8 | أول Octet بس هو الـ Network |
| `255.255.0.0` | 16 | أول اتنين Octets هما الـ Network |
| `255.255.255.0` | 24 | أول تلاتة Octets هما الـ Network |
| `255.255.255.192` | 26 | تلاتة Octets + أول 2 bits من الرابع |

> [!IMPORTANT]
> الـ 1s في الـ Subnet Mask لازم تكون **متتالية من الشمال**. ماينفعش Mask زي `255.255.0.255`، ده مش Subnet Mask صالح.

---

## CIDR Notation

بدل ما نكتب الـ Subnet Mask كامل، بنكتب **عدد الـ 1s** بعد شرطة `/`. ده اسمه **CIDR Notation** أو **Prefix Length**.

| CIDR | Subnet Mask |
|---|---|
| `/8` | `255.0.0.0` |
| `/16` | `255.255.0.0` |
| `/24` | `255.255.255.0` |
| `/26` | `255.255.255.192` |
| `/32` | `255.255.255.255` |

فلما تشوف `10.20.0.0/16` معناه: أول 16 bit هما الـ Network، والـ 16 bit الباقيين للأجهزة.

### ليه اسمه Classless؟

زمان كان فيه نظام اسمه **Classful Addressing**: الـ Class A كانت دايمًا `/8`، والـ Class B دايمًا `/16`، والـ Class C دايمًا `/24`. ده كان بيضيّع عناوين كتير، لأن شركة محتاجة 500 جهاز كانت تاخد Class B كامل فيه 65,534 عنوان. الـ **CIDR** لغى الفكرة دي وخلّى أي شبكة تاخد أي Prefix يناسب حجمها بالظبط.

---

## Calculating a Subnet Step by Step

خد المثال ده: **`192.168.1.100/26`**. عايزين نعرف الـ Network Address والـ Broadcast والـ Range بتاع الأجهزة.

**الخطوة 1: كام Host bit؟**  
`32 - 26 = 6` Host bits.

**الخطوة 2: حجم الـ Subnet**  
`2^6 = 64` عنوان في الـ Subnet.

**الخطوة 3: الـ Subnets بتبدأ فين؟**  
بما إن الحجم 64، الـ Subnets في آخر Octet بتبدأ عند: `0`، `64`، `128`، `192`.

**الخطوة 4: الـ IP بتاعنا في أنهي واحدة؟**  
`100` بين `64` و`127`، يبقى الـ Subnet هي `192.168.1.64`.

**الخطوة 5: النتيجة**

| البند | القيمة | التوضيح |
|---|---|---|
| **Network Address** | `192.168.1.64` | أول عنوان، بيمثل الشبكة نفسها ومش بيتدّى لجهاز |
| **First Usable Host** | `192.168.1.65` | أول عنوان ينفع يتدّى لجهاز |
| **Last Usable Host** | `192.168.1.126` | آخر عنوان ينفع يتدّى لجهاز |
| **Broadcast Address** | `192.168.1.127` | آخر عنوان، أي حاجة تتبعت له بتوصل لكل الأجهزة في الـ Subnet |
| **Usable Hosts** | `62` | `64 - 2` (بنطرح الـ Network والـ Broadcast) |

### نفس الحسبة بالـ Binary

الجهاز نفسه بيحسبها بعملية اسمها **AND** بين الـ IP والـ Mask (الـ bit بيطلع 1 بس لو الاتنين 1):

```text
IP   (last octet)  100 = 01100100
Mask (last octet)  192 = 11000000
AND                       01000000 = 64  -> Network: 192.168.1.64
```

> [!TIP]
> القاعدة اللي هتستخدمها طول عمرك: **عدد الأجهزة = 2^(Host bits) - 2**. الـ 2 اللي بنطرحهم هما الـ Network Address والـ Broadcast Address.

---

## Splitting a Network Into Subnets

شركة عندها `192.168.1.0/24` (254 جهاز)، وعايزة تقسمها لـ 4 أقسام منفصلة: HR وFinance وIT وGuests.

عشان نقسم لـ 4 محتاجين **2 bits** زيادة (`2^2 = 4`)، فالـ Prefix بيبقى `/26`:

| Subnet | Network | Usable Range | Broadcast | القسم |
|---|---|---|---|---|
| 1 | `192.168.1.0/26` | `.1` – `.62` | `.63` | HR |
| 2 | `192.168.1.64/26` | `.65` – `.126` | `.127` | Finance |
| 3 | `192.168.1.128/26` | `.129` – `.190` | `.191` | IT |
| 4 | `192.168.1.192/26` | `.193` – `.254` | `.255` | Guests |

```mermaid
flowchart TB
    BIG["192.168.1.0/24<br/>254 hosts"] --> S1["192.168.1.0/26<br/>HR"]
    BIG --> S2["192.168.1.64/26<br/>Finance"]
    BIG --> S3["192.168.1.128/26<br/>IT"]
    BIG --> S4["192.168.1.192/26<br/>Guests"]
```

> [!NOTE]
> التقسيم ده هو الأساس اللي بتتبني عليه الـ **Network Segmentation** والـ **VLANs** اللي هتدرسهم في الـ Introduction: كل قسم في Subnet لوحده، والـ Firewall يتحكم مين يكلم مين.

---

## Same Subnet or Through the Gateway?

قبل ما أي جهاز يبعت Packet، بيسأل سؤال واحد: **الجهاز اللي عايز أكلمه في نفس الـ Subnet بتاعي؟**

```mermaid
flowchart TD
    A["Host wants to send to a destination IP"] --> B{"Destination in my subnet?<br/>Compare network parts"}
    B -->|"Yes"| C["Send directly<br/>ARP for the destination MAC"]
    B -->|"No"| D["Send to the Default Gateway<br/>ARP for the gateway MAC"]
```

مثال: جهاز `192.168.1.100/26`:

- عايز يكلم `192.168.1.90` ← في نفس الـ Subnet (`.64` – `.127`) ← بيبعت مباشرة.
- عايز يكلم `192.168.1.150` ← في Subnet تانية (`.128`) ← بيبعت للـ Gateway.

> [!WARNING]
> لو الـ Subnet Mask متظبط غلط على جهاز، الجهاز هيفتكر أجهزة برة الشبكة إنها جوه (أو العكس)، والاتصال هيفشل بشكل غريب. ده من أشهر أسباب مشاكل الشبكات.

---

## CIDR Cheat Sheet

| CIDR | Subnet Mask | Total Addresses | Usable Hosts |
|---|---|---|---|
| `/8` | `255.0.0.0` | 16,777,216 | 16,777,214 |
| `/16` | `255.255.0.0` | 65,536 | 65,534 |
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 8 | 6 |
| `/30` | `255.255.255.252` | 4 | 2 |
| `/32` | `255.255.255.255` | 1 | جهاز واحد بالظبط |

> [!TIP]
> الـ `/32` معناه IP واحد بس. هتشوفه كتير في الـ Firewall Rules والـ Blocklists لما الـ Rule تكون على جهاز واحد محدد.

---

## SOC Analyst Perspective

الـ CIDR هتقابله في كل حتة في شغل الـ SOC:

| المكان | مثال | محتاج تفهم إيه |
|---|---|---|
| **Firewall Rules** | `deny tcp 0.0.0.0/0 -> 10.10.5.0/24 port 3389` | `0.0.0.0/0` يعني أي IP في العالم |
| **SIEM Queries** | `src_ip IN 10.0.0.0/8` | إنت بتدور على كل الـ IPs الداخلية |
| **Private Ranges** | `10.0.0.0/8`، `172.16.0.0/12`، `192.168.0.0/16` | أي IP في الـ Ranges دي داخلي (RFC 1918) |
| **Threat Intel / Blocklists** | `203.0.113.0/24` | الـ Block ده بيغطي 256 عنوان، مش واحد بس |
| **Scope of a Scan** | `nmap 192.168.1.0/24` | الـ Scan بيغطي 256 عنوان |

> [!IMPORTANT]
> لما تشوف Alert فيه Source IP، أول سؤال: **ده IP داخلي ولا خارجي؟** لو في `10.0.0.0/8` أو `172.16.0.0/12` أو `192.168.0.0/16` يبقى داخلي، وده بيغير التحقيق كله. اتصال من جهاز داخلي لـ IP خارجي غريب على Port غير معتاد ممكن يكون **C2 Traffic**.

> [!TIP]
> لما تحقق في **Lateral Movement**، الـ Subnets بتفرق جدًا: جهاز في Subnet الـ Guests (`192.168.1.192/26`) بيحاول يوصل لسيرفر في Subnet الـ Finance (`192.168.1.64/26`) ده اتصال مايفروضش يحصل أصلًا.

---

## Summary

- الـ **IPv4 Address** طوله 32 bit متقسمين على 4 Octets، وكل Octet من 0 لـ 255.
- الـ IP بيتقسم لـ **Network part** و**Host part**، والـ **Subnet Mask** هو اللي بيحدد الحد بينهم (1s للشبكة و0s للأجهزة).
- الـ **CIDR Notation** (`/24`، `/26`) هي عدد الـ Network bits، وهي الطريقة المختصرة لكتابة الـ Subnet Mask.
- حجم الـ Subnet = `2^(Host bits)`، وعدد الأجهزة = `2^(Host bits) - 2` لأن أول عنوان هو الـ **Network Address** وآخر عنوان هو الـ **Broadcast**.
- الجهاز بيحدد يبعت مباشرة ولا للـ **Default Gateway** بمقارنة الـ Network part بتاعه بالـ Network part بتاع الجهاز التاني.
- كـ SOC Analyst، الـ CIDR بيقابلك في الـ Firewall Rules والـ SIEM Queries والـ Blocklists، والـ Private Ranges (`10.0.0.0/8`، `172.16.0.0/12`، `192.168.0.0/16`) بتقولك فورًا الـ IP داخلي ولا خارجي.
