# ADRهای ساده — NovaEngine

این ADRها با نمودارهای پوشه `C4-Simple` هماهنگ‌اند. قالب هر ADR این است: زمینه، تصمیم، پیامدها، انطباق.

| ADR | تصمیم | چالش |
|---|---|---|
| [ADR-001](ADR-001_dotnet10-everywhere.md) | .NET 10 و C# برای همه بخش‌ها | Portability |
| [ADR-002](ADR-002_platform-abstraction.md) | لایه انتزاع پلتفرم با interface | Portability |
| [ADR-003](ADR-003_service-structure.md) | ساختار سرویس‌ها: Identity جدا، یک Backend API، Game Server و یک Worker | ساختار کلی |
| [ADR-004](ADR-004_authoritative-game-server.md) | سرور بازی authoritative روی UDP | Robustness |
| [ADR-005](ADR-005_authentication-oidc.md) | احراز هویت با OpenIddict، OIDC + PKCE و توکن کوتاه‌عمر | Authentication |
| [ADR-006](ADR-006_disaster-recovery.md) | بازیابی پس از سانحه: replica در منطقه دوم و backup تغییرناپذیر | Continuity |
| [ADR-007](ADR-007_error-handling.md) | مدیریت خطا: اتصال مجدد خودکار، صف آفلاین و جداسازی خطا | Robustness |
| [ADR-008](ADR-008_installation.md) | نصب آسان: خروجی self-contained و نصب‌کننده بومی هر OS | Installability |
| [ADR-009](ADR-009_data-retention.md) | سیاست بایگانی و حذف داده با Data Lifecycle Worker | Archivability |
