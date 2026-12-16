# Campaign Automation Flow

## Overview

The automation is designed around a keyword-triggered interaction on a configured Instagram post or reel. The administration panel stores the campaign configuration, while n8n coordinates the execution path through the connected integration.

## Typical interaction

```mermaid
flowchart TD
    A[Instagram comment received] --> B{Matches configured keyword?}
    B -- No --> Z[No campaign action]
    B -- Yes --> C[Resolve matching campaign and workspace]
    C --> D[Send configured private reply or message]
    D --> E{Follow-check enabled?}
    E -- No --> H[Send campaign response]
    E -- Yes --> F[Guide user through follow step]
    F --> G{Follow condition satisfied?}
    G -- No --> F
    G -- Yes --> H
    H --> I[End]
```

This is a simplified logical representation. Exact node behavior, event subscriptions, retry rules, and provider-specific request details depend on the deployed workflow version and integration capabilities.

## Campaign lifecycle

1. **Draft** — campaign details can be prepared and reviewed.
2. **Active** — campaign is enabled for the configured interaction.
3. **Paused** — campaign is retained but should not process new interactions.

## Important operational constraints

- Instagram automation depends on the connected account type, permissions, app configuration, and current Meta platform rules.
- Private replies and follow-related checks may have provider-specific restrictions.
- Rate limits, duplicate events, delayed webhooks, and temporary API errors must be considered in production.
- A workflow should be tested with the actual connected business account before being enabled for customers.
- Sensitive payloads and personal data should not be written to public logs or repository examples.

## Idempotency and reliability

A production-grade implementation should identify incoming events and avoid processing the same comment repeatedly. Retries should be bounded and should distinguish transient failures from permanent validation or permission errors.

## What is intentionally not published

This repository does not include live webhook URLs, access tokens, API keys, raw customer payloads, or unredacted production workflow exports.


---

# توضیحات فارسی

## نمای کلی فرایند

این اتوماسیون بر اساس کامنتی اجرا می‌شود که زیر یک پست یا ریل مشخص اینستاگرام ثبت شده و کلمه کلیدی کمپین را در بر دارد. تنظیمات کمپین در پنل مدیریت ذخیره می‌شود و n8n مراحل اجرای آن را از طریق سرویس اتصال هماهنگ می‌کند.

## مراحل معمول اجرای کمپین

1. کاربر زیر پست یا ریل تعیین‌شده کامنت می‌گذارد.
2. سیستم بررسی می‌کند که آیا متن کامنت با کلمه کلیدی کمپین مطابقت دارد یا خیر.
3. در صورت تطبیق، کمپین و فضای کاری مربوط به آن شناسایی می‌شود.
4. پیام خصوصی یا پاسخ تنظیم‌شده برای کاربر ارسال می‌شود.
5. اگر گزینه بررسی فالو فعال باشد، کاربر وارد مرحله راهنمایی و بررسی فالو می‌شود.
6. پس از برقرار بودن شرط موردنظر، پیام نهایی کمپین ارسال می‌شود.

این نمودار یک نمایش ساده از منطق کلی است. جزئیات اجرایی به نسخه گردش‌کار، امکانات سرویس اتصال، مجوزهای حساب و محدودیت‌های پلتفرم وابسته است.

## وضعیت‌های کمپین

- **پیش‌نویس (Draft):** کمپین در حال آماده‌سازی است و هنوز برای اجرا فعال نشده است.
- **فعال (Active):** کمپین برای تعامل تعریف‌شده فعال است.
- **متوقف (Paused):** تنظیمات کمپین حفظ می‌شود، اما اجرای تعامل‌های جدید آن متوقف خواهد بود.

## نکات اجرایی مهم

- اجرای اتوماسیون به نوع حساب اینستاگرام، سطح دسترسی‌ها و قوانین جاری Meta بستگی دارد.
- ارسال پاسخ خصوصی و بررسی فالو ممکن است محدودیت‌های اختصاصی سرویس اتصال داشته باشد.
- محدودیت تعداد درخواست‌ها، رویدادهای تکراری، تأخیر وب‌هوک و خطاهای موقت API باید در محیط عملیاتی در نظر گرفته شوند.
- پیش از فعال‌سازی برای مشتری، گردش‌کار باید با حساب واقعی و متصل همان کسب‌وکار آزمایش شود.
- اطلاعات شخصی کاربران و داده‌های محرمانه نباید در گزارش‌های عمومی یا نمونه‌های مخزن قرار بگیرند.

## جلوگیری از پردازش تکراری و پایداری

در یک پیاده‌سازی عملیاتی، رویدادهای ورودی باید شناسه‌گذاری شوند تا یک کامنت چند بار پردازش نشود. تلاش مجدد نیز باید محدود باشد و خطاهای موقت از خطاهای دائمی مانند ورودی نامعتبر یا نداشتن مجوز تفکیک شوند.

## چه اطلاعاتی منتشر نشده است؟

آدرس وب‌هوک فعال، توکن دسترسی، کلید API، داده خام مشتریان و خروجی خام گردش‌کارهای عملیاتی در این مخزن قرار نمی‌گیرند.
