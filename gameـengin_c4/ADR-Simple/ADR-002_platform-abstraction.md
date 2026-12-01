# ADR-002: لایه انتزاع پلتفرم با interface

**وضعیت:** Accepted  
**چالش مرتبط:** Portability

## زمینه

API گرافیک و امکانات هر OS فرق دارد: macOS فقط Metal دارد، Linux عملاً Vulkan، و Windows هر دو Vulkan و D3D12. ذخیره امن توکن هم در هر OS متفاوت است.

گزینه‌ها:

1. شرط `if (OS)` در کل کد.
2. فقط OpenGL، که در macOS منسوخ شده.
3. interface مشترک با یک پیاده‌سازی برای هر OS.

## تصمیم

گزینه ۳ را انتخاب می‌کنیم:

- interfaceها: `IGraphicsDevice`، `IPhysicsWorld` و `ISecureTokenStore`.
- پیاده‌سازی‌ها: Vulkan و Metal برای گرافیک، BepuPhysics (تماماً #C) برای فیزیک، و DPAPI، Keychain و libsecret برای ذخیره امن توکن.
- `PlatformServicesFactory` هنگام اجرا پیاده‌سازی درست را انتخاب می‌کند. هر پیاده‌سازی یک بسته NuGet جداست.

(نمودار C4_Code)

## پیامدها

- مثبت: کد بازی فقط به interface وابسته است؛ پلتفرم جدید یعنی یک assembly جدید.
- منفی: نگهداری چند پیاده‌سازی و تست هر کدام.

## انطباق

تست معماری: کد بازی نباید به assemblyهای پیاده‌سازی وابسته باشد.
