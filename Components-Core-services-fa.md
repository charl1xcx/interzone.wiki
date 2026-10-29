<div dir="rtl">

[کامپوننت‌ها](Components-fa) · [خونه](Home) · [English](Components-Core-services)

# سرویس‌های اصلی

اضافه کردن هرکدوم: [کامپوننت‌ها](Components-fa).

![تب Core services](images/comp-core-services.png)

![تنظیماتشون](images/set-core-services.png)

## سرور TURN، یعنی Coturn

تماس صوتی و تصویری رو بین کسایی که شبکه‌شون نمی‌ذاره مستقیم به هم وصل شن
رله می‌کنه (بیشتر گوشی‌هایی که با اینترنت موبایل وصلن). پیش‌فرض تیک خورده؛
بذار بمونه.

**تنظیمات:** آی‌پی عمومی (**Public IP address(es)**): آی‌پی عمومی سرورت. اگه
خالی بمونه خودش پیداش می‌کنه، که برای این کار سرور باید به اینترنت دسترسی
داشته باشه.

**پورت‌ها:** توی هر فایروالی که جلوی سروره، `3478` و `5349` (هم TCP هم UDP) و
`49152-49172/udp` رو باز کن. `z` توی Review لیستشون رو نشون می‌ده.

**بعد از دیپلوی:** کاری لازم نیست. تماس‌های Element خودشون ازش استفاده می‌کنن.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-turn.md)

## رله‌ی ایمیل، یعنی Exim

سرور باهاش ایمیل می‌فرسته: ریست پسورد، کد تأیید ثبت‌نام از MAS، خبر
پیام‌هایی که از دستت رفته.

**تنظیمات:**
- آدرس فرستنده (**Sender address**): آدرس From. خالی یعنی
  `matrix@matrix.example.org`.
- رله از یه سرور SMTP دیگه (**Relay through another SMTP server**): اینو تیک
  بزن مگه اینکه مطمئنی سرورت خودش می‌تونه ایمیل بفرسته. بیشتر VPSها پورت ۲۵
  رو بستن، و ایمیلی که مستقیم از یه سرور تازه بره می‌افته تو اسپم. بعد
  **SMTP host** و **port** (معمولاً ۵۸۷) سرویس ایمیلت رو بزن، و اگه خواست،
  **username** و **password** رو.

**بعد از دیپلوی:** توی Element از **Forgot password** استفاده کن که یه ایمیل
تستی برای خودت بیاد.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-email.md)

## سرو کردن دامنه‌ی اصلی (Serve the base domain)

برای وقتی که روی `example.org` چیز دیگه‌ای نداری: سرور اونجا هم جواب می‌ده، با
یه صفحه‌ی ساده و فایل‌های `/.well-known/matrix/…` که بقیه‌ی سرورها و اپ‌ها
دنبالشن. بدون این فایل‌ها (یا سایتی که خودش سروشون کنه) فدریشن و لاگین اپ‌ها
با `example.org` کار نمی‌کنه.

**رکورد DNS:** یه رکورد A برای خودِ `example.org` که به سرور اشاره کنه.

**بعد از دیپلوی:** آدرس `https://example.org/.well-known/matrix/server` باید
`{"m.server": "matrix.example.org:443"}` نشون بده.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-base-domain-serving.md)

## دی‌ان‌اس داینامیک (ddclient)

برای سروری که توی خونه‌ست و آی‌پیش عوض می‌شه: رکوردهای DNSت رو همیشه روی
آی‌پی جدید نگه می‌داره.

**تنظیمات:** تنظیمات سرویس‌دهنده (**Provider configuration**): مثال رو با
مشخصات سرویس DNSت عوض کن. `provider` سرور آپدیتشه، `protocol` زبونی که
باهاش حرف می‌زنه (Cloudflare و Namecheap و DuckDNS و کلی دیگه پشتیبانی
می‌شن؛ [داکیومنت ddclient](https://github.com/ddclient/ddclient) رو ببین)، و
`domain` رکوردیه که باید آپدیت بمونه. برای هر رکورد یه بلوک بذار
(`matrix.example.org` و `element.example.org` و…).

**بعد از دیپلوی:** کاری نداره؛ هر چند دقیقه آی‌پی رو چک می‌کنه.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-dynamic-dns.md)

## پستگرس بیرونی (Use external PostgreSQL)

دیتابیس Synapse رو به‌جای پستگرسی که interzone نصب می‌کنه، روی یه سرور
پستگرس که خودت داری نگه می‌داره. فقط برای کسایی که از قبل پستگرس دارن.

**تنظیمات:** **host** و **user** و **password** و **name** دیتابیس. دیتابیس و
یوزرش باید از قبل ساخته شده باشن.

**خوبه بدونی:** ابزارهای دیتابیس خودِ interzone (بکاپ، ریستور، vacuum، آپگرید
پستگرس، شل دیتابیس) فقط با دیتابیس خودش کار می‌کنن، پس Manage خاکستریشون
می‌کنه؛ بکاپ دیتابیست رو همونجا که هست بگیر.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-external-postgres.md)

## فرستادن آمار ناشناس (Report anonymous usage stats)

فقط Synapse. هر از گاهی چندتا عدد درباره‌ی سرورت برای matrix.org می‌فرسته:
دامنه‌ش، چندتا کاربر و روم داره، چندتا پیام فرستاده شده. به توسعه‌دهنده‌های
ماتریکس کمک می‌کنه؛ پیش‌فرض خاموشه. سرور باید به اینترنت دسترسی داشته باشه.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-telemetry.md)

</div>
