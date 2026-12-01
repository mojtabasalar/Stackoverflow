# ADR-003: BepuPhysics v2 پشت interface `IPhysicsWorld`

**وضعیت:** Accepted

**زمینه**

فیزیک باید روی هر سه OS و هر دو معماری یکسان رفتار کند، و روی سرور headless هم اجرا شود.

گزینه‌ها:

- PhysX یا Jolt: native هستند، پس برای هر RID باید binary جدا build و توزیع شود.
- نوشتن موتور فیزیک اختصاصی: هزینه‌اش بالاست.
- BepuPhysics v2: تماماً #C و متن‌باز (Apache 2.0)، و با SIMD بهینه شده.

**تصمیم**

**BepuPhysics v2** را پشت interface `IPhysicsWorld` و با گام ثابت (fixed timestep) به کار می‌بریم.

**پیامدها**

- مثبت: هیچ وابستگی native ندارد، پس portability و نصب ساده می‌شوند.
- مثبت: کلاینت و سرور دقیقاً همان کد فیزیک را اجرا می‌کنند.
- منفی: نتیجه بین معماری‌های مختلف (x64 و arm64) به‌صورت bit-exact deterministic نیست. پس سرور authoritative است (ADR-006) و lockstep نداریم.
- منفی: جامعه کاربری‌اش از PhysX کوچک‌تر است.

**انطباق**

- کد بازی فقط از `Nova.Physics.Abstractions` استفاده می‌کند.
- تست قرارداد (contract test) روی هر پیاده‌سازی `IPhysicsWorld` اجرا می‌شود.
