# NOVA BI — Enterprise Analytics & Operational Intelligence

**NOVAHOOSH | Intelligence into Action**

NOVA BI is an organizational BI and operational planning platform designed to connect data integration, analytical reporting, team governance, Python workflows and capacity scenarios. This public repository contains the product website and documentation, not proprietary application source.

[Product website source](docs/index.html) · [Persian catalog (30 topics)](docs/catalog.html) · [Product guide](docs/product-guide.html) · [Release status](RELEASE_STATUS.md)

## معرفی فارسی

NOVA BI برای مدیران، تیم‌های فروش و عملیات، متخصصان BI و فناوری اطلاعات طراحی شده است تا از منبع و مدل داده به گزارش، تصمیم و برنامه اقدام برسند.

| حوزه | قابلیت‌های مستند خانواده محصول |
|---|---|
| Analytics | داشبورد Native، جدول، شاخص، مدل و فیلتر |
| Organization | چارت سازمانی، صفحات تیم، ناوبری گزارش |
| Data | Excel/JSON، اتصال SQL و منابع دیگر حسب نسخه |
| Warehouse | Stage جدا، مدل ساختاریافته و همگام‌سازی |
| Workflows | گام Python، DAG، Retry، Timeout و تاریخچه |
| Planning | هدف، نرخ تبدیل، AHT، صف و ظرفیت |
| Governance | نقش، مجوز گزارش، خروجی Excel و Audit |
| Deployment | نصب، ارتقا، ترمیم، پشتیبان و فعال‌سازی |

## معماری و محدودیت
معماری تاریخی مرجع Python/FastAPI، Uvicorn، JavaScript/HTML، SQLite وضعیت داخلی و انبار SQL مستقل است. مدل بومی معادل کامل DAX یا اجرای PBIX نیست؛ گزارش HTML Snapshot مرز امنیتی مستقل دارد. ویژگی‌ها، کارایی، امنیت و اتصالات نسخه General باید با فایل واقعی تأیید شوند.

## Site and catalog
Open `docs/index.html` in a browser. The responsive Persian product site includes a standalone downloadable HTML catalog, product guide, use cases, an educational capacity calculator and a real-screenshot gallery awaiting verified images. The calculator is not the application engine. To publish, configure GitHub Pages from main /docs; site deployment is not confirmed by this commit.

## Download and purchase
General 5.37.10.0 is the owner-reported target, not a verified release artifact. Installer and consumer ZIP are pending. Purchase/activation is disabled until original licensing compatibility, payment provider, pricing and official terms are confirmed. No preactivated customer license or private data will be published.

## Screenshots and security
Actual screenshots must be captured from the verified application using synthetic data and approved for release. See [capture guide](docs/screenshots/README.md). Concept visuals are labeled as such. This project makes no claim of independent security certification, guaranteed performance or knowledge-based certification. See [security policy](docs/security.md).

Proprietary application code, issuer tooling, signing keys, customer data and internal documentation remain private. No open-source software license is granted by this public documentation repository.
