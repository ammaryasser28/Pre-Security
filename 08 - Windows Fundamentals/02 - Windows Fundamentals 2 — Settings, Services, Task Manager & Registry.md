> **الهدف من الـ Section ده:**  
> هتتعرف على أدوات الإدارة الأساسية في Windows: الـ Settings والـ Control Panel، الـ Task Manager، الـ Services، الـ Task Scheduler، والـ Event Viewer، وفي الآخر الـ Registry. وهتفهم ليه الأماكن دي بالذات هي اللي المهاجمين بيستخدموها عشان يفضلوا في الجهاز (Persistence)، وإزاي تكتشف ده.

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

في الـ Section اللي فات اتعرفت على الملفات والمستخدمين. هنا هنشوف **إزاي Windows بيشغّل الحاجات**: البرامج اللي شغالة دلوقتي، والـ Services اللي بتشتغل في الخلفية، والمهام اللي بتشتغل في مواعيد معينة، والـ Registry اللي فيه إعدادات كل حاجة.

> [!IMPORTANT]
> أي Malware عايز يفضل على الجهاز بعد الـ Restart لازم يسجّل نفسه في مكان من الأماكن دي: Service، أو Scheduled Task، أو Registry Run Key. عشان كده الـ Section ده هو خريطة الأماكن اللي هتدور فيها في أي تحقيق على جهاز Windows.

---

## Settings vs Control Panel

| | Settings | Control Panel |
|---|---|---|
| **إزاي تفتحه** | `Win + I` | اكتب `control` في الـ Run |
| **الشكل** | واجهة حديثة وبسيطة | الواجهة الكلاسيكية |
| **بيستخدم في** | الإعدادات اليومية: Wi-Fi، Updates، Accounts | إعدادات متقدمة لسه ما اتنقلتش للـ Settings |

أهم حاجات أمنية في الـ Settings:

- **Windows Update:** تحديثات الأمان. جهاز مش متحدث هو أسهل هدف.
- **Windows Security:** الـ Microsoft Defender Antivirus والـ Firewall.
- **Accounts:** المستخدمين وطرق الدخول.

---

## Task Manager

بتفتحه بـ `Ctrl + Shift + Esc`، وبيوريك كل اللي شغال على الجهاز دلوقتي.

| Tab | فيه إيه |
|---|---|
| **Processes** | البرامج الشغالة واستهلاكها للـ CPU والـ Memory والـ Network |
| **Performance** | استهلاك الموارد بشكل عام |
| **Startup apps** | البرامج اللي بتشتغل أوتوماتيك مع تسجيل الدخول |
| **Users** | المستخدمين اللي عاملين Login دلوقتي |
| **Details** | كل Process باسمها الحقيقي ورقمها **PID** والمستخدم اللي مشغّلها |
| **Services** | الـ Services وحالتها |

### Process و PID

الـ **Process** هي برنامج شغال في الـ Memory. كل Process ليها رقم فريد اسمه **PID (Process ID)**، وليها **Parent Process** هي اللي شغلتها.

```mermaid
flowchart TD
    E["explorer.exe<br/>The desktop shell"] --> W["winword.exe<br/>Microsoft Word"]
    W --> P["powershell.exe<br/>Unexpected child process"]
```

> [!WARNING]
> العلاقة بين الـ Parent والـ Child مهمة جدًا في التحقيق. Word عادي إنه يتفتح من `explorer.exe`، لكن لو Word نفسه شغّل `powershell.exe` ده غالبًا **Malicious Macro** في مستند Phishing. الـ EDR بيدوّر على أنماط زي دي بالظبط.

---

## Services

الـ **Service** هي برنامج بيشتغل في الخلفية من غير واجهة، وغالبًا بيبدأ مع تشغيل الجهاز حتى قبل ما حد يعمل Login. أمثلة: Windows Update، الـ Print Spooler، الـ DNS Client.

بتفتحها من `services.msc`.

| Startup Type | المعنى |
|---|---|
| **Automatic** | بتشتغل مع تشغيل الجهاز |
| **Automatic (Delayed Start)** | بتشتغل بعد ما الجهاز يقوم بشوية |
| **Manual** | بتشتغل لما برنامج أو مستخدم يطلبها |
| **Disabled** | مابتشتغلش خالص |

