> **الهدف من الـ Section ده:**  
> هتفهم يعني إيه Cybersecurity أصلًا، وإيه الفرق بين الـ Offensive Security والـ Defensive Security، وإيه هو الـ SOC وبيشتغل إزاي، وأشهر المسارات المهنية في المجال. ده الـ Section اللي بيوضحلك إنت رايح فين قبل ما تبدأ في الشبكات والـ Linux.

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

الـ **Cybersecurity** هو حماية الأنظمة والشبكات والبيانات من أي حد بيحاول يوصلها أو يغيّرها أو يعطّلها من غير إذن.

الحماية دي مش بس برامج Antivirus، دي بتشمل:

- **الأجهزة (Devices):** الـ Laptops والـ Servers والموبايلات.
- **الشبكات (Networks):** الـ Routers والـ Switches والـ Wi-Fi.
- **البيانات (Data):** بيانات العملاء، الحسابات البنكية، الأسرار التجارية.
- **الناس (People):** الموظفين اللي ممكن يتخدعوا بإيميل Phishing.

```mermaid
flowchart LR
    CS["Cybersecurity"] --> D["Devices"]
    CS --> N["Networks"]
    CS --> DA["Data"]
    CS --> P["People"]
```

> [!NOTE]
> فكّر في الـ Cybersecurity زي أمن مبنى كبير: فيه أقفال على الأبواب (الـ Firewalls)، كاميرات (الـ Monitoring)، أمن بيراقب الكاميرات (الـ SOC)، وتدريب للسكان إنهم ما يفتحوش لأي حد غريب (الـ Security Awareness).

---

## Why Cybersecurity Matters

كل شركة دلوقتي شغلها معتمد على الكمبيوتر والإنترنت: البنوك، المستشفيات، شركات الاتصالات، حتى المحلات الصغيرة اللي بتبيع أونلاين. ولو النظام وقع أو البيانات اتسرقت، الخسارة بتبقى:

| نوع الخسارة | مثال |
|---|---|
| **مالية (Financial)** | فدية Ransomware، أو فلوس اتحولت بالاحتيال |
| **تشغيلية (Operational)** | المستشفى مش قادر يفتح ملفات المرضى، أو المصنع وقف |
| **سمعة (Reputation)** | العملاء بيفقدوا الثقة لما بياناتهم تتسرب |
| **قانونية (Legal)** | غرامات لأن الشركة ما حمتش بيانات العملاء |

> [!IMPORTANT]
> الهدف من الـ Cybersecurity مش إنك تمنع كل هجوم بنسبة 100%، ده مستحيل. الهدف إنك تصعّب الهجوم، وتكتشفه بسرعة لو حصل، وتقلل الضرر بتاعه.

---

## Offensive vs Defensive Security

المجال كله متقسم لجانبين كبار:

| | Offensive Security | Defensive Security |
|---|---|---|
| **الفكرة** | تفكّر زي المهاجم وتلاقي الثغرات قبله | تحمي الأنظمة وتكتشف الهجمات وتوقفها |
| **السؤال الأساسي** | "إزاي أقدر أخترق النظام ده؟" | "إزاي أعرف إن حد بيخترقني، وأوقفه؟" |
| **أمثلة على الشغل** | Penetration Testing، Red Teaming، Bug Bounty | SOC Analysis، Incident Response، Threat Hunting |
| **بيشتغل بإذن؟** | لازم يكون معاه تصريح مكتوب قبل أي اختبار | بيشتغل على أنظمة الشركة اللي هو مسؤول عنها |

> [!WARNING]
> أي محاولة اختراق لنظام إنت مش معاك تصريح مكتوب من صاحبه عليه هي **جريمة** في أغلب دول العالم، حتى لو نيتك "تجربة" أو "تعليم". الـ Offensive Security الشرعي دايمًا بيبدأ بعقد وتصريح.

> [!TIP]
> الكورسات دي كلها متوجهة للـ **Defensive Security (Blue Team)**: هتتعلم الهجمات عشان تعرف تكتشفها وتوقفها، مش عشان تنفذها.

---

## Red, Blue, and Purple Teams

في الشركات الكبيرة، الجانبين دول بيتسموا بألوان:

```mermaid
flowchart LR
    R["Red Team<br/>Simulates real attackers"] -->|"Attacks"| T["Organization"]
    B["Blue Team<br/>Detects and responds"] -->|"Defends"| T
    P["Purple Team<br/>Red and Blue share findings"] -.-> R
    P -.-> B
```

| Team | الدور |
|---|---|
| **Red Team** | بيحاكي مهاجم حقيقي عشان يختبر هل الدفاعات هتكتشفه ولا لأ |
| **Blue Team** | المدافعين: بيراقبوا ويكتشفوا ويردّوا على الهجمات |
| **Purple Team** | مش فريق منفصل دايمًا، هو طريقة شغل: الـ Red والـ Blue بيقعدوا مع بعض ويشاركوا اللي لقوه عشان الدفاع يتحسن |

---

## What Is a SOC?

الـ **SOC (Security Operations Center)** هو الفريق (وغالبًا المكان) اللي بيراقب أنظمة الشركة **24/7** عشان يكتشف أي نشاط مشبوه ويتعامل معاه.

الـ SOC بيجمع **Logs** من كل حتة في الشركة: الـ Firewalls، الـ Servers، أجهزة الموظفين، الإيميل. وبعدين أداة اسمها **SIEM** بتحلل الـ Logs دي وتطلّع **Alerts** لما تلاقي حاجة غريبة.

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

### مستويات الـ SOC Analysts

