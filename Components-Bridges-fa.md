<div dir="rtl">

[مؤلفه‌ها](Components-fa) · [خانه](Home) · [English](Components-Bridges)

# بریج‌ها

بریج، گفتگوهای شما در یک شبکه‌ی دیگر را به اتاق‌های ماتریکس می‌آورد: گفتگوهای
تلگرام یا واتس‌اپ خود را از درون Element می‌خوانید و پاسخ می‌دهید و طرف مقابل
پیام شما را از حساب خودتان در همان شبکه دریافت می‌کند.

روش افزودن هر یک: [مؤلفه‌ها](Components-fa). پیش‌تنظیم **Bridge hub** در مرحله‌ی
Homeserver، تلگرام، واتس‌اپ، سیگنال و دیسکورد را همراه با رمزنگاری و دابل پاپت
انتخاب می‌کند.

![زبانه‌ی Bridges](images/comp-bridges.png)

![تنظیمات آن‌ها](images/set-bridges.png)

## نحوه‌ی کار همه‌ی بریج‌ها

هیچ‌یک به رکورد DNS نیاز ندارند. پس از استقرار:

۱. در Element با ربات بریج **گفتگو را آغاز کنید**؛ نشانی هر یک در ادامه آمده
است، برای نمونه `@telegrambot:example.org`. روی دامنه‌ی اصلی شما، نه `matrix.`.\
۲. فرمان `login` را بفرستید و دستورالعمل ربات را دنبال کنید. ورود در هر شبکه
متفاوت است: یک کد QR برای اسکن با برنامه‌ی تلفن همراه، کدی که با پیامک ارسال
می‌شود، یا کوکی‌هایی که از مرورگر کپی می‌کنید.\
۳. گفتگوهای شما به‌صورت اتاق، هر یک با یک دعوت، نمایش داده می‌شوند. گفتگوهای
جدید با رسیدن پیام‌ها اضافه می‌شوند.

برای دیدن فرمان‌های هر ربات، `help` را برای آن بفرستید. اگر از حساب خارج شدید،
دوباره `login` را بفرستید.

بریج می‌تواند هر آنچه را منتقل می‌کند بخواند و اطلاعات ورود آن روی سرور شما
ذخیره می‌شود. تنها حساب کسانی را بریج کنید که با آن موافق‌اند.

## تنظیمات مشترک همه‌ی بریج‌ها

گزینه‌ی **Appservice Double Puppet** ([احراز هویت](Components-Authentication-fa)):
آن را همراه با هر بریجی انتخاب کنید. بدون آن، آنچه در برنامه‌ی تلگرام می‌نویسید
در ماتریکس به نام شخص دیگری نمایش داده می‌شود.

### رمزنگاری بریج (Bridge encryption، همه‌ی بریج‌ها)

به بریج‌های mautrix اجازه می‌دهد به اتاق‌های رمزنگاری‌شده بپیوندند و اتاق‌هایی را
که می‌سازند رمزنگاری می‌کند. پیام‌ها پیش از ارسال به شبکه‌ی دیگر، روی سرور شما
توسط بریج رمزگشایی می‌شوند (این امر اجتناب‌ناپذیر است)، اما میان برنامه‌های شما
و سرور رمزنگاری‌شده باقی می‌مانند. پیشنهاد می‌شود.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-bridges.md#enable-encryption-optional)

### حالت رله (Bridge relay mode، همه‌ی بریج‌ها)

به کسانی که وارد بریج نشده‌اند اجازه می‌دهد در یک گروه بریج‌شده گفتگو کنند: حساب
یکی از اعضای واردشده، پیام‌های آن‌ها را با نامشان در ابتدای پیام ارسال می‌کند.
آن عضو در اتاق `!tg set-relay` را می‌فرستد (با پیشوند همان بریج: `!wa`،
`!signal`، `!discord` و…)؛ `!tg unset-relay` آن را متوقف می‌کند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-bridges.md#enable-relay-mode-optional)

---

## تلگرام (mautrix)

**ربات:** `@telegrambot:example.org`

