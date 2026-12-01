# ADR-011: Observability با OpenTelemetry و پایش SLO

**وضعیت:** Accepted

**زمینه**

بدون دیدن سیستم، نه خطا تشخیص داده می‌شود و نه DR قابل اجراست.

گزینه‌ها:

- ابزار تجاری SaaS: هزینه و قفل شدن به vendor.
- stack متن‌باز با استاندارد OpenTelemetry.

**تصمیم**

- همه سرویس‌ها و سرور بازی با **OpenTelemetry** که در .NET داخلی است، trace، metric و log صادر می‌کنند.
- مسیر داده: OTel Collector، سپس Prometheus، Loki و Tempo، و نمایش در Grafana.
- crash کلاینت به‌صورت minidump و با رضایت کاربر آپلود می‌شود.
- هشدارها بر اساس SLO هستند (مثلاً موفقیت login بالای ۹۹.۹٪) و به Incident Management می‌روند.

**پیامدها**

- مثبت: می‌توان یک درخواست را از کلاینت تا دیتابیس ردیابی کرد.
- مثبت: به vendor خاصی وابسته نیستیم.
- منفی: نگهداری stack.
- منفی: حجم داده telemetry باید با sampling کنترل شود.

**انطباق**

- template پروژه سرویس، OTel را از پیش پیکربندی کرده است.
- PR بدون dashboard و هشدار برای endpoint جدید پذیرفته نمی‌شود.
