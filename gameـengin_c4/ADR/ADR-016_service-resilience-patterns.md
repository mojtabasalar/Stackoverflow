# ADR-016: الگوهای resilience در سرویس‌ها: timeout، retry با jitter، circuit breaker و bulkhead

**وضعیت:** Accepted

**زمینه**

وابستگی‌ها (دیتابیس، IdP بیرونی، Email، Matchmaking) گاهی کند یا قطع‌اند. بدون کنترل، یک وابستگی کند همه threadها را اشغال می‌کند و خرابی زنجیره‌ای (cascading failure) رخ می‌دهد.

**تصمیم**

هر فراخوانی بیرونی از یک **resilience pipeline** با `Microsoft.Extensions.Http.Resilience` (روی Polly v8) عبور می‌کند. ترتیب لایه‌ها:

1. timeout کلی.
2. retry با backoff نمایی و jitter. retry **فقط برای عملیات idempotent** است.
3. circuit breaker: با ۵۰٪ خطا در ۳۰ ثانیه باز می‌شود.
4. timeout برای هر تلاش.

موارد دیگر:

- **bulkhead** (محدودیت هم‌زمانی) برای وابستگی‌های کند.
- Rate limiter در Gateway و در Identity.
- health check از نوع liveness و readiness. readiness وابستگی‌ها را بررسی می‌کند و liveness نه، تا restart زنجیره‌ای رخ ندهد.
- **graceful degradation**: اگر Matchmaking قطع باشد، کلاینت پیام مناسب نشان می‌دهد و بازی آفلاین یا تمرینی همچنان کار می‌کند.
- درخواست‌های نوشتن کلید `Idempotency-Key` دارند.

**پیامدها**

- مثبت: خرابی محلی می‌ماند و سیستم سریع شکست می‌خورد (fail fast).
- منفی: تنظیم آستانه‌ها نیاز به داده واقعی دارد.
- منفی: retry نادرست می‌تواند بار را چند برابر کند. پس retry فقط در یک لایه انجام می‌شود (نه در mesh و کد هم‌زمان).

**انطباق**

- آزمون chaos (تزریق تأخیر و خطا با fault injection در Linkerd) در staging.
- قاعده code review: هیچ `HttpClient` بدون resilience handler مجاز نیست.