**تنظیمات:** **Telegram API ID** و **API hash**. آن‌ها را یک بار دریافت کنید: در
[my.telegram.org](https://my.telegram.org) با شماره‌ی تلفن خود وارد شوید، **API
development tools** را باز کنید، یک نام دلخواه برای برنامه وارد کنید و `api_id`
و `api_hash` را کپی کنید.

**ورود:** فرمان `login`، سپس شماره‌ی تلفن خود با پیش‌شماره‌ی کشور، و سپس کدی را
که تلگرام برایتان می‌فرستد ارسال کنید (و اگر دارید، گذرواژه‌ی تأیید دومرحله‌ای).
گروه‌ها و گفتگوهای شما به اتاق تبدیل می‌شوند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-telegram.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/telegram/authentication.html)

## واتس‌اپ (mautrix)

**ربات:** `@whatsappbot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login qr` را بفرستید و کد را با واتس‌اپ تلفن خود اسکن کنید:
**Settings › Linked devices › Link a device**. گفتگوهای اخیر حدود یک دقیقه بعد
نمایش داده می‌شوند.

تلفن شما باید هر از گاهی آنلاین شود: اگر ۱۴ روز خاموش بماند، واتس‌اپ اتصال بریج
را قطع می‌کند. ربات پس از ۱۲ روز به شما هشدار می‌دهد.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-whatsapp.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/whatsapp/authentication.html)

## سیگنال (mautrix)

**ربات:** `@signalbot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login` را بفرستید و کد QR را با سیگنال تلفن خود اسکن کنید:
**Settings › Linked devices › Link new device**. گفتگوها با رسیدن پیام‌ها نمایش
داده می‌شوند؛ سیگنال هرگز پیام‌های قدیمی را منتقل نمی‌کند، بنابراین تاریخچه‌ای
وجود ندارد.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-signal.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/signal/authentication.html)

## دیسکورد (mautrix)

گزینه‌ی مناسب برای حساب دیسکورد شخصی شما.

**ربات:** `@discordbot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login qr` را بفرستید و کد را با برنامه‌ی دیسکورد تلفن همراه
اسکن کنید (**Settings › Scan QR Code**). ابتدا پیام‌های خصوصی نمایش داده می‌شوند.
برای سرورها («گیلدها»)، `guilds status` را بفرستید تا فهرست آن‌ها را ببینید و
برای هر یک که می‌خواهید `guilds bridge ID` را؛ با افزودن `--entire` همه‌ی اتاق‌های
آن یک‌جا ساخته می‌شوند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-discord.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/discord/authentication.html)

## اسلک (mautrix)

**ربات:** `@slackbot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login` را بفرستید و دستورالعمل ربات را دنبال کنید: در مرورگر
وارد فضای کاری اسلک خود می‌شوید و توکن یا کوکی‌ای را که ربات نام می‌برد به آن
می‌دهید. گفتگوهای اخیر بریج می‌شوند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-slack.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/slack/authentication.html)

## مسنجر (mautrix-meta)

**ربات:** `@messengerbot:example.org` (نه `facebookbot`) · **تنظیمات:** ندارد.

**ورود:** فرمان `login` را بفرستید. در مرورگر وارد **messenger.com** شوید (نه
facebook.com) و کوکی‌ها یا درخواستی را که ربات می‌خواهد وارد کنید؛ راهنمای ورود
روش آن را گام به گام نشان می‌دهد.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-meta-messenger.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/meta/authentication.html)

## اینستاگرام (mautrix-meta)

**ربات:** `@instagrambot:example.org` · **تنظیمات:** ندارد.

**ورود:** مانند مسنجر، با این تفاوت که وارد **instagram.com** می‌شوید. پیام‌های
مستقیم شما بریج می‌شوند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-meta-instagram.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/meta/authentication.html)

## بلواسکای (mautrix)

**ربات:** `@blueskybot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login` را همراه با نام کاربری و یک **app password** (Bluesky ›
Settings › Privacy and security › App passwords) بفرستید، نه گذرواژه‌ی اصلی.
پیام‌های مستقیم را بریج می‌کند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-bluesky.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/bluesky/authentication.html)

## توییتر/ایکس (mautrix)

**ربات:** `@twitterbot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login` را بفرستید و کوکی‌های مرورگری را که در آن وارد x.com
شده‌اید، طبق توضیح ربات وارد کنید. پیام‌های مستقیم را بریج می‌کند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-twitter.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/twitter/authentication.html)

