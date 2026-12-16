# Case Study — Mahland

## Business context

Mahland is a women's clothing outlet that uses Instagram to present products and interact with potential customers.

## Challenge

Responding to repeated keyword-based comments manually can create operational overhead. The business needs a repeatable way to trigger a prepared Instagram message from selected post interactions.

## Implemented solution

A dedicated Mahland workspace was configured in the Instagram automation panel. The operator can prepare campaigns for selected posts or reels, define a trigger keyword, configure the response message, and enable an optional follow-related step where supported by the connected integration.

## Operator workflow

1. Sign in to the administration panel.
2. Select the Mahland workspace.
3. Open campaign management.
4. Create or edit a campaign.
5. Configure the Instagram content reference, keyword, and message.
6. Review the settings and activate or pause the campaign as needed.

## Technical implementation

- Dedicated workspace configuration.
- Campaign management through the web panel.
- External Instagram integration through BoxAPI.
- n8n workflow orchestration.
- Database-backed application configuration.

## Evidence

The main README contains the ordered screenshots of the login screen, workspace selection, dashboard, campaign list, campaign creation screen, and n8n workflow.

## Scope and claims

The campaign flow was tested by the developer. This case study does not claim a specific increase in sales, conversion rate, response time, or revenue because no independently verified business metrics are being published.


---

# نسخه فارسی — مطالعه موردی ماهلند

## معرفی کسب‌وکار

ماهلند یک فروشگاه پوشاک زنانه است که از اینستاگرام برای معرفی محصولات و ارتباط با مشتریان بالقوه استفاده می‌کند.

## مسئله

پاسخ‌دادن دستی به کامنت‌های تکراری که یک کلمه یا درخواست مشخص دارند، می‌تواند وقت‌گیر باشد. کسب‌وکار به روشی منظم نیاز دارد تا با ثبت یک کامنت مشخص زیر پست‌های منتخب، پیام از پیش تعیین‌شده برای کاربر ارسال شود.

## راه‌حل پیاده‌سازی‌شده

برای ماهلند یک فضای کاری مستقل در پنل اتوماسیون اینستاگرام ایجاد شد. مدیر می‌تواند برای پست یا ریل موردنظر کمپین بسازد، کلمه کلیدی را مشخص کند، متن پیام را بنویسد و در صورت پشتیبانی سرویس اتصال، مرحله اختیاری بررسی فالو را فعال کند.

## روند استفاده مدیر

1. ورود به پنل مدیریت
2. انتخاب فضای کاری ماهلند
3. ورود به بخش مدیریت کمپین‌ها
4. ساخت یا ویرایش کمپین
5. ثبت محتوای هدف، کلمه کلیدی و متن پیام
6. بررسی تنظیمات و فعال یا متوقف کردن کمپین

## بخش‌های فنی

- فضای کاری اختصاصی برای ماهلند
- مدیریت کمپین از طریق پنل وب
- اتصال عملیات اینستاگرام از طریق BoxAPI
- هماهنگی مراحل اتوماسیون با n8n
- ذخیره تنظیمات برنامه در پایگاه داده

## مستندات تصویری

در فایل README اصلی، تصاویر مراحل ورود، انتخاب فضای کاری، داشبورد، فهرست کمپین‌ها، فرم ساخت کمپین و گردش‌کار n8n به ترتیب قرار می‌گیرند.

## محدوده و شفافیت ادعاها

جریان کمپین توسط توسعه‌دهنده آزمایش شده است. به دلیل منتشر نشدن آمار تجاری مستقل و قابل‌راستی‌آزمایی، در این نمونه‌کار ادعایی درباره افزایش فروش، نرخ تبدیل، درآمد یا میزان صرفه‌جویی در زمان مطرح نمی‌شود.
