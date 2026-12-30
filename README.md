# ZeroHero / Cybersecurity · الأمن السيبراني

[ZeroHero](https://github.com/ZeroHero-Labs) · [Collection 1.1](https://github.com/ZeroHero-Labs/Hero-Security/releases/tag/v1.1.0) · [SHA-256 1.1](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.1.0/SHA256SUMS.txt) · [Release 1.0](https://github.com/ZeroHero-Labs/Hero-Security/releases/tag/v1.0.0) · [SHA-256](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.0.0/SHA256SUMS.txt) · [Issues](https://github.com/ZeroHero-Labs/Hero-Security/issues)

New in collection 1.1 • The new apps add XLSX reports, session activity, optional notifications and a Save settings button for language, theme and alerts. Settings are saved next to the EXE.

الأدوات الجديدة بتدعم تصدير Excel وسجل الجلسة والتنبيهات. حفظ اللغة والمظهر اختياري جنب ملف التشغيل.

**Windows x64** · Each new utility is a single unsigned EXE with the runtime bundled. No PowerShell or separate .NET installation is required. Temporary extraction may occur. Verify the hash before running. Start normally and elevate only when necessary.

Switch language or theme in the sidebar. Right-click rows for actions. Search and sort before exporting CSV, HTML or PDF. The chart tracks result counts unless specified below. Cancel takes effect between steps and cannot undo system changes. Screenshots show sample data.

<div dir="rtl">

كل أداة جديدة ملف تشغيل مستقل غير موقّع. راجع البصمة قبل التشغيل. من القائمة الجانبية تقدر تغيّر اللغة والمظهر وتصدّر النتائج. استخدم البحث والكليك اليمين على الصفوف. الإلغاء بيوقف الخطوات الجاية ومش بيرجّع تغييرات اتنفذت. الصور ببيانات تجريبية. راجع التقارير قبل مشاركتها.

</div>

| Tool · الأداة | الاستخدام | Download · تحميل |
|---|---|---|
| [Hero Email Analyzer](https://github.com/ZeroHero-Labs/Hero-Security#hero-email-analyzer) · Offline EML review | مراجعة رسائل البريد | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.1.0/HeroEmailAnalyzer.exe) |
| [Hero Firewall Manager](https://github.com/ZeroHero-Labs/Hero-Security#hero-firewall-manager) · Compare and back up rules | مقارنة قواعد الحماية | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.0.0/HeroFirewallManager.exe) |
| [Hero Document Inspector](https://github.com/ZeroHero-Labs/Hero-Security#hero-document-inspector) · Check Office and PDF indicators | فحص مؤشرات المستندات | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.0.0/HeroDocumentInspector.exe) |
| [Hero Permissions](https://github.com/ZeroHero-Labs/Hero-Tools#hero-permissions) · Folder access and SMB rules | صلاحيات المجلدات والمشاركات | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroPermissions.exe) |
| [Hero USB Control](https://github.com/ZeroHero-Labs/Hero-Tools#hero-usb-control) · USB storage history and policy | سجل وحدات USB وسياسات التخزين | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroUSBControl.exe) |
| [Hero CertWatch](https://github.com/ZeroHero-Labs/Hero-Tools#hero-certwatch) · Check HTTPS and local certificates | فحص شهادات المواقع والجهاز | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.1.0/HeroCertWatch.exe) |
| [Hero Shield](https://github.com/ZeroHero-Labs/Hero-Tools#hero-shield) · Review nine Windows settings | مراجعة ٩ إعدادات أمان | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.1.0/HeroShield.exe) |
| [Hero Watch](https://github.com/ZeroHero-Labs/Hero-Watch) | مراجعة مؤشرات التعدين | [EXE](https://github.com/ZeroHero-Labs/Hero-Watch/releases/latest/download/HeroWatch.exe) |
| [Hero RDP](https://github.com/ZeroHero-Labs/Hero-RDP) | سجل الدخول عن بُعد | [EXE](https://github.com/ZeroHero-Labs/Hero-RDP/releases/latest/download/HeroRDP.exe) |

Existing tools retain their original guides and releases. الأدوات السابقة محتفظة بروابطها الأصلية.

## Hero Email Analyzer

Open an EML smaller than 16 MiB. Compare From and Reply-To, inspect visible URLs and read recorded SPF, DKIM and DMARC results. Headers may be forged. No cryptographic validation, attachment scanning or full MIME decoding.

<div dir="rtl">

احفظ الرسالة بصيغة EML وافتحها هنا. راجع الفرق بين عنوان المرسل وعنوان الرد من غير ما تفتح الروابط. النتيجة المسجّلة في الترويسة مش ضمان لأمان الرسالة.

</div>

![Hero Email Analyzer sample](HeroEmailAnalyzer.png)

## Hero Firewall Manager

Review active rules with matching protocol, ports, path and address scopes. Duplicate and overlap labels are candidates only. Right-click to manage rules in Windows. Import replaces local policy and saves a WFW backup first. Use trusted files only.

<div dir="rtl">

لو لقيت قاعدتين شبه بعض، راجع نطاق كل واحدة في واجهة ويندوز قبل أي تعديل. استيراد WFW بيستبدل السياسة المحلية وممكن يغيّر الاتصال.

</div>

![Hero Firewall Manager sample](HeroFirewallManager.png)

## Hero Document Inspector

Select Office Open XML files or PDFs up to 64 MiB each. Inspect VBA parts, embedded objects and external relationships without opening links. PDF inspection looks for visible markers only. Encrypted or compressed content can be missed. A clean result cannot establish safety.

<div dir="rtl">

اختار المستندات من غير ما تفتحها. الأداة بتدوّر على مؤشرات ماكرو وروابط خارجية وملفات مضمّنة. فحص PDF محدود بالعلامات الظاهرة، وغيابها مش ضمان إن الملف آمن.

</div>

![Hero Document Inspector sample](HeroDocumentInspector.png)