## لینکدین (mautrix)

**ربات:** `@linkedinbot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login` را بفرستید. سپس در **کروم یا مرورگری مبتنی بر کروم**
(نه فایرفاکس، زیرا لینکدین نشست آن را نمی‌پذیرد) یک پنجره‌ی خصوصی باز کنید،
وارد linkedin.com شوید، ابزار توسعه‌دهنده (F12) › **Network** را باز کنید،
`graphql` را فیلتر کنید، روی یکی از درخواست‌ها راست‌کلیک کنید › **Copy › Copy
as cURL** و نتیجه را برای ربات بفرستید.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-linkedin.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/linkedin/authentication.html)

## گوگل چت (mautrix)

**ربات:** `@googlechatbot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login` را بفرستید و دستورالعمل ربات را دنبال کنید؛ از
کوکی‌های مرورگری که در آن وارد Google Chat شده‌اید استفاده می‌کند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-googlechat.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/python/googlechat/authentication.html)

## گوگل مسیجز (mautrix)

پیامک و RCS تلفن شما، از طریق برنامه‌ی Google Messages.

**ربات:** `@gmessagesbot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login` را بفرستید و کد QR را در Google Messages تلفن خود اسکن
کنید: **تصویر نمایه › Device pairing › QR code scanner**. تلفن باید روشن و
آنلاین بماند؛ پیام‌ها از طریق آن ارسال می‌شوند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-gmessages.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/gmessages/authentication.html)

## گوگل ویس (mautrix)

**ربات:** `@gvoicebot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login` را بفرستید و کوکی‌های مرورگری را که در آن وارد
[voice.google.com](https://voice.google.com) شده‌اید به ربات بدهید (راهنمای ورود
مشخص می‌کند کدام کوکی‌ها). گوگل هر از گاهی آن‌ها را باطل می‌کند؛ هر زمان بریج
از کار افتاد، دوباره وارد شوید. گفتگو و تماس جدید همچنان به برنامه‌ی Google
Voice نیاز دارد.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-gvoice.md) ·
[راهنمای ورود](https://docs.mau.fi/bridges/go/gvoice/authentication.html)

## آی‌مسیج (RustPush)

**ربات:** `@rustpushbot:example.org` · **تنظیمات:** ندارد.

**پیش از شروع:** هر کاربر به یک **کلید سخت‌افزاری** نیاز دارد که از یک رایانه‌ی
مک واقعی گرفته می‌شود (هر کلید برای حدود ۲۰ نفر کافی است)؛
[README بریج](https://github.com/jasonlaguidice/imessage/blob/main/README.md) را
ببینید. مک با پردازنده‌ی Apple Silicon باید روشن بماند؛ مک با پردازنده‌ی اینتل
نیازی ندارد.

**ورود:** فرمان `login` را بفرستید و هنگام درخواست ربات، Apple ID و کلید
سخت‌افزاری را وارد کنید.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-rustpush.md)

## آی‌آرسی (matrix-appservice-irc)

کل شبکه‌های IRC را بریج می‌کند: هر کانال به اتاقی تبدیل می‌شود که هر کاربر سرور
شما می‌تواند به آن بپیوندد.

**ربات:** `@irc_bot:example.org`

**تنظیمات:** سرورهای IRC (**IRC servers**): برای هر شبکه یک بلوک. مقدار
`irc.example.com` را به نشانی شبکه و `name` را به نام آن تغییر دهید؛ باقی نمونه
بدون تغییر کار می‌کند. `aliasTemplate` باعث می‌شود `#irc_linux:example.org` اتاق
مربوط به `#linux` باشد.

**استفاده:** برای پیوستن به یک کانال، به `#irc_CHANNEL:example.org` بپیوندید.
برای دیدن فرمان‌ها `!help` را برای ربات بفرستید، برای نمونه `!nick` برای انتخاب
نام مستعار.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-appservice-irc.md)

## هایزن‌بریج (Heisenbridge، واسط IRC)

آی‌آرسی برای یک نفر (یا چند نفر): هر کاربر با نام مستعار خود به شبکه‌هایی که
می‌خواهد متصل می‌شود، مانند یک bouncer.

