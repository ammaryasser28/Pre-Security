> **الهدف من الـ Section ده:**  
> هتتعرف على Windows من جوه: إصداراته، الـ File System بتاعه (NTFS) وأهم الفولدرات فيه، والـ Permissions، وأنواع الـ User Accounts والـ UAC. ده الأساس اللي محتاجه قبل الـ Active Directory والـ Windows Logs، لأن أغلب الأجهزة اللي هتحقق فيها كـ SOC Analyst شغالة Windows.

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

**Windows** هو نظام التشغيل اللي شغال على أغلب أجهزة الموظفين في الشركات حوالين العالم، وكمان على جزء كبير من الـ Servers (Windows Server). وعشان كده أغلب الهجمات اللي هتشوفها في الـ SOC، زي الـ Phishing والـ Ransomware والـ Credential Theft، بتستهدف أجهزة Windows.

في الـ Linux Fundamentals اتعلمت تتعامل مع النظام من الـ Terminal. هنا هتشوف نفس الأفكار في Windows: فين الملفات، مين المستخدمين، ومين له صلاحية على إيه.

> [!NOTE]
> لو Linux زي ورشة مفتوحة كل أدواتها قدامك في الـ Terminal، فـ Windows زي عربية حديثة: معظم الحاجات ليها زرار في الواجهة، لكن تحت الكبوت فيه نفس الميكانيكا، وكمحلل لازم تعرف تفتح الكبوت.

---

## Windows Editions

| Edition | بيستخدم فين | ملاحظات أمنية |
|---|---|---|
| **Windows Home** | الأجهزة الشخصية | مايقدرش ينضم لـ Domain، ومافيهوش Group Policy Editor |
| **Windows Pro** | الشركات الصغيرة والمتوسطة | بيدعم الـ Domain Join والـ BitLocker والـ Group Policy |
| **Windows Enterprise** | الشركات الكبيرة | فيه مزايا أمنية إضافية وإدارة مركزية أقوى |
| **Windows Server** | السيرفرات | بيشغّل أدوار زي Active Directory وDNS وDHCP وFile Server |

> [!IMPORTANT]
> لما تحقق في Alert، أول حاجة تعرفها هي **الجهاز ده Workstation ولا Server**. Login غريب على Laptop موظف مختلف تمامًا عن Login غريب على **Domain Controller**.

---

## The Desktop and File Explorer

الواجهة الأساسية في Windows:

| العنصر | وظيفته |
|---|---|
| **Desktop** | الشاشة الرئيسية، وأي ملف عليها موجود فعليًا في `C:\Users\<username>\Desktop` |
| **Start Menu** | فتح البرامج والإعدادات والبحث |
| **Taskbar** | البرامج المفتوحة والـ Notifications |
| **File Explorer** | التنقل بين الملفات والفولدرات (اختصاره `Win + E`) |

> [!TIP]
> Windows بيخفي حاجات كتير بشكل افتراضي. من File Explorer ← **View** ← فعّل **File name extensions** و**Hidden items**. من غير الـ Extensions، ملف اسمه `invoice.pdf.exe` هيبان للمستخدم `invoice.pdf`، ودي حيلة Phishing قديمة لسه شغالة.

---

## The NTFS File System

الـ **File System** هو الطريقة اللي نظام التشغيل بينظّم بيها الملفات على الـ Disk. Windows الحديث بيستخدم **NTFS (New Technology File System)**.

| Feature | NTFS | FAT32 |
|---|---|---|
| **أقصى حجم لملف واحد** | ضخم جدًا (عمليًا مفيش حد) | 4 GB |
| **Permissions** | أيوه، لكل ملف وفولدر | لأ |
| **Journaling** | أيوه، بيسجل التغييرات فبيقدر يرجع لو الجهاز فصل فجأة | لأ |
| **Encryption** | بيدعم EFS والـ BitLocker | لأ |
| **Alternate Data Streams** | أيوه | لأ |
| **بيستخدم فين** | الـ System Drive لأي Windows حديث | الـ USB Flash القديمة |

### Drive Letters

Windows بيدّي كل Disk أو Partition حرف:

