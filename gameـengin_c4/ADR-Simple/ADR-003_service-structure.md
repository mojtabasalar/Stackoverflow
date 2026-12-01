# ADR-003: ساختار سرویس‌ها: Identity جدا، یک Backend API، Game Server و یک Worker

**وضعیت:** Accepted  
**چالش مرتبط:** ساختار کلی

## زمینه

بخش‌های آنلاین نیازهای متفاوتی دارند:

- Identity حساس‌ترین بخش امنیتی است.
- Game Server روی UDP کار می‌کند و stateful است.
- حذف و بایگانی داده کار زمان‌بندی‌شده است.

تیم کوچک است.

گزینه‌ها:

1. یک برنامه واحد برای همه.
2. ده‌ها microservice.
3. چند واحد درشت‌دانه.

## تصمیم

گزینه ۳ را انتخاب می‌کنیم:

- **Identity Service** جدا است.
- **Game Backend API** یک modular monolith است: پروفایل، ذخیره بازی، matchmaking و پنل admin.
- **Game Server** جدا است.
- **Data Lifecycle Worker** جدا است.

ارتباط API با Worker از راه جدول outbox در PostgreSQL انجام می‌شود، بدون message broker جدا.

## پیامدها

- مثبت: ساده برای تیم کوچک؛ خرابی Worker یا Game Server روی API اثر ندارد.
- منفی: ماژول‌های Backend API با هم deploy و scale می‌شوند.
- منفی: حفظ مرز ماژول‌ها انضباط می‌خواهد.

## انطباق

تست معماری: ماژول‌های Backend API فقط از راه interface عمومی به هم وابسته باشند.