**ربات:** `@heisenbridge:example.org` · **تنظیمات:** ندارد.

**استفاده:** نخستین کاربر سرور شما که به ربات پیام دهد، مالک آن می‌شود. فرمان
`help` را بفرستید؛ با `addnetwork`، `addserver` و `open` متصل می‌شوید. یک
[ویدیوی نمایشی](https://www.youtube.com/watch?v=nQk1Bp4tk4I) اصول کار را نشان
می‌دهد.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-heisenbridge.md)

## دیسکورد (matrix-appservice-discord)

رباتی که کانال‌های دیسکورد و اتاق‌های ماتریکس را برای کل یک انجمن به هم متصل
می‌کند، نه برای حساب شخصی شما (برای آن، دیسکورد mautrix را انتخاب کنید).

**تنظیمات:** در [Discord Developer Portal](https://discord.com/developers/applications)
یک برنامه بسازید، یک ربات به آن اضافه کنید و **Client ID** (General Information)
و **Bot token** (Bot › Reset Token) را کپی کنید.

**استفاده:** به `#_discord_GUILDID_CHANNELID:example.org` بپیوندید (شناسه‌ها از
دیسکورد با Developer Mode فعال: راست‌کلیک › Copy ID). اتاق‌هایی که به این روش
ساخته می‌شوند عمومی‌اند.

**نکته:** از Synapse 1.90 به بعد، این بریج تنها زمانی کار می‌کند که روش ورود
قدیمی و کم‌امن‌تر سرویس‌های برنامه در Synapse فعال باشد. این خطوط را در Settings
زیر **Advanced** وارد کنید:

<div dir="ltr">

```yaml
matrix_synapse_configuration_extension_yaml: |
  use_appservice_legacy_authorization: true
```

</div>

[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-appservice-discord.md)

## هوک‌شات (matrix-hookshot)

از وب‌هوک‌ها، گیت‌هاب، گیت‌لب، JIRA و خوراک‌های RSS در اتاق‌ها پیام منتشر می‌کند.

**ربات:** `@hookshot:example.org` · **تنظیمات:** ندارد.

**استفاده:** یک اتاق بسازید، ربات را دعوت کنید، سطح **Moderator** به آن بدهید و
`!hookshot help` را بفرستید. برای نمونه `!hookshot feed https://…/rss` یک خوراک
را دنبال می‌کند و `!hookshot webhook name` نشانی‌ای در اختیارتان می‌گذارد که
می‌توانید به آن ارسال کنید.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-hookshot.md) ·
[مستندات Hookshot](https://matrix-org.github.io/matrix-hookshot/latest/usage.html)

## لاین (Beeper)

**ربات:** `@linebot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login` را بفرستید، ایمیل و گذرواژه‌ی LINE خود را وارد کنید و
سپس کد PIN را که ربات نشان می‌دهد در برنامه‌ی LINE تلفن خود وارد کنید.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-beeper-line.md)

## لینکدین (Beeper)

سازنده‌ی آن را بایگانی کرده است؛ به جای آن **لینکدین (mautrix)** را انتخاب کنید.
این دو نمی‌توانند هم‌زمان اجرا شوند، زیرا هر دو از `@linkedinbot` استفاده
می‌کنند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-beeper-linkedin.md)

## گروپ‌می (mx-puppet)

**ربات:** `@_groupmepuppet_bot:example.org` · **تنظیمات:** ندارد.

**ورود:** در [dev.groupme.com](https://dev.groupme.com) وارد شوید، در بالای صفحه
روی **Access Token** کلیک کنید و `link YOUR_TOKEN` را برای ربات بفرستید. سپس
`listrooms` گفتگوهای شما را فهرست می‌کند؛ با کلیک روی هر یک، دعوت آن را دریافت
می‌کنید.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mx-puppet-groupme.md)

## استیم (Steam)

**ربات:** `@steambot:example.org` · **تنظیمات:** ندارد.

**ورود:** فرمان `login qr` را بفرستید و آن را با برنامه‌ی استیم اسکن کنید، یا
`login password` را بفرستید و نام کاربری، گذرواژه و کد Steam Guard خود را وارد
کنید. `search NAME` یک دوست را پیدا می‌کند و `start-chat NAME` با او گفتگو باز
می‌کند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-steam.md)

