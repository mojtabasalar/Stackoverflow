# ADR-018: سرویس هویت اختصاصی با OpenIddict روی OAuth 2.1 و OIDC

**وضعیت:** Accepted

**زمینه**

بازیکنان، توسعه‌دهندگان، کارکنان و ابزارهای CLI باید امن احراز هویت شوند. ورود با حساب‌های بیرونی (Google، Microsoft، Apple، Steam) هم لازم است.

گزینه‌ها:

| گزینه | مزیت | عیب |
|---|---|---|
| ساخت سامانه دست‌ساز | — | پرخطر |
| SaaS مثل Auth0 یا Entra External ID | بدون نگهداری | هزینه به ازای هر کاربر فعال، وابستگی، محل داده |
| Keycloak | کامل | Java؛ تیم .NET است |
| Duende IdentityServer | کامل | لایسنس تجاری |
| **OpenIddict** | Apache 2.0، بومی .NET | خودمان نگه‌داری می‌کنیم |

**تصمیم**

**Identity Service** را با ASP.NET Core، ASP.NET Core Identity و **OpenIddict** می‌سازیم:

- فقط flowهای OAuth 2.1:
  - Authorization Code با **PKCE (S256) اجباری** برای کلاینت‌های عمومی (Launcher، بازی، Portal).
  - **Device Authorization Grant** برای CLI و دستگاه‌های بدون مرورگر.
  - Client Credentials برای سرویس‌ها.
- implicit و password grant غیرفعال‌اند.
- ورود همیشه در **مرورگر سیستم** با loopback redirect انجام می‌شود (RFC 8252). هیچ webview تعبیه‌شده‌ای و هیچ رمزی در کلاینت بازی نیست.
- رمز عبور با **Argon2id** hash می‌شود و با فهرست رمزهای لورفته (k-anonymity) مقایسه می‌شود.
- **MFA**: TOTP و **passkey (WebAuthn)**. برای کارکنان، passkey اجباری است.
- برای عملیات حساس (حذف حساب، تغییر ایمیل) step-up MFA لازم است.
- محافظت در برابر brute force: rate limit و lockout تدریجی.

**پیامدها**

- مثبت: کنترل کامل، بدون هزینه لایسنس، و داده هویت در زیرساخت خودمان.
- منفی: مسئولیت امنیت و patch با خود ماست. pen-test سالانه لازم است.
- منفی: نیاز به تیم یا فرد مسئول امنیت هویت.

**انطباق**

- تست یکپارچگی: درخواست authorize بدون PKCE باید رد شود.
- اسکن OWASP ZAP در CI.
- pen-test سالانه.
- همه رخدادهای ورود و MFA در Audit Log ثبت می‌شوند.
