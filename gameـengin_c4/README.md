# موتور بازی NovaEngine — فرض‌ها و ADRها

نمودارها در پوشه `C4/` هستند (هر نمودار یک فایل `.drawio`) و هر ADR در پوشه `ADR/` یک فایل جداست.

| صفحه | سطح | محتوا |
|---|---|---|
| 1-System Context | C4 L1 | سیستم، سه بازیگر، شش سیستم بیرونی، اهداف کیفی |
| 2-Containers | C4 L2 | ابزار توسعه، دستگاه بازیکن، سرویس‌های آنلاین و ذخیره‌سازها |
| 3a تا 3e | C4 L3 | Game Client (Runtime)، Game Server، Identity، Data Lifecycle، CLI و Launcher |
| 4-Deployment & DR | Deployment | منطقه اصلی با ۳ AZ و منطقه DR از نوع warm standby |
| 5a، 5b، 5c | Dynamic | ورود و پیوستن به مسابقه، بازیابی از خطا، حذف حساب |

---

## فرض‌ها

- تیم کوچک است (حدود ۱۰ تا ۱۵ نفر) و همه با .NET کار می‌کنند.
- بازی‌ها real-time هستند: ۲ تا ۶۴ بازیکن در هر مسابقه، و tick rate بین ۳۰ تا ۶۰ هرتز.
- پلتفرم‌ها: Windows 10/11، Linux (Ubuntu 22.04 به بعد و SteamOS) و macOS 13 به بعد، هر کدام با x64 و arm64. کنسول در محدوده نیست.
- سرویس‌های آنلاین روی Kubernetes اجرا می‌شوند و به ارائه‌دهنده ابری خاصی وابسته نیستند.
- کاربران از اتحادیه اروپا هم داریم، پس GDPR (حق حذف و حق دریافت داده) لازم‌الاجراست.
- اهداف کیفی:
  - RPO برای داده پلتفرم حداکثر ۵ دقیقه و RTO حداکثر ۳۰ دقیقه.
  - با خرابی یک AZ نباید هیچ داده‌ای از دست برود.
  - مسابقه‌های در جریان «best effort» هستند: با قطعی سرور ادامه پیدا می‌کنند، ولی با از دست رفتن کل منطقه پایان می‌یابند.
- «Achievability» در صورت مسئله را **Archivability** فرض کرده‌ایم، یعنی سیاست بایگانی و حذف داده.

## نگاشت چالش‌ها به ADRها

| چالش | ADR |
|---|---|
| Continuity (بازیابی پس از سانحه) | 009، 010، 011 |
| Installability (سهولت نصب) | 012، 013 |
| Archivability (بایگانی و حذف) | 014، 015 |
| Robustness (مدیریت خطا) | 010، 016، 017 |
| Portability (چندسکویی) | 001، 002، 003، 004 |
| Authentication (احراز هویت) | 018، 019، 020 |
| ساختار کلی | 005، 006، 007، 008 |

---

## تصمیم‌های کوچک‌تر (بدون ADR جدا)

- **ذخیره‌سازها:**
  - PostgreSQL 17 با CloudNativePG، یک دیتابیس برای هر سرویس. داده انعطاف‌پذیر بازی در `jsonb` نگه داشته می‌شود.
  - **Valkey** (فورک BSD از Redis) برای cache و حالت جلسه. منبع حقیقت نیست.
  - object storage سازگار با S3 برای build، crash dump و بایگانی.
- **Secrets:** OpenBao (فورک متن‌باز Vault) با auto-unseal. credential دیتابیس پویا و کوتاه‌عمر است.
- **بسته‌بندی SDK:**
  - هر ماژول موتور یک NuGet جداست: `Nova.Core`، `Nova.Graphics.*`، `Nova.Physics.*`، `Nova.Net` و غیره.
  - SemVer رعایت می‌شود و `PublicApiAnalyzers` به همراه Package Validation جلوی تغییرات شکننده را می‌گیرد.
  - Source Link و build قطعی (deterministic) فعال است.
  - assetهای native هر RID در مسیر `runtimes/{rid}/native` قرار می‌گیرند.
- **محیط محلی توسعه‌دهنده:** با `nova dev` یک .NET Aspire AppHost کل stack (Identity، Postgres، Valkey و سرور بازی) را با یک دستور بالا می‌آورد.
