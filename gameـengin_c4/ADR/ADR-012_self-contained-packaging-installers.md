# ADR-012: توزیع self-contained برای هر RID با ReadyToRun، و نصب‌کننده بومی هر OS

**وضعیت:** Accepted

**زمینه**

بازیکن نباید .NET Runtime نصب کند. توسعه‌دهنده باید با یک دستور برای هر سه OS خروجی بگیرد.

گزینه‌ها:

- framework-dependent: کاربر باید runtime نصب کند.
- NativeAOT برای همه: با hot reload و بارگذاری پویای assembly در ادیتور ناسازگار است و trimming سخت‌گیرانه می‌خواهد.
- self-contained همراه با ReadyToRun.

**تصمیم**

بسته‌بندی بازی:

- خروجی بازی به‌صورت **self-contained** برای هر RID ساخته می‌شود: `win-x64`، `win-arm64`، `linux-x64`، `linux-arm64`، `osx-x64`، `osx-arm64`.
- ReadyToRun و trimming فعال‌اند.
- خروجی macOS یک universal binary است.
- برای ابزار و سرور بازی، NativeAOT اختیاری است، به شرطی که بازی از بارگذاری پویا استفاده نکند.

نصب‌کننده‌ها:

| OS | قالب |
|---|---|
| Windows | MSIX + winget |
| macOS | ‏`.pkg` امضا و notarize شده + Homebrew cask |
| Linux | Flatpak (Flathub) + AppImage |

SDK موتور:

- به‌صورت بسته‌های NuGet (`Nova.*`) همراه با قالب `dotnet new` منتشر می‌شود.
- CLI یک dotnet global tool است (`dotnet tool install -g nova`).

**پیامدها**

- مثبت: نصب بدون پیش‌نیاز.
- مثبت: هر نسخه بازی runtime خودش را دارد و به‌روزرسانی سیستمی آن را خراب نمی‌کند.
- منفی: حجم بسته بزرگ‌تر است (حدود ۳۰ تا ۷۰ مگابایت اضافه).
- منفی: وصله امنیتی runtime یعنی build و انتشار دوباره بازی.

**انطباق**

- pipeline انتشار روی هر RID یک smoke test اجرا می‌کند: نصب روی VM تمیز، اجرا و بستن.
- معیار: نصب و اجرای اول در کمتر از ۵ دقیقه، بدون هیچ پیش‌نیاز دستی.