كل Service بتشتغل بحساب معين، غالبًا **Local System** أو **Local Service** أو **Network Service**.

> [!IMPORTANT]
> الـ Service اللي شغالة بـ **Local System** صلاحياتها أعلى من الـ Administrator. عشان كده المهاجم اللي يقدر يثبّت Service جديدة بياخد تحكم كامل في الجهاز، وبيفضل موجود بعد كل Restart.

---

## Task Scheduler

الـ **Task Scheduler** (`taskschd.msc`) بيشغّل برامج في أوقات معينة أو عند أحداث معينة، زي: كل يوم الساعة 3 الفجر، أو مع كل Login، أو لما الجهاز يقوم.

Windows نفسه بيستخدمه في حاجات كتير زي التحديثات والصيانة.

| Trigger | مثال |
|---|---|
| **On a schedule** | كل يوم، كل أسبوع، كل ساعة |
| **At log on** | مع كل تسجيل دخول |
| **At startup** | مع تشغيل الجهاز |
| **On an event** | لما Event معين يتسجل في الـ Logs |

> [!WARNING]
> Scheduled Task جديدة بتشغّل PowerShell أو ملف من `AppData` كل ساعة هي واحدة من أشهر طرق الـ Persistence. لما تحقق في جهاز، راجع الـ Tasks اللي اتعملت قريب.

---

## Event Viewer

الـ **Event Viewer** (`eventvwr.msc`) هو المكان اللي Windows بيسجّل فيه كل الأحداث المهمة، وده **أهم مصدر بيانات للـ SOC** على أجهزة Windows.

| Log | بيسجّل إيه |
|---|---|
| **Application** | أحداث البرامج: Errors وCrashes |
| **Security** | تسجيل الدخول، إنشاء المستخدمين، تغيير الصلاحيات (محتاج Admin عشان تشوفه) |
| **System** | أحداث نظام التشغيل: Services وDrivers والـ Shutdown |

كل Event ليه **Event ID** بيوصف نوعه:

| Event ID | Log | المعنى |
|---|---|---|
| **4624** | Security | Login ناجح |
| **4625** | Security | Login فاشل |
| **4688** | Security | Process جديدة اتعملت (لو الـ Auditing ده متفعّل) |
| **7045** | System | Service جديدة اتثبتت |
| **4698** | Security | Scheduled Task جديدة اتعملت (لو الـ Auditing ده متفعّل) |

> [!NOTE]
> ده تعارف بس. الـ Windows Logs بالتفصيل، وإزاي تقراها وتحقق بيها، موجودين في الـ Essentials وفي الـ SEC450.

---

## The Windows Registry

الـ **Registry** هو قاعدة بيانات مركزية Windows بيخزّن فيها إعدادات النظام والبرامج والمستخدمين. بتفتحه بـ `regedit`.

### الهيكل

الـ Registry متنظّم زي الفولدرات:

- **Hives:** المستوى الأعلى.
- **Keys:** زي الفولدرات.
- **Values:** زي الملفات، وكل Value ليها اسم ونوع وبيانات.

| Hive | فيه إيه |
|---|---|
| **HKEY_LOCAL_MACHINE (HKLM)** | إعدادات الجهاز كله، لكل المستخدمين |
| **HKEY_CURRENT_USER (HKCU)** | إعدادات المستخدم اللي عامل Login دلوقتي |
| **HKEY_USERS (HKU)** | إعدادات كل المستخدمين اللي ليهم Profile محمّل |
| **HKEY_CLASSES_ROOT (HKCR)** | ربط أنواع الملفات بالبرامج (`.docx` يتفتح بـ Word) |
| **HKEY_CURRENT_CONFIG (HKCC)** | إعدادات الـ Hardware الحالية |

مثال على مسار كامل:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

> [!WARNING]
> تعديل الـ Registry غلط ممكن يبوّظ Windows. في أي Lab اعمل **Export** للـ Key قبل ما تعدّل فيه، وماتعدّلش على جهاز شغل حقيقي من غير ما تكون عارف بتعمل إيه.

