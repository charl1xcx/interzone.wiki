<div dir="rtl">

[کامپوننت‌ها](Components-fa) · [خونه](Home) · [English](Components-Bots)

# بات‌ها

حساب‌هایی روی سرورت که یه کاری می‌کنن: با هوش مصنوعی جواب می‌دن، یادت
می‌ندازن، هلپ‌دسک راه میندازن، اسپمرها رو بیرون نگه می‌دارن.

اضافه کردن هرکدوم: [کامپوننت‌ها](Components-fa).

![تب Bots](images/comp-bots.png)

![تنظیماتشون](images/set-bots.png)

بات‌ها هم مثل بریج‌ها روی دامنه‌ی اصلیت هستن: `@baibot:example.org`، نه
`…:matrix.example.org`. پسورد بات‌ها خودش ساخته می‌شه؛ `ctrl+r` توی Settings
نشونشون می‌ده.

**گرفتن توکن یه بات**، که بعضیاشون می‌خوان: (بعد از اولین دیپلوی) با Manage ›
**Add a user** (`a`) حسابش رو بساز، توی Element باهاش وارد شو (یه پنجره‌ی
خصوصی مرورگر کمک می‌کنه)، توکن رو از **Settings › Help & About › Advanced ›
Access Token** کپی کن، بعد پنجره رو **بدون Sign out** ببند: Sign out توکن رو
باطل می‌کنه. Draupnir استثناست؛ پایین‌تر رو ببین.

## بات هوش مصنوعی (baibot)

با مدل‌های هوش مصنوعی (OpenAI، Anthropic، Groq، Mistral، یه Ollama محلی و…)
توی هر رومی چت کن: متن، عکس، صدا به متن و برعکس.

**بات:** `@baibot:example.org`

**تنظیمات:** یه **bot password**، **recovery passphrase** و دوتا
**encryption key**، که همه خودشون ساخته می‌شن؛ نگهشون دار، دیتای رمزدار بات
لازمشون داره.

**استفاده:** بات رو به یه روم دعوت کن؛ خودش رو معرفی می‌کنه. بفرست `!bai help`.
قبل از اینکه بتونه جواب بده، ادمینش (حساب ادمین خودت) باید یه **agent** اضافه
کنه: یه سرویس هوش مصنوعی با کلید API خودت. بفرست `!bai agent` و دنبال بات
برو؛ [راهنمای agentها](https://github.com/etkecc/baibot/blob/main/docs/agents.md)
سرویس‌ها رو لیست کرده. پیش‌فرض همه‌ی کاربرهای سرورت می‌تونن ازش استفاده کنن.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bot-baibot.md) ·
[داکیومنت baibot](https://github.com/etkecc/baibot/tree/main/docs)

## بات یادآوری (matrix-reminder-bot)

**بات:** `@bot.matrix-reminder-bot:example.org`

**تنظیمات:** یه **bot password** (خودش ساخته می‌شه) و منطقه‌ی زمانیت
(**timezone**)، مثلاً `Asia/Tehran`.

**استفاده:** باهاش چت رو شروع کن، یا به یه روم دعوتش کن، و بفرست
`!remindme in 2 hours; call mum`. `!help reminders` بقیه رو لیست می‌کنه، با
یادآوری‌های تکراری و آلارم.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bot-matrix-reminder-bot.md)

## خونه‌ی پلاگین‌ها (maubot)

یه خونه برای بات‌های پلاگینی: تاس، نظرسنجی، RSS، ترجمه، گیت‌هاب، کارما و
[کلی دیگه](https://plugins.mau.bot).

**تنظیمات:**
- پسورد بات (**Bot password**): برای حسابش `@bot.maubot:example.org`، خودش
  ساخته می‌شه.
- ادمین‌های پنل (**Management UI admins**): کسایی که می‌تونن وارد رابط وب
  بشن، به شکل `- username: password`. `CHANGE_ME` رو **حتماً** به یه پسورد
  واقعی عوض کن.

**استفاده:** آدرس `https://matrix.example.org/_matrix/maubot/` رو باز کن و با
همون یوزرنیم و پسورد وارد شو. بعد:\
۱. بخش **Clients**، +: حساب ماتریکسی که بات به اسمش حرف می‌زنه.
`@bot.maubot` با توکنش (بالا رو ببین) آماده‌ست.\
۲. بخش **Plugins**، +: فایل `.mbp` یه پلاگین رو آپلود کن.\
۳. بخش **Instances**، +: یه کلاینت و یه پلاگین رو با هم بذار. بات همینه.\
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bot-maubot.md) ·
[داکیومنت maubot](https://docs.mau.fi/maubot/usage/basic.html)

## هلپ‌دسک با Honoroit

آدم‌ها به بات پیام می‌دن؛ هر گفتگو یه ترد توی روم تیمت می‌شه، و جواب‌های تیمت
برمی‌گرده به خودشون.

**تنظیمات:**
- پسورد بات (**Bot password**): خودش ساخته می‌شه.
- آیدی روم هلپ‌دسک (**Helpdesk room ID**): اول روم تیم رو بساز، بعد آیدیش رو از
  **Room settings › Advanced** کپی کن (شبیه `!abc123:example.org`ـه).

**استفاده:** `@honoroit:example.org` رو به اون روم دعوت کن. هرکی به بات پیام
بده یه ترد اونجا باز می‌کنه. `!ho help` دستورها رو لیست می‌کنه.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bot-honoroit.md)

## بات مدیریت Draupnir

