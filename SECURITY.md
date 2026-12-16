# Security & Privacy

## چرا اطلاعات API و دسترسی‌ها در این نمونه‌کار قرار نگرفته‌اند؟

این مخزن یک ویترین عمومی برای معرفی پروژه است. هدف آن نمایش راهکار و قابلیت‌های سیستم به مشتریان و بازدیدکنندگان است، نه انتشار دسترسی به حساب‌ها یا زیرساخت واقعی کسب‌وکار.

به همین دلیل، اطلاعات محرمانه‌ای مانند **API Key، Access Token، رمز عبور، اطلاعات ورود، آدرس خصوصی سرویس‌ها و Webhookها** عمداً در این مخزن قرار داده نشده‌اند.

انتشار این اطلاعات می‌تواند امکان دسترسی غیرمجاز به حساب‌ها، داده‌ها یا سرویس‌های متصل را فراهم کند. حذف آن‌ها یک اقدام آگاهانه برای محافظت از اطلاعات مشتریان و زیرساخت پروژه است.

## چه اطلاعاتی در تصاویر و نمونه‌های عمومی نمایش داده نمی‌شوند؟

- کلیدهای API، توکن‌ها و اطلاعات احراز هویت
- رمزهای عبور و اطلاعات ورود به حساب‌های متصل
- آدرس‌های خصوصی سرور و Webhook
- اطلاعات شخصی مشتریان و محتوای پیام‌های خصوصی
- هر داده‌ای که بتوان از آن برای شناسایی یا دسترسی به حساب‌ها و سرویس‌های واقعی استفاده کرد

## آیا نبود اطلاعات API به معنی استفاده نکردن از API است؟

خیر. پروژه برای ارتباط با سرویس‌های موردنیاز از API استفاده می‌کند؛ اما اطلاعات محرمانه اتصال باید در محیط امن اجرا پیکربندی شوند و نباید در یک مخزن عمومی GitHub منتشر شوند.

**این مخزن برای معرفی پروژه و قابلیت‌های آن است؛ اطلاعات محرمانه و دسترسی‌های عملیاتی عمداً خارج از آن نگهداری می‌شوند.**

---

# Security & Privacy

## Why are API credentials and access details not included?

This repository is a public showcase of the project. It is designed to present the solution and its capabilities—not to expose access to real business accounts or infrastructure.

For that reason, confidential information such as **API keys, access tokens, passwords, login credentials, private service addresses, and webhook URLs** is intentionally excluded.

Publishing these details could allow unauthorized access to connected accounts, data, or services. Keeping them out of this repository is a deliberate measure to protect customer information and project infrastructure.

## What is kept out of public screenshots and examples?

- API keys, access tokens, and authentication details
- Passwords and credentials for connected accounts
- Private server addresses and webhook URLs
- Customer personal information and private messages
- Any data that could identify or provide access to real accounts or services

## Does the absence of API credentials mean the project does not use APIs?

No. The project uses APIs to communicate with the required services. However, confidential connection details must be configured securely in the runtime environment and must never be published in a public GitHub repository.

**This repository showcases the project and its capabilities. Confidential credentials and operational access details are intentionally kept separate.**
