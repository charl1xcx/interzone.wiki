<div dir="rtl">

[کامپوننت‌ها](Components-fa) · [خونه](Home) · [English](Components-Calls-and-extras)

# تماس و بقیه

تماس گروهی، جلسه‌ی تصویری، سند مشترک، نوتیفیکیشن بدون گوگل، و چندتا ابزار
تخصصی.

اضافه کردن هرکدوم: [کامپوننت‌ها](Components-fa).

![تب Calls & extras](images/comp-calls-extras.png)

![تنظیماتشون](images/set-calls-extras.png)

## تماس با Element Call

تماس صوتی و تصویری گروهی که توی خود ماتریکسه، و تماس‌های **Element X** روی
گوشی. LiveKit، سرور مدیایی که تماس‌ها ازش رد می‌شن، رو هم با خودش میاره. جزو
پریست Friends & family‌ه.

**رکورد DNS:** `call.element.example.org`.

**پورت‌ها:** جدا از پورت‌های Coturn، مال LiveKit: `7881/tcp`، `7882/udp`،
`3479/udp`، `5350/tcp` و `30000-30020/udp`. `z` توی Review لیستشون رو نشون
می‌ده.

**بعد از دیپلوی:** توی Element Web یا Element X، توی هر رومی یه تماس شروع کن
(دکمه‌ی دوربین یا تلفن). جدا هم روی `https://call.element.example.org` کار
می‌کنه.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-element-call.md)

## پشته‌ی Matrix RTC

همون LiveKit و سرویس لاگینش، بدون اپ وب Element Call: تماس توی Element Web و
Element X (که Element Call رو توی خودشون دارن) کار می‌کنه، فقط از صفحه‌ی جدای
`call.element` نه. یا این رو بردار **یا** Element Call رو.

**پورت‌ها:** همون پورت‌های LiveKit بالا.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-matrix-rtc.md)

## جیتسی (Jitsi Meet)

جلسه‌ی تصویری توی مرورگر، برای کسایی هم که حساب ماتریکس ندارن.

**رکورد DNS:** `jitsi.example.org`. **پورت‌ها:** `z` توی Review اونایی که لازم
داره رو نشون می‌ده (مهم‌تر از همه UDP `10000`).

**بعد از دیپلوی:** آدرس `https://jitsi.example.org` رو باز کن و یه جلسه شروع
کن، یا توی یه روم Element Web که بیشتر از دو نفر عضوشن تماس بگیر: Element برای
این کار از جیتسی خودت استفاده می‌کنه. تا وقتی احراز هویت جیتسی رو روشن نکردی
هرکی لینک رو داشته باشه می‌تونه جلسه راه بندازه (داکیومنت رو ببین؛ خط‌هاش
توی Settings زیر **Advanced** می‌رن).
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-jitsi.md)

## سند مشترک با Etherpad

سندهایی که چند نفر با هم همزمان توشون می‌نویسن، و می‌تونی توی یه روم پینشون
کنی.

**رکورد DNS:** `etherpad.example.org`.

**بعد از دیپلوی:** روی `https://etherpad.example.org` یه پد بساز، آدرسش رو کپی
کن، و توی یه روم Element بفرست `/addwidget THE_ADDRESS`. توی **Widgets** روم،
سمت راست، نشون داده می‌شه.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-etherpad.md)

## کامنت با Cactus Comments

یه بخش کامنت برای سایتت که توی روم‌های ماتریکس نگه داشته می‌شه، پس هرکی با
هر حساب ماتریکسی می‌تونه کامنت بذاره.

**بعد از دیپلوی:**\
۱. با `@bot.cactusbot:example.org` چت رو شروع کن و بفرست `register MYSITE` (هر
اسمی). بات دعوتت می‌کنه به یه روم مدیریت.\
۲. توی سایتت اینو بذار:

<div dir="ltr">