- `C:\` هو الـ **System Drive** اللي متثبت عليه Windows.
- `D:\` و`E:\` لأي Disks أو Partitions تانية أو USB.

> [!NOTE]
> في Linux كل حاجة تحت `/` (Root). في Windows كل Drive ليه Root خاص بيه، والـ Path بيستخدم **Backslash** `\` مش `/`: يعني `C:\Users\ahmed\Documents`.

---

## Important Windows Folders

| Folder | فيه إيه |
|---|---|
| `C:\Windows` | ملفات نظام التشغيل نفسه |
| `C:\Windows\System32` | أهم برامج وملفات النظام (`cmd.exe`، `powershell.exe`، الـ Drivers) |
| `C:\Program Files` | البرامج الـ 64-bit المتثبتة |
| `C:\Program Files (x86)` | البرامج الـ 32-bit المتثبتة على Windows 64-bit |
| `C:\Users\<username>` | الـ Profile بتاع كل مستخدم: Desktop وDocuments وDownloads |
| `C:\Users\<username>\AppData` | إعدادات وبيانات البرامج للمستخدم ده (فولدر مخفي) |
| `C:\ProgramData` | بيانات البرامج المشتركة لكل المستخدمين (مخفي) |
| `C:\Windows\Temp` و`%TEMP%` | ملفات مؤقتة |

جوه `AppData` فيه 3 فولدرات:

| Subfolder | الاستخدام |
|---|---|
| **Roaming** | إعدادات بتنتقل مع المستخدم لو سجّل دخول على جهاز تاني في الـ Domain |
| **Local** | بيانات خاصة بالجهاز ده بس (Cache، ملفات مؤقتة) |
| **LocalLow** | زي Local لكن للبرامج اللي شغالة بصلاحيات منخفضة |

> [!WARNING]
> الـ Malware بيحب جدًا فولدرات زي `AppData` و`Temp` و`ProgramData`، لأن المستخدم العادي عنده صلاحية كتابة فيها من غير Admin، وأغلب الناس مابتبصش فيها. ملف `.exe` شغال من `C:\Users\<user>\AppData\Local\Temp` هو علامة تستاهل تحقيق.

---

## NTFS Permissions

في Linux عندك `r` و`w` و`x`. في NTFS الـ Permissions أكتر تفصيلًا، وبتتشاف من: كليك يمين على الملف ← **Properties** ← **Security**.

| Permission | يقدر يعمل إيه |
|---|---|
| **Full Control** | كل حاجة، بما فيها تغيير الـ Permissions نفسها وتغيير المالك |
| **Modify** | يقرا ويكتب ويمسح |
| **Read & Execute** | يقرا ويشغّل البرامج |
| **List Folder Contents** | يشوف محتويات الفولدر |
| **Read** | يفتح الملف ويقراه بس |
| **Write** | يكتب ويضيف ملفات |

### Inheritance

أي ملف أو فولدر جديد بيورث الـ Permissions من الفولدر اللي فوقه بشكل افتراضي. وده بيسهّل الإدارة، لكنه برضه ممكن يدّي صلاحيات أكتر من اللازم لو الفولدر الأب متظبط غلط.

> [!IMPORTANT]
> زي ما الـ Linux فيه مبدأ Least Privilege في الـ Permissions، هنا نفس الفكرة: فولدر فيه بيانات الـ HR لازم يكون **Read** بس لمعظم الناس، و**Modify** لفريق الـ HR بس. لو `Everyone` عنده **Full Control** على فولدر حساس، ده Misconfiguration خطير.

---

## Alternate Data Streams (ADS)

ميزة في NTFS بتخلّي الملف الواحد يكون فيه أكتر من **Stream** من البيانات. الـ Stream الأساسي هو المحتوى اللي بتشوفه، لكن ممكن يكون فيه Streams تانية مستخبية.

مثال حقيقي ومفيد: لما تنزّل ملف من الإنترنت، Windows بيضيف عليه Stream اسمه `Zone.Identifier` بيقول إن الملف جاي من الإنترنت، وعشان كده بيطلعلك تحذير قبل ما تشغّله. الميزة دي اسمها **Mark of the Web (MotW)**.

```text
report.docx                    <- The content you see
report.docx:Zone.Identifier    <- Hidden stream: ZoneId=3 (Internet)
```

> [!WARNING]
> المهاجمين ممكن يخبّوا Payload كامل جوه ADS لملف عادي، والملف هيفضل حجمه الظاهر زي ما هو في File Explorer. أمر `dir /r` في الـ CMD بيكشف الـ Streams المستخبية.

---

## User Accounts

### أنواع الـ Accounts

| Account Type | الصلاحيات |
|---|---|
| **Standard User** | يستخدم البرامج ويعدّل ملفاته، لكن مايقدرش يثبّت برامج للنظام أو يغيّر إعدادات حساسة |
| **Administrator** | تحكم كامل في الجهاز: تثبيت برامج، إنشاء مستخدمين، تغيير أي إعداد |

### Built-in Accounts مهمة

| Account | الوصف |
|---|---|
| **Administrator** | الـ Admin الأصلي، متعطّل افتراضيًا في Windows الحديث |
| **Guest** | حساب ضيف بصلاحيات قليلة جدًا، متعطّل افتراضيًا |
| **SYSTEM** | مش حساب بيسجّل بيه بني آدم، ده الحساب اللي نظام التشغيل نفسه بيشتغل بيه، وصلاحياته **أعلى من الـ Administrator** على الجهاز |

### إدارة المستخدمين

- من **Settings** ← **Accounts** للإدارة البسيطة.
- من **Local Users and Groups** (اكتب `lusrmgr.msc` في الـ Run بـ `Win + R`) للإدارة التفصيلية، وده مش موجود في Windows Home.

### الـ SID

كل User وGroup ليه رقم فريد اسمه **SID (Security Identifier)** زي `S-1-5-21-...-1001`. Windows بيتعامل مع الـ SID مش مع الاسم، فلو غيّرت اسم المستخدم، الـ SID بيفضل زي ما هو.

> [!TIP]
> الحساب الـ Administrator الأصلي دايمًا الـ SID بتاعه بينتهي بـ **500**، والـ Guest بينتهي بـ **501**. لو شفت في الـ Logs نشاط من حساب الـ RID بتاعه 500 والحساب ده المفروض متعطل، ده يستاهل تحقيق.

---

## User Account Control (UAC)

حتى لو إنت Administrator، Windows مش بيشغّل كل حاجة بصلاحيات Admin على طول. لما برنامج يحتاج صلاحيات عالية، بيطلعلك شاشة **UAC** تسألك: "تسمح للبرنامج ده يعمل تغييرات على جهازك؟"

```mermaid
flowchart LR
    A["Program asks for admin rights"] --> B{"User is admin?"}
    B -->|"Yes"| C["UAC prompt: Yes or No"]
    B -->|"No"| D["UAC asks for admin username and password"]
    C -->|"Yes"| E["Program runs elevated"]
    D -->|"Correct credentials"| E