## استیم (mx-puppet)

منسوخ شده است؛ از **استیم** که در بالا آمد استفاده کنید.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mx-puppet-steam.md)

## ایمیل با Postmoogle

یک اتاق را به صندوق ایمیل تبدیل می‌کند: ایمیلی که به یک نشانی فرستاده شود در
اتاق دریافت می‌شود و می‌توانید از ماتریکس پاسخ دهید.

**ربات:** `@postmoogle:example.org`

**تنظیمات:** گذرواژه‌ی ربات (**Bot password**): به‌طور خودکار ساخته می‌شود.

**رکورد DNS:** برای دریافت ایمیل، یک رکورد **MX** برای `matrix.example.org` که به
`matrix.example.org` اشاره کند؛ برای ارسال ایمیل بدون افتادن در هرزنامه،
رکوردهای TXT از نوع **SPF**، **DMARC** و **DKIM** که در مستندات فهرست شده‌اند
(رکورد DKIM را ربات با `!pm dkim` به شما می‌دهد). درگاه‌های `25` و `587` باید باز
باشند.

**استفاده:** ربات را به یک اتاق دعوت کنید و `!pm mailbox NAME` را بفرستید: از این
پس ایمیل‌های ارسالی به `NAME@matrix.example.org` در آنجا دریافت می‌شوند.
`!pm help` باقی فرمان‌ها را فهرست می‌کند.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-postmoogle.md)

## پیامک (matrix-sms-bridge)

پیامک را از طریق یک تلفن اندرویدی که برنامه‌ی
[android-sms-gateway-server](https://github.com/RebekkaMa/android-sms-gateway-server)
روی آن اجرا می‌شود ارسال و دریافت می‌کند.

**تنظیمات:** منطقه‌ی پیش‌فرض (**default region**، برای نمونه `IR`) و منطقه‌ی
زمانی (**timezone**، برای نمونه `Asia/Tehran`)، و **gateway URL**، **username**
و **password** برنامه‌ی تلفن. تنها اگر گواهی دروازه خودامضا است: مسیر فایل
`.p12` **truststore** آن روی رایانه‌ی شما و گذرواژه‌ی آن.

**استفاده:** [راهنمای کاربر](https://github.com/benkuly/matrix-sms-bridge/blob/master/README.md#user-guide) را ببینید.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-matrix-bridge-sms.md)

## رله‌ی مش‌تستیک (Meshtastic relay)

اتاق‌های ماتریکس را به رادیوهای LoRa از نوع [Meshtastic](https://meshtastic.org)
متصل می‌کند که بدون اینترنت و شبکه‌ی تلفن همراه، تا چند کیلومتر با یکدیگر
ارتباط برقرار می‌کنند. هنگام قطع هر دو، کاربردی است.

**تنظیمات:**
- گذرواژه‌ی ربات (**Bot password**): به‌طور خودکار ساخته می‌شود.
- نوع اتصال (**Connection type**): `tcp` برای رادیویی که در شبکه‌ی شماست
  (وای‌فای)، `serial` برای رادیویی که به سرور متصل است و `ble` برای بلوتوث.
- نشانی رادیو (**Meshtastic node host**): برای `tcp`.
- اتاق‌ها (**Rooms**): کدام اتاق با کدام کانال رادیو مرتبط است؛ نمونه‌ی آن
  `#meshtastic:example.org` را به کانال `0` متصل می‌کند.

**استفاده:** اتاق‌ها را بسازید، ربات را به آن‌ها دعوت کنید؛ پیام‌ها در هر دو جهت
منتقل می‌شوند. اطلاعات بیشتر در
[ویکی پروژه](https://github.com/jeremiah-k/meshtastic-matrix-relay/wiki).
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-meshtastic-relay.md)

## وی‌چت (WeChat)

با نسخه‌های کنونی Synapse کار نمی‌کند؛ آن را نصب نکنید، مگر اینکه مستندات
پلی‌بوک اعلام کند مشکل برطرف شده است.
[مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-wechat.md)

</div>
