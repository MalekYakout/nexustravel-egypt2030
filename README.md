# 🇪🇬 NexusTravel — Autonomous 4-Agent Negotiation Mesh (Egypt Vision 2030 Edition)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-10b981?style=for-the-badge&logo=github)](https://malekyakout.github.io/nexustravel-egypt2030/)
[![Protocol](https://img.shields.io/badge/Protocol-Open%20Agentic%20Web%201.0-38bdf8?style=for-the-badge)](./nexustravel.agent.json)
[![Sandbox](https://img.shields.io/badge/Execution-4%20Isolated%20Web%20Workers-f59e0b?style=for-the-badge)](#system-architecture)
[![Security](https://img.shields.io/badge/Verification-SHA--256%20NANDA%20Tokens-818cf8?style=for-the-badge)](#privacy--security-by-design)

> **منصة NexusTravel (إصدار التحول الرقمي ورؤية مصر 2030):** نظام ويب مفتوح للتفاوض الذاتي رباعي الوكلاء يعمل بالكامل داخل المتصفح دون خوادم وسيطة أو عمولات منصات، لتمكين المواطنين والسياح من حجز باقات السفر والنقل الذكي بالجنيه المصري (EGP) بأفضل سعر وأقل بصمة كربونية.

- 🌐 **رابط التجربة الحية (Live Demo):** [https://malekyakout.github.io/nexustravel-egypt2030/](https://malekyakout.github.io/nexustravel-egypt2030/)
- 💻 **المستودع البرمجي (Source Code):** [https://github.com/MalekYakout/nexustravel-egypt2030](https://github.com/MalekYakout/nexustravel-egypt2030)
- 👤 **المطور:** مالك محمد إبراهيم ياقوت خليل (Malek Mohamed Ibrahim Yakout Khalil)

---

## 🎯 المشكلة والحل (Problem & Solution)

### المشكلة في منصات الحجز التقليدية
1. **احتكار المنصات وعمولات الوسطاء:** تفرض مواقع الحجز التقليدية عمولات خفية تصل إلى **15% – 25%** وتتحكم في ترتيب نتائج البحث.
2. **تشتت التخطيط:** يضطر المستخدم للتنقل بين عشرات التبويبات لمقارنة أسعار الطيران، الفنادق، القطارات، والأنشطة السياحية يدوياً.
3. **انتهاك الخصوصية:** تتطلب المنصات المركزية جمع بيانات حساسة (بيانات البطاقات البنكية، الرقم القومي، وجواز السفر) وتخزينها على خوادمها.

### الحل الذي تقدمه منصة NexusTravel
تُحوِّل **NexusTravel** متصفح المستخدم إلى **بيئة تشغيل وكيلة مفتوحة (Open Agentic Web Runtime)**؛ حيث يكتشف المتصفح ملفات تعريف الوكلاء العامة (`*.agent.json`) ويشغّل **4 وكلاء ذكيين مستقلين** داخل بيئات معزولة (`Isolated Blob Web Workers`) يتفاوضون آلياً عبر بروتوكول `MessageChannel JSON-RPC 2.0` في 3 جولات للوصول إلى أقل سعر ممكن مع **0% عمولة منصة**.

---

## 🤖 الوكلاء الأربعة في الشبكة (4-Worker A2A Mesh)

| الوكيل الذكي | ملف التعريف | الدور والمسؤولية في التفاوض | الحد الأقصى للخصم الذاتي |
| :--- | :--- | :--- | :---: |
| **✈️ SkyConnect** | `flights-agent.json` | اكتشاف مسارات الطيران الداخلي والدولي وتقديم عروض أسعار ديناميكية حسب الدرجة والمسافة. | `16%` |
| **🏨 StaySmart** | `hotels-agent.json` | التفاوض على الليالي الفندقية وتطبيق خصومات الإقامة الطويلة ومؤشر تكلفة المعيشة لكل مدينة. | `18%` |
| **🚄 TransitMasr** | `transit-agent.json` | وكيل النقل الذكي والسكك الحديدية المصرية (قطارات التالجو، VIP، والانتقالات منخفضة الانبعاثات). | `17%` |
| **🧭 CityVibes** | `activities-agent.json` | تنسيق البرامج الثقافية والمتاحف وتكييف الأنشطة تلقائياً حسب حالة الطقس المباشرة (Open-Meteo). | `15%` |

---

## 🌱 التوافق مع رؤية مصر 2030 (Egypt Vision 2030 Impact)

- **التسعير المحلي بالجنيه المصري (EGP) وباقات سياحية جاهزة:** باقات فورية بنقرة واحدة للأقصر وأسوان، القاهرة والمتحف المصري الكبير، وشرم الشيخ، مع دعم التحويل الفوري بين **12 عملة** وأكثر من **75 لغة عالمية** مع دعم تلقائي لاتجاه الكتابة (`Auto-RTL`).
- **حاسبة التوفير والاستدامة البيئية:** تقارن تلقائياً بين السعر التقليدي (شامل عمولة الوسطاء ~20%) والسعر المباشر عبر الشبكة، وتحسب مقدار خفض انبعاثات ثاني أكسيد الكربون ($\text{kg CO}_2$) ومؤشر السياحة الخضراء (`Green Score`) بفضل جدولة القطارات والنقل الذكي عبر **TransitMasr**.
- **تقرير رحلة عربي موثق (Certified PDF Report):** إمكانية طباعة أو حفظ تقرير رسمي باللغة العربية يضم تفاصيل التفاوض قبل وبعد الخصم وبصمات التحقق التشفيرية `SHA-256`.

---

## 🏗️ البنية التقنية وآلية التفاوض (System Architecture)

```text
┌──────────────────────────────────────────────────────────────────────┐
│            NexusTravel Coordinator (Main Browser Thread)             │
│  • Natural Language & Voice Intent Parser (Web Speech API / LLM)     │
│  • Live Geocoding & Weather Telemetry (Open-Meteo API)               │
│  • WebMCP (navigator.modelContext) & Cross-Agent postMessage Bridge  │
└───────┬──────────────────┬──────────────────┬──────────────────┬─────┘
        │ JSON-RPC 2.0     │ JSON-RPC 2.0     │ JSON-RPC 2.0     │ JSON-RPC 2.0
        ▼                  ▼                  ▼                  ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│  Web Worker 1 │  │  Web Worker 2 │  │  Web Worker 3 │  │  Web Worker 4 │
│  SkyConnect   │  │   StaySmart   │  │  TransitMasr  │  │   CityVibes   │
│  (Flights)    │  │   (Hotels)    │  │ (Rail/Transit)│  │ (Activities)  │
└───────┬───────┘  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘
        └──────────────────┴──────────────────┴──────────────────┘
                                   │
                                   ▼
        ┌────────────────────────────────────────────────────┐
        │   Signed NANDA Offer Tokens (BASE64URL + SHA-256)  │
        │   & Human-in-the-Loop Verified HTTPS Handoff       │
        └────────────────────────────────────────────────────┘
```

### دورة التفاوض ثلاثية الجولات (3-Round A2A Protocol)
1. **الجولة الأولى (`a2a.request_quote`):** يرسل المنسق معايير الرحلة (الوجهة، المسافة، المدة، المستوى، الطقس) إلى العمال الأربعة المعزولين لاستلام الأسعار الأولية.
2. **الجولة الثانية (`a2a.counter_offer`):** يحسب محرك التفاوض فجوة الميزانية ويطلق عروضاً مضادة (`Counter-Bids`) ومقايضات ذكية بين الوكلاء بناءً على حالة الطقس وسقف الخصم المسموح لكل وكيل.
3. **الجولة الثالثة (`a2a.commit_agreement`):** يقفل الوكلاء الأسعار النهائية ويولّد النظام **رموز عروض NANDA مشفرة** موقّعة بتجزئة `SHA-256` مع خطة تعافٍ ذاتي (`Auto-Heal`) إذا تجاوز الإجمالي سقف الميزانية.

---

## 🛡️ الخصوصية والأمان بالتصميم (Privacy & Security by Design)

يفرض كل ملف تعريف وكيل (`*.agent.json`) سياسة حدود ثقة صارمة (`trust_boundary`):
- **حجب البيانات الحساسة (`private_context_filtered`):** يرفض أي عامل برمجي تلقائياً أي رسالة تحتوي على `payment_credentials` أو `passport_number` أو `national_id` أو مفاتيح API.
- **العزل الكامل (`Isolated Blob Web Workers`):** يعمل كل وكيل في خيط تنفيذ منفصل تماماً دون أي وصول إلى DOM الصفحة أو ذاكرة الوكلاء الآخرين.
- **الإشراف البشري الإلزامي (`requires_user_approval_for_handoff: true`):** لا يتم إجراء أي معاملة مالية تلقائية؛ ينتقل المستخدم بنفسه إلى المزودين الرسميين عبر روابط `HTTPS` موثقة ومرفقة برمز العرض المشفر.

---

## 📂 هيكل ملفات المشروع (Repository Structure)

```text
nexustravel-egypt2030/
├── index.html               # الواجهة الرئيسية متعددة اللغات (معالج 7 خطوات + الطرفية الحية + التقرير العربي)
├── runtime.js               # محرك التشغيل الوكيل، إدارة 4 Web Workers، التفاوض، وتوليد رموز SHA-256
├── nexustravel.agent.json   # ملف تعريف المنسق الرئيسي وبروتوكول WebMCP
├── flights-agent.json       # ملف تعريف وكيل الطيران (SkyConnect)
├── hotels-agent.json        # ملف تعريف وكيل الفنادق (StaySmart)
├── transit-agent.json       # ملف تعريف وكيل النقل والسكك الحديدية المصرية (TransitMasr)
├── activities-agent.json    # ملف تعريف وكيل التجارب والأنشطة السياحية (CityVibes)
└── README.md                # التوثيق الكامل للمشروع
```

---

## 🚀 التشغيل المحلي (Local Setup)

نظراً لاعتماد المنصة على تحميل ملفات `*.agent.json` عبر `fetch` ووحدات `ES Modules`، يجب تشغيلها عبر خادم محلي بسيط (وليس بفتح الملف مباشرة عبر `file://`):

```bash
# 1. استنساخ المستودع
git clone [https://github.com/MalekYakout/nexustravel-egypt2030.git](https://github.com/MalekYakout/nexustravel-egypt2030.git)
cd nexustravel-egypt2030

# 2. التشغيل عبر Python أو Node.js أو إضافة Live Server في VS Code
python -m http.server 8080
# ثم افتح المتصفح على: http://localhost:8080
```