```

> [!IMPORTANT]
> الـ UAC بيحمي من إن برنامج خبيث ياخد صلاحيات Admin في صمت. وعشان كده فيه تقنيات هجوم اسمها **UAC Bypass** هدفها تخطي الشاشة دي، ودي من الحاجات اللي الـ EDR بيدور عليها.

---

## SOC Analyst Perspective

| Threat | MITRE ATT&CK Reference |
|---|---|
| إنشاء Local Account جديد عشان يفضل المهاجم في الجهاز | T1136.001 - Create Account: Local Account |
| تخبية Payload في Alternate Data Stream | T1564.004 - Hide Artifacts: NTFS File Attributes |
| تخطي الـ UAC | T1548.002 - Abuse Elevation Control Mechanism: Bypass User Account Control |

### Detection & Best Practices

- راقب **Event ID 4720** (تم إنشاء User Account) و**Event ID 4732** (تمت إضافة عضو لـ Local Group زي Administrators) في الـ Security Log.
- أي برنامج شغال من `AppData` أو `Temp` أو `ProgramData` ومش معروف يستاهل تحقيق.
- اعرف مين الـ Administrators على كل جهاز، وأي Admin جديد مش متوقع يتصعّد فورًا.
- الموظفين العاديين لازم يشتغلوا بـ **Standard Accounts**، والـ Admin Account يتستخدم بس وقت الحاجة.

> [!TIP]
> لما تلاقي ملف مشبوه، سجّل الـ **Full Path** بتاعه بالكامل. نفس اسم الملف `svchost.exe` لو في `C:\Windows\System32` غالبًا طبيعي، لكن لو في `C:\Users\Public` يبقى غالبًا Malware بينتحل اسم برنامج نظام.

---

## Summary

- **Windows** هو نظام التشغيل الأكثر انتشارًا في الشركات، وعشان كده هو الهدف الأول لأغلب الهجمات.
- Windows Server بيشغّل أدوار حساسة زي **Active Directory**، فلازم تفرق بين الـ Workstation والـ Server في أي تحقيق.
- **NTFS** هو الـ File System بتاع Windows، وبيدعم الـ **Permissions** والـ **Journaling** والـ **Encryption** والـ **Alternate Data Streams**.
- فولدرات زي `AppData` و`Temp` و`ProgramData` قابلة للكتابة من المستخدم العادي، وده بيخليها مكان مفضل للـ Malware.
- الـ **NTFS Permissions** (Full Control، Modify، Read & Execute، Read، Write) بتتورث من الفولدر الأب، وأي صلاحيات زيادة على بيانات حساسة خطر.
- فيه **Standard** و**Administrator** Accounts، وحساب **SYSTEM** هو الأعلى صلاحيات على الجهاز، وكل حساب ليه **SID** فريد.
- الـ **UAC** بيطلب موافقة قبل أي تغيير بصلاحيات Admin، والمهاجمين بيحاولوا يتخطوه بتقنيات **UAC Bypass**.
