# ADR-002: لایه انتزاع پلتفرم (PAL) و RHI با backendهای Vulkan، Metal و D3D12

**وضعیت:** Accepted

**زمینه**

API گرافیک هر OS فرق دارد: macOS فقط Metal دارد، Linux عملاً Vulkan، و Windows هر دو Vulkan و D3D12 را دارد. پنجره، ورودی، فایل و ذخیره‌سازی امن هم در هر OS متفاوت‌اند. اگر کد بازی مستقیم به این APIها وابسته شود، portability از بین می‌رود.

گزینه‌ها:

1. فقط OpenGL: ساده است، ولی در macOS منسوخ شده.
2. فقط Vulkan، و روی macOS از راه MoltenVK.
3. یک interface انتزاعی (RHI) با backend بومی برای هر پلتفرم، و PAL روی SDL3.

**تصمیم**

گزینه ۳ را انتخاب می‌کنیم:

- `IPlatform` (پنجره، ورودی، FS، thread) با پیاده‌سازی روی **SDL3**.
- `IGraphicsDevice` (RHI) با backendهای **Vulkan** برای Windows و Linux، و **Metal** برای macOS.
- **D3D12** در فاز دوم برای Windows اضافه می‌شود.
- shaderها یک بار به HLSL نوشته می‌شوند و به SPIR-V، MSL و DXIL کامپایل می‌شوند (DXC و SPIRV-Cross).
- هر backend یک assembly جداست، مثل `Nova.Graphics.Vulkan`، و در زمان اجرا بر اساس `OperatingSystem.IsMacOS()` و قابلیت‌های GPU انتخاب می‌شود.

**پیامدها**

- مثبت: کد بازی و Renderer فقط به interface وابسته‌اند. افزودن پلتفرم جدید یعنی یک backend جدید.
- مثبت: روی macOS از MoltenVK و محدودیت‌هایش وابسته نیستیم.
- منفی: نگهداری چند backend هزینه دارد و هر قابلیت گرافیکی باید روی همه backendها تست شود.
- منفی: interface باید «کوچک‌ترین مخرج مشترک» را تعریف کند. قابلیت‌های خاص یک API از راه feature flag در دسترس‌اند.

**انطباق**

- تست معماری (NetArchTest): `Nova.Renderer` و کد بازی به هیچ assembly از جنس `Nova.Graphics.*` backend وابسته نیستند.
- CI یک matrix از سه runner دارد (windows، ubuntu و macos) که تست‌های تصویری (golden image) را اجرا می‌کند.