```html
<script type="text/javascript" src="https://matrix.example.org/cactus-comments/cactus.js"></script>
<link rel="stylesheet" href="https://matrix.example.org/cactus-comments/style.css" type="text/css">
<div id="comment-section"></div>
<script>
initComments({
  node: document.getElementById("comment-section"),
  defaultHomeserverUrl: "https://matrix.example.org:8448",
  serverName: "example.org",
  siteName: "MYSITE",
  commentSectionId: "1"
})
</script>
```

</div>

به هر صفحه یه `commentSectionId` جدا بده.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-cactus-comments.md)

## واسطه‌ی Pantalaimon

یه واسطه که به بات‌ها و برنامه‌هایی که رمزنگاری بلد نیستن اجازه می‌ده توی
روم‌های رمزدار بخونن و بنویسن. فقط از داخل سرور در دسترسه؛ فقط وقتی لازمه که
داکیومنت یه بات بخوادش.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-pantalaimon.md)

## پوش‌گیت‌وی Sygnal

نوتیفیکیشن برای اپ گوشی‌ای که **خودت می‌سازی**. اپ‌های منتشرشده (Element،
FluffyChat و…) از گیت‌وی سازنده‌هاشون استفاده می‌کنن؛ این فقط برای اپ خودته با
کلیدهای Firebase و اپل خودت.

**رکورد DNS:** `sygnal.example.org`.

**تنظیمات:** اپ‌ها (**Apps**): برای هر app ID یه بلوک، با نوعش (`gcm` برای
اندروید، `apns` برای iOS) و کلیدهاش، مثل
[راهنمای Sygnal برای سازنده‌های اپ](https://github.com/element-hq/sygnal/blob/main/docs/applications.md).
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-sygnal.md)

## سرور پوش ntfy

نوتیفیکیشن روی اندروید **بدون سرویس‌های گوگل**: جایی که گوگل فیلتره، یا روی
گوشی‌هایی که گوگل ندارن، اپ‌های ماتریکس نمی‌تونن با گوگل بیدارت کنن، ولی با
ntfy خودت (UnifiedPush) می‌تونن. روی آیفون کمکی نمی‌کنه.

**رکورد DNS:** `ntfy.example.org`.

**بعد از دیپلوی،** روی هر گوشی اندرویدی:\
۱. اپ **ntfy** رو نصب کن (از F-Droid یا Google Play) و توی تنظیماتش سرور
پیش‌فرض رو بذار `https://ntfy.example.org`.\
۲. بعد توی اپ ماتریکس:

- اپ **FluffyChat:** کاری نمی‌خواد؛ خودش ntfy رو پیدا می‌کنه.
- اپ **Element (اپ قدیمی اندروید):** **Settings › Notifications › Notification
  method › ntfy**.
- اپ **SchildiChat:** **Settings › Notifications**، گزینه‌ی **UnifiedPush: Force
  custom push gateway** رو روشن کن، بعد **Re-register push distributor**.

اگه پرسید *FCM Fallback or ntfy*، ntfy رو انتخاب کن.

بخش **Alerts** خود interzone هم می‌تونه به یه تاپیک ntfy بفرسته:
`https://ntfy.example.org/my-alerts`.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-ntfy.md)

## کورپورال (Matrix Corporal)

فقط Synapse، نه با MAS، پیشرفته. کاربرها و روم‌هات رو از روی یه فایل سیاست
اداره می‌کنه: کی وجود داره، توی کدوم روم‌هاست، اجازه‌ی چه کاری داره. برای
شرکت‌هایی که حساب‌ها رو یه جا مدیریت می‌کنن؛ اگه مطمئن نیستی، لازمش نداری.

**تنظیمات:** رمز مشترک (**Shared secret**، خودش ساخته می‌شه) و منبع سیاست
(**Policy provider**): سیاست از کجا بیاد؛ پیش‌فرض
`/etc/matrix-corporal/policy.json` رو می‌خونه، که خودت مثل
[داکیومنت Corporal](https://github.com/devture/matrix-corporal/blob/main/docs/README.md)
می‌نویسیش.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-matrix-corporal.md)

</div>