---

## Persistence: Where Attackers Hide

الـ **Persistence** هي إن المهاجم يضمن إن الـ Malware بتاعه يرجع يشتغل لوحده بعد الـ Restart أو الـ Logout. أشهر أماكنها على Windows:

| المكان | مثال | الأداة اللي تشوفه بيها |
|---|---|---|
| **Registry Run Keys** | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | `regedit` |
| **Startup Folder** | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup` | File Explorer |
| **Services** | Service جديدة بـ Startup Type = Automatic | `services.msc` |
| **Scheduled Tasks** | Task بتشتغل At logon أو كل ساعة | `taskschd.msc` |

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
> أداة **Autoruns** من Microsoft Sysinternals بتعرضلك كل أماكن الـ Persistence دي (وغيرها) في شاشة واحدة، وبتلوّن البرامج اللي مش موقّعة رقميًا. دي من أول الأدوات اللي بتفتحها على جهاز مشكوك فيه.

---

## Useful Run Shortcuts

اضغط `Win + R` واكتب:

| Command | بيفتح |
|---|---|
| `taskmgr` | Task Manager |
| `services.msc` | Services |
| `taskschd.msc` | Task Scheduler |
| `eventvwr.msc` | Event Viewer |
| `regedit` | Registry Editor |
| `lusrmgr.msc` | Local Users and Groups |
| `compmgmt.msc` | Computer Management (فيه أغلب الأدوات اللي فوق في مكان واحد) |
| `msinfo32` | معلومات الجهاز والنظام |

---

## SOC Analyst Perspective

| Threat | MITRE ATT&CK Reference |
|---|---|
| Registry Run Keys / Startup Folder | T1547.001 - Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder |
| تثبيت Service خبيثة | T1543.003 - Create or Modify System Process: Windows Service |
| Scheduled Task للـ Persistence | T1053.005 - Scheduled Task/Job: Scheduled Task |

### Detection & Best Practices

- **Event ID 7045** في الـ System Log: أي Service جديدة اتثبتت، خصوصًا لو الـ Path بتاعها في `Temp` أو `AppData` أو فيه `powershell`.
- **Event ID 4698** في الـ Security Log: Scheduled Task جديدة اتعملت.
- **Event ID 4688**: Process جديدة، وراجع الـ Parent Process فيها (Word بيشغّل PowerShell = علامة خطر).
- قارن الـ Run Keys والـ Services الحالية بجهاز سليم من نفس النوع (**Baseline**) عشان تلاقي الحاجة الزيادة.

> [!IMPORTANT]
> كتير من الـ Events المهمة (زي 4688 و4698) مابتتسجلش إلا لو الـ **Audit Policy** متظبطة. لو دورت عليها وما لقيتهاش، ده مش معناه إن الحدث ما حصلش، ممكن يكون الـ Logging نفسه مش متفعّل.

---

## Summary

- الـ **Settings** والـ **Control Panel** فيهم إعدادات النظام، وأهمهم أمنيًا Windows Update وWindows Security.
- الـ **Task Manager** بيوريك الـ Processes والـ PIDs، والعلاقة بين الـ **Parent** والـ **Child Process** من أهم أدلة التحقيق.
- الـ **Services** بتشتغل في الخلفية، وغالبًا بحساب **Local System**، فالـ Service الخبيثة بتدّي المهاجم تحكم كامل.
- الـ **Task Scheduler** بيشغّل برامج في مواعيد أو عند أحداث، وده مكان مفضل للـ Persistence.
- الـ **Event Viewer** فيه الـ Application والـ Security والـ System Logs، وكل حدث ليه **Event ID** زي 4624 و4625 و7045.
- الـ **Registry** قاعدة بيانات الإعدادات، متقسمة لـ Hives زي **HKLM** و**HKCU**، والـ **Run Keys** فيه من أشهر أماكن الـ Persistence.
- أداة **Autoruns** بتجمعلك كل أماكن الـ Persistence في شاشة واحدة.
