# NOVA BI — Enterprise Analytics & Operational Intelligence

**NOVAHOOSH | Intelligence into Action**

NOVA BI is an organizational BI and operational planning platform designed to connect data integration, analytical reporting, team governance, Python workflows and capacity scenarios. This public repository contains the product website and documentation, not proprietary application source.

[Product website source](docs/index.html) · [Persian catalog (30 topics)](docs/catalog.html) · [Product guide](docs/product-guide.html) · [Release status](RELEASE_STATUS.md)

## معرفی فارسی

NOVA BI برای مدیران، تیم‌های فروش و عملیات، متخصصان BI و فناوری اطلاعات طراحی شده است تا از منبع و مدل داده به گزارش، تصمیم و برنامه اقدام برسند.

| حوزه | قابلیت‌های مستند خانواده محصول |
|---|---|
| AI Assistant & Builder | شرح بیزینس به زبان طبیعی، پیشنهاد شاخص و ساخت داشبورد مبتنی بر مدل Warehouse؛ نیازمند تأیید نسخه |
| Analytics | داشبورد Native، جدول، شاخص، مدل و فیلتر |
| Organization | چارت سازمانی، صفحات تیم، ناوبری گزارش |
| Data | Excel/JSON، اتصال SQL و منابع دیگر حسب نسخه |
| Warehouse | Stage جدا، مدل ساختاریافته و همگام‌سازی |
| Workflows | گام Python، DAG، Retry، Timeout و تاریخچه |
| Planning | هدف، نرخ تبدیل، AHT، صف و ظرفیت |
| Governance | نقش، مجوز گزارش، خروجی Excel و Audit |
| Deployment | نصب، ارتقا، ترمیم، پشتیبان و فعال‌سازی |

## NOVA AI — Business Language to Dashboard

**از توضیح بیزینس تا داشبورد مبتنی بر داده‌های سازمان**

دستیار هوش مصنوعی و AI Dashboard Builder از قابلیت‌های معرفی‌شده NOVA BI هستند. کاربر نیاز کسب‌وکار را به زبان طبیعی می‌نویسد؛ هدف این تجربه، تبدیل آن به مدل تحلیلی، شاخص‌ها، فیلترها و داشبورد با اتکا به داده‌های Data Warehouse است، نه تولید عدد توسط مدل زبانی.

```mermaid
flowchart LR
  A[Business description] --> B[NOVA AI Assistant]
  B --> C[Business metrics and dashboard specification]
  C --> D[Governed semantic model]
  E[(Data Warehouse)] --> D
  D --> F[Native dashboard preview]
  F --> G[Review and publish]
```

مثال: «داشبورد فروش ماهانه با درآمد، درصد تحقق هدف، نرخ تبدیل و مقایسه تیم‌ها بساز.» شاخص‌ها باید از مدل و داده معتبر انبار داده محاسبه شوند؛ ابهام در تعریف درآمد، نرخ تبدیل یا سطح دسترسی قبل از انتشار رفع شود. نمودارهای پیشنهادی شامل روند ماهانه، مقایسه تیمی و کارت KPI هستند.

[معرفی تخصصی NOVA AI و سناریوی تصویری](docs/ai-dashboard.html)

این مسیر، ارائه قابلیت اعلام‌شده و معماری هدف است؛ اجرای end-to-end در General 5.37.10.0 و جزئیات اتصال AI به Warehouse هنوز نیازمند تأیید سورس و دمو هستند. کنترل مجوز و صحت شاخص باید مستقل از مدل زبانی اعمال شود. داده مشتری یا کلید API در سایت عمومی قرار نمی‌گیرد.

## معماری و محدودیت
معماری تاریخی مرجع Python/FastAPI، Uvicorn، JavaScript/HTML، SQLite وضعیت داخلی و انبار SQL مستقل است. مدل بومی معادل کامل DAX یا اجرای PBIX نیست؛ گزارش HTML Snapshot مرز امنیتی مستقل دارد. ویژگی‌ها، کارایی، امنیت و اتصالات نسخه General باید با فایل واقعی تأیید شوند.

## Site and catalog
Open `docs/index.html` in a browser. The responsive Persian product site includes a standalone downloadable HTML catalog, product guide, use cases, an educational capacity calculator and a real-screenshot gallery awaiting verified images. The calculator is not the application engine. To publish, configure GitHub Pages from main /docs; site deployment is not confirmed by this commit.

## Download and purchase
General 5.37.10.0 is the owner-reported target, not a verified release artifact. Installer and consumer ZIP are pending. Purchase/activation is disabled until original licensing compatibility, payment provider, pricing and official terms are confirmed. No preactivated customer license or private data will be published.

## Screenshots and security
Actual screenshots must be captured from the verified application using synthetic data and approved for release. See [capture guide](docs/screenshots/README.md). Concept visuals are labeled as such. This project makes no claim of independent security certification, guaranteed performance or knowledge-based certification. See [security policy](docs/security.md).

Proprietary application code, issuer tooling, signing keys, customer data and internal documentation remain private. No open-source software license is granted by this public documentation repository.