| Tier | الدور |
|---|---|
| **Tier 1 (Triage)** | بيستقبل الـ Alerts، يفرز الحقيقي من الـ False Positive، ويصعّد الحقيقي |
| **Tier 2 (Investigation)** | بيحقق في الـ Incidents بالتفصيل: إيه اللي حصل، إمتى، وإيه اللي اتأثر |
| **Tier 3 (Threat Hunting / IR)** | بيدور على مهاجمين ما طلعوش Alerts أصلًا، وبيقود الـ Incident Response في الحالات الكبيرة |

> [!NOTE]
> أغلب الناس بتبدأ شغلها في المجال كـ **SOC Analyst Tier 1**، وده الهدف اللي المسار ده بيجهزك ليه.

---

## A Day in the Life of a SOC Analyst

خليني أوريك Alert حقيقي شكله إيه وإزاي بيتعامل معاه:

> **Alert:** 25 محاولة Login فاشلة على حساب `ahmed.hassan` في 3 دقايق، وبعدها محاولة ناجحة.

1. **Triage:** هل ده موظف نسي الباسورد، ولا حد بيعمل **Brute Force**؟
2. **Context:** الـ IP اللي جت منه المحاولات تبع مين؟ جوه الشركة ولا من دولة تانية؟
3. **Decision:** لو الـ IP غريب والـ Login نجح في الآخر، يبقى الحساب غالبًا اتسرق.
4. **Escalate:** يتصعّد لـ Tier 2، والحساب يتقفل والباسورد يتغير.
5. **Document:** كل خطوة بتتكتب في الـ Ticket.

> [!TIP]
> عشان تقدر تعمل الخطوات دي، محتاج تفهم الـ IP Addresses والشبكات (Pre-Security)، وتفهم الهجمات (Introduction)، وتعرف تقرا الـ Logs (Essentials). كل حاجة هتذاكرها في المسار ده ليها مكان في شغلك اليومي.

---

## Common Career Paths

| المسار | بيعمل إيه | Team |
|---|---|---|
| **SOC Analyst** | مراقبة الـ Alerts والتحقيق فيها | Blue |
| **Incident Responder** | يتعامل مع الهجوم لما يحصل: يحتويه وينضّف الأنظمة | Blue |
| **Threat Hunter** | يدور على مهاجمين مستخبيين قبل ما يطلعوا Alerts | Blue |
| **Digital Forensics Analyst** | يحلل الأجهزة بعد الهجوم ويجمع الأدلة | Blue |
| **Penetration Tester** | يختبر الأنظمة بتصريح ويلاقي الثغرات | Red |
| **Security Engineer** | يبني ويظبط أدوات الحماية (Firewalls، SIEM، EDR) | Blue |
| **GRC Analyst** | السياسات والمعايير والامتثال للقوانين | Governance |

---

## Your Learning Path From Here

المواضيع اللي هتذاكرها متقسمة على 4 مراحل، كل مرحلة بتبني على اللي قبلها:

```mermaid
flowchart LR
    A["Pre-Security<br/>Networking, Linux, Windows"] --> B["Introduction<br/>Security concepts, crypto, attacks"]
    B --> C["Essentials<br/>Frameworks, identity, logs, web attacks"]
    C --> D["SEC450<br/>Blue Team and SOC operations"]
```

> [!IMPORTANT]
> ما تستعجلش على المواضيع "المثيرة" زي الهجمات قبل ما تفهم الشبكات كويس. كل Alert هتشوفه في الـ SOC فيه IP Address وPort وProtocol، ولو مش فاهمهم مش هتعرف تحكم على الـ Alert.

---

## SOC Analyst Perspective

| المفهوم | ليه يهمك كـ SOC Analyst |
|---|---|
| Offensive vs Defensive | إنت في الـ Defensive، لكن لازم تفهم المهاجم بيفكر إزاي عشان تكتشفه |
| SOC Tiers | هتبدأ غالبًا Tier 1، فلازم تتقن الـ Triage والتصعيد الصح |
| Logs و SIEM | ده مصدر شغلك الأساسي: كل تحقيق بيبدأ من Log |
| Documentation | أي خطوة مش مكتوبة في الـ Ticket كأنها ما حصلتش |

> [!TIP]
> أهم مهارة في الـ SOC مش إنك تحفظ أسماء أدوات، هي إنك تسأل الأسئلة الصح: إيه اللي حصل؟ إمتى؟ على أنهي جهاز؟ ومين؟ وهل ده طبيعي في الشركة دي؟

---

## Summary

- **Cybersecurity** هو حماية الأجهزة والشبكات والبيانات والناس من أي وصول أو تعديل أو تعطيل غير مصرح بيه.
- الخسارة من الهجمات بتبقى **مالية وتشغيلية وسمعة وقانونية**، والهدف هو تقليل الخطر واكتشاف الهجوم بسرعة.
- المجال متقسم لـ **Offensive Security** (تلاقي الثغرات بتصريح) و**Defensive Security** (تكتشف وتوقف الهجمات).
- **Red Team** بيحاكي المهاجم، **Blue Team** بيدافع، و**Purple Team** هو تعاون الاتنين.
- الـ **SOC** بيراقب الشركة 24/7 باستخدام **SIEM** بيجمع الـ Logs ويطلّع Alerts، والـ Analysts متقسمين لـ **Tier 1 و2 و3**.
- أغلب الناس بتبدأ كـ **SOC Analyst Tier 1**، والمسار ده كله (Pre-Security ← Introduction ← Essentials ← SEC450) بيجهزك للدور ده.