یه بات مدیریت: اسپمرها رو یه‌جا از همه‌ی روم‌هات بن می‌کنه، لیست‌های بن
کامیونیتی رو دنبال می‌کنه، و محافظت‌هایی داره مثل قفل کردن روم وقتی یهو کلی
حساب میان توش.

حساب و توکن لازم داره، پس **بعد از اولین دیپلوی** اضافه‌ش کن:

۱. از Manage › **Add a user** (`a`): `bot.draupnir`، ادمین نه.\
۲. توکنش رو با curl بگیر، **نه از Element** (Draupnir توکنی که با رمزنگاری
سروکار داشته رو قبول نمی‌کنه). روی کامپیوترت:

<div dir="ltr">

```sh
curl -X POST https://matrix.example.org/_matrix/client/v3/login \
  -d '{"type":"m.login.password","identifier":{"type":"m.id.user","user":"bot.draupnir"},"password":"THE_PASSWORD"}'
```

</div>

مقدار `access_token` رو از جواب کپی کن.\
۳. تیک **Draupnir** رو بزن و **Initial manager MXID** (خودت،
`@admin:example.org`) و **Bot access token** رو پر کن. دیپلوی کن.

**استفاده:** بات یه **management room** می‌سازه و دعوتت می‌کنه؛ از اونجا بهش
دستور می‌دی. برای هر رومی که می‌خوای ازش محافظت کنه: بات رو دعوت کن، بکنش
**Administrator**، و توی روم مدیریت بفرست `!draupnir rooms add !ROOMID:example.org`.
یه لیست بن کامیونیتی رو با `!draupnir watch #community-moderation-effort-bl:neko.dev`
دنبال کن؛ بن کردن با `!draupnir ban @spammer:example.com my-bans spam`ـه (بعد
از `!draupnir list create my-bans my-bans-bl`). بقیه‌ش توی `!draupnir help`.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bot-draupnir.md) ·
[داکیومنت Draupnir](https://the-draupnir-project.github.io/draupnir-documentation/)

## دراپنیر برای همه (Draupnir for all، D4A)

دراپنیر به شکل سرویس: یه نصب به هر کامیونیتی که بخواد یه Draupnir جدا می‌ده.
هنوز آلفاست؛ برای یه کامیونیتی، همون Draupnir ساده‌تره.

**تنظیمات:** **Initial manager MXID**: خودت.

**استفاده:** بات دعوتت می‌کنه به روم ادمینش. به یکی اجازه بده با
`/plain !admin allow @alice:example.org` (یا `@*:example.org` برای همه‌ی
کاربرهات)، بعد با `!admin provision @alice:example.org` یه بات بهش بده.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-appservice-draupnir-for-all.md)

## بات مدیریت Mjolnir

بات مدیریت قدیمی‌تری که Draupnir ازش دراومده. برای سرور جدید Draupnir رو
بردار.

**تنظیمات:**
- توکن بات (**Bot access token**): با **Add a user** حساب `bot.mjolnir` رو بساز و
  توکنش رو مثل بالا بگیر.
- آیدی روم مدیریت (**Management room ID**): یه روم خصوصی بساز، بات رو دعوت کن، و
  آیدی روم رو از **Room settings › Advanced** کپی کن.

**استفاده:** توی روم مدیریت، `!mjolnir help`. توی روم‌هایی که ازشون محافظت
می‌کنه بات رو Administrator کن.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bot-mjolnir.md) ·
[شروع سریع Mjolnir](https://github.com/matrix-org/mjolnir#quickstart-guide)

## بات مدیریت Meowlnir

یه بات مدیریت از سازنده‌های mautrix که همون لیست‌های بن Draupnir و Mjolnir رو
می‌خونه، و می‌ذاره لیست خودت به لیست کامیونیتی بچربه.

**تنظیمات:** بات‌ها (**Bots**): مثالش یه بات `@meowlnir_bot` و روم مدیریتش رو
می‌سازه و حساب ادمینت رو اونجا دعوت می‌کنه؛ می‌تونه همونجوری بمونه.

**استفاده:** دعوت رو قبول کن. توی روم مدیریت،
`!lists subscribe #community-moderation-effort-bl:neko.dev cme` یه لیست بن رو
دنبال می‌کنه. برای محافظت از یه روم، بات رو دعوت کن، پاور لول **100** بهش بده،
بعد بفرست `!rooms protect !ROOMID:example.org`.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bot-meowlnir.md) ·
[داکیومنت Meowlnir](https://docs.mau.fi/meowlnir/)

## فرم سایت با Buscarron

چیزی که آدم‌ها از طریق یه فرم توی سایتت می‌فرستن رو توی یه روم ماتریکس پست
می‌کنه.

**رکورد DNS:** `buscarron.example.org`.

**تنظیمات:**
- پسورد بات (**Bot password**): خودش ساخته می‌شه.
- فرم‌ها (**Forms**): برای هر فرم یه بلوک. `name` آدرس فرمه
  (`https://buscarron.example.org/contact`)، `room` آیدی رومی که توش پست
  می‌کنه، `redirect` جایی که بازدیدکننده بعدش می‌ره.

**استفاده:** `@bot.buscarron:example.org` رو به روم دعوت کن، و فرمت رو بهش وصل
کن: `<form method="POST" action="https://buscarron.example.org/contact">`.
هرکی صفحه‌ی اصلیش رو باز کنه یا به فرم اشتباه پست کنه رو بن می‌کنه، که اسپم
نیاد؛ اینطوری تستش نکن.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bot-buscarron.md)

</div>
