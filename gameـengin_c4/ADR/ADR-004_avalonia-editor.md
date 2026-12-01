# ADR-004: ادیتور با Avalonia UI

**وضعیت:** Accepted

**زمینه**

ادیتور باید روی هر سه OS اجرا شود.

گزینه‌ها:

- WPF: فقط روی Windows اجرا می‌شود.
- .NET MAUI: از Linux پشتیبانی رسمی ندارد.
- Electron یا Blazor Hybrid: سنگین است و viewport گرافیکی را به interop پیچیده‌ای وادار می‌کند.
- Avalonia: پشتیبانی کامل از سه OS، الگوی MVVM، و امکان میزبانی surface بومی.

**تصمیم**

ادیتور و Launcher را با **Avalonia UI** می‌سازیم. viewport صحنه یک native control است که swapchain همان RHI را میزبانی می‌کند.

**پیامدها**

- مثبت: یک codebase برای UI روی هر سه OS.
- مثبت: تیم با XAML و MVVM آشناست.
- منفی: برای ابزارهای پیچیده (مثل node graph) کنترل آماده کمتری نسبت به WPF وجود دارد.

**انطباق**

- UI test (Avalonia.Headless) در CI روی هر سه OS اجرا می‌شود.
