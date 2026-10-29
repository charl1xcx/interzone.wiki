<div dir="rtl">

[کامپوننت‌ها](Components-fa) · [خونه](Home) · [English](Components-Bridges)

# بریج‌ها

بریج چت‌هات توی یه شبکه‌ی دیگه رو میاره توی روم‌های ماتریکس: چت‌های تلگرام
یا واتس‌اپت رو از توی Element می‌خونی و جواب می‌دی، و طرف مقابل پیامت رو از
حساب خودت توی همون شبکه می‌بینه.

اضافه کردن هرکدوم: [کامپوننت‌ها](Components-fa). پریست **Bridge hub** توی
مرحله‌ی Homeserver، تلگرام و واتس‌اپ و سیگنال و دیسکورد رو با رمزنگاری و دابل
پاپت تیک می‌زنه.

![تب Bridges](images/comp-bridges.png)

![تنظیماتشون](images/set-bridges.png)

## همه‌ی بریج‌ها چطوری کار می‌کنن

هیچ‌کدومشون رکورد DNS لازم ندارن. بعد از دیپلوی:

۱. توی Element با بات بریج **چت رو شروع کن**؛ آدرس هرکدوم پایین نوشته، مثلاً
`@telegrambot:example.org`. روی دامنه‌ی اصلیت، نه `matrix.`.\
۲. بفرست `login` و هرچی بات گفت انجام بده. هر شبکه یه جور لاگین می‌کنه: یه
کیوآر کد که با اپ گوشی اسکن می‌کنی، یه کد که با SMS میاد، یا کوکی‌هایی که از
مرورگر کپی می‌کنی.\
۳. چت‌هات به شکل روم ظاهر می‌شن، هرکدوم با یه دعوت. چت‌های جدید هم با اومدن
پیام‌ها میان.

برای دیدن دستورهای هر بات بهش `help` بفرست. از حسابت بیرون اومدی؟ دوباره
`login` بفرست.

بریج هرچی رو که بریج می‌کنه می‌تونه بخونه، و لاگین‌هاش روی سرورت ذخیره
می‌شن. فقط حساب کسایی رو بریج کن که خودشون راضی‌ان.

## تنظیمات مشترک همه‌ی بریج‌ها

گزینه‌ی **Appservice Double Puppet** ([احراز هویت](Components-Authentication-fa)):
با هر بریجی تیکش بزن. بدونش، چیزی که توی اپ تلگرام می‌نویسی توی ماتریکس
انگار یکی دیگه نوشته.

### رمزنگاری بریج (Bridge encryption، همه‌ی بریج‌ها)

به بریج‌های mautrix اجازه می‌ده برن توی روم‌های رمزدار، و روم‌هایی که می‌سازن
رو رمزدار می‌کنه. پیام‌ها قبل از رفتن به اون شبکه روی سرورت توسط بریج باز
می‌شن (چاره‌ای نیست)، ولی بین اپ‌هات و سرور رمزدار می‌مونن. پیشنهاد می‌شه.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-bridges.md#enable-encryption-optional)

### حالت رله (Bridge relay mode، همه‌ی بریج‌ها)

به کسایی که توی بریج لاگین نکردن هم اجازه می‌ده توی یه گروه بریج‌شده حرف
بزنن: حساب یه عضو لاگین‌کرده پیامشون رو با اسمشون اول پیام می‌فرسته. اون عضو
توی روم می‌فرسته `!tg set-relay` (با پیشوند همون بریج: `!wa`، `!signal`،
`!discord` و…)؛ `!tg unset-relay` خاموشش می‌کنه.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-bridges.md#enable-relay-mode-optional)

---

## تلگرام (mautrix)

**بات:** `@telegrambot:example.org`

**تنظیمات:** **Telegram API ID** و **API hash**. یه بار بگیرشون: توی
[my.telegram.org](https://my.telegram.org) با شماره‌ت وارد شو، **API development
tools** رو باز کن، یه اسم هرچی برای اپ بزن، و `api_id` و `api_hash` رو کپی کن.

**لاگین:** بفرست `login`، بعد شماره‌ت با کد کشور، بعد کدی که تلگرام برات
می‌فرسته (و رمز دومرحله‌ایت، اگه داری). گروه‌ها و چت‌هات روم می‌شن.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-telegram.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/telegram/authentication.html)

## واتس‌اپ (mautrix)

**بات:** `@whatsappbot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login qr` و کد رو با واتس‌اپ گوشیت اسکن کن: **Settings ›
Linked devices › Link a device**. چت‌های اخیر حدود یه دقیقه بعد میان.

گوشیت باید هر از گاهی آنلاین شه: اگه ۱۴ روز خاموش بمونه واتس‌اپ بریج رو قطع
می‌کنه. بات بعد از ۱۲ روز بهت هشدار می‌ده.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-whatsapp.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/whatsapp/authentication.html)

## سیگنال (mautrix)

**بات:** `@signalbot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login` و کیوآر کد رو با سیگنال گوشیت اسکن کن: **Settings ›
Linked devices › Link new device**. چت‌ها با رسیدن پیام‌ها میان؛ سیگنال هیچ‌وقت
پیام‌های قدیمی رو نمی‌ده، پس تاریخچه‌ای نیست.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-signal.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/signal/authentication.html)

## دیسکورد (mautrix)

همونی که برای حساب دیسکورد خودت باید استفاده کنی.

**بات:** `@discordbot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login qr` و کد رو با اپ گوشی دیسکورد اسکن کن (**Settings ›
Scan QR Code**). اول پیام‌های خصوصی میان. برای سرورها («گیلدها»)، بفرست
`guilds status` تا لیستشون رو ببینی و برای هرکدوم که می‌خوای
`guilds bridge ID`؛ اگه `--entire` اضافه کنی همه‌ی روم‌هاش یه‌جا ساخته می‌شن.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-discord.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/discord/authentication.html)

## اسلک (mautrix)

**بات:** `@slackbot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login` و دنبال بات برو: توی مرورگر وارد ورک‌اسپیس اسلکت
می‌شی و توکن یا کوکی‌ای که بات می‌گه رو بهش می‌دی. گفتگوهای اخیر بریج می‌شن.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-slack.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/slack/authentication.html)

## مسنجر (mautrix-meta)

**بات:** `@messengerbot:example.org` (نه `facebookbot`) · **تنظیمات:** نداره.

**لاگین:** بفرست `login`. توی مرورگر وارد **messenger.com** شو (نه
facebook.com) و کوکی‌ها یا ریکوئستی که بات می‌خواد رو بچسبون؛ راهنمای لاگین
قدم‌به‌قدم نشون می‌ده چطوری.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-meta-messenger.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/meta/authentication.html)

## اینستاگرام (mautrix-meta)

**بات:** `@instagrambot:example.org` · **تنظیمات:** نداره.

**لاگین:** مثل مسنجر، فقط وارد **instagram.com** شو. دایرکت‌هات بریج می‌شن.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-meta-instagram.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/meta/authentication.html)

## بلواسکای (mautrix)

**بات:** `@blueskybot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login` با هندلت و یه **app password** (Bluesky › Settings ›
Privacy and security › App passwords)، نه پسورد اصلیت. پیام‌های خصوصی رو بریج
می‌کنه.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-bluesky.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/bluesky/authentication.html)

## توییتر/ایکس (mautrix)

**بات:** `@twitterbot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login` و کوکی‌های مرورگری که توش وارد x.com شدی رو بچسبون،
همونطوری که بات توضیح می‌ده. پیام‌های خصوصی رو بریج می‌کنه.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-twitter.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/twitter/authentication.html)

## لینکدین (mautrix)

**بات:** `@linkedinbot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login`. بعد توی **کروم یا یه مرورگر کرومی دیگه** (نه
فایرفاکس: لینکدین سشنش رو قبول نمی‌کنه) یه پنجره‌ی خصوصی باز کن، وارد
linkedin.com شو، ابزار توسعه‌دهنده (F12) › **Network** رو باز کن، `graphql` رو
فیلتر کن، روی یکی از ریکوئست‌ها راست‌کلیک › **Copy › Copy as cURL**، و همونو
برای بات بچسبون.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-linkedin.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/linkedin/authentication.html)

## گوگل چت (mautrix)

**بات:** `@googlechatbot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login` و دنبال بات برو؛ از کوکی‌های مرورگری که توش وارد
Google Chat شدی استفاده می‌کنه.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-googlechat.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/python/googlechat/authentication.html)

## گوگل مسیجز (mautrix)

پیامک و RCS گوشیت، از طریق اپ Google Messages.

**بات:** `@gmessagesbot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login` و کیوآر کد رو توی Google Messages گوشیت اسکن کن:
**عکس پروفایل › Device pairing › QR code scanner**. گوشی باید روشن و آنلاین
بمونه؛ پیام‌ها از اون رد می‌شن.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-gmessages.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/gmessages/authentication.html)

## گوگل ویس (mautrix)

**بات:** `@gvoicebot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login` و کوکی‌های مرورگری که توش وارد
[voice.google.com](https://voice.google.com) شدی رو به بات بده (راهنمای لاگین
می‌گه کدوما). گوگل هر از گاهی باطلشون می‌کنه؛ هر وقت بریج ساکت شد دوباره لاگین
کن. چت و تماس جدید هنوز اپ Google Voice رو لازم داره.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mautrix-gvoice.md) ·
[راهنمای لاگین](https://docs.mau.fi/bridges/go/gvoice/authentication.html)

## آی‌مسیج (RustPush)

**بات:** `@rustpushbot:example.org` · **تنظیمات:** نداره.

**قبل از شروع:** هر کاربر یه **کلید سخت‌افزاری** لازم داره که از یه مک واقعی
گرفته می‌شه (هر کلید به حدود ۲۰ نفر می‌رسه)؛
[README بریج](https://github.com/jasonlaguidice/imessage/blob/main/README.md) رو
ببین. مک Apple Silicon باید روشن بمونه؛ مک اینتلی لازم نیست.

**لاگین:** بفرست `login` و وقتی بات پرسید Apple ID و کلید سخت‌افزاری رو بده.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-rustpush.md)

## آی‌آرسی (matrix-appservice-irc)

کل شبکه‌های IRC رو بریج می‌کنه: هر کانال یه روم می‌شه که هرکی روی سرورت هست
می‌تونه بره توش.

**بات:** `@irc_bot:example.org`

**تنظیمات:** سرورهای IRC (**IRC servers**): برای هر شبکه یه بلوک.
`irc.example.com` رو به آدرس شبکه و `name` رو به اسمش عوض کن؛ بقیه‌ی مثال
همونجوری کار می‌کنه. `aliasTemplate` باعث می‌شه `#irc_linux:example.org` روم
`#linux` باشه.

**استفاده:** برای رفتن توی یه کانال، برو توی `#irc_CHANNEL:example.org`. برای
دستورها به بات `!help` بفرست، مثلاً `!nick` برای انتخاب اسمت.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-appservice-irc.md)

## هایزن‌بریج (Heisenbridge، بانسر IRC)

آی‌آرسی برای یه نفر (یا چند نفر): هر کاربر با اسم خودش به شبکه‌هایی که
می‌خواد وصل می‌شه، مثل یه بانسر.

**بات:** `@heisenbridge:example.org` · **تنظیمات:** نداره.

**استفاده:** اولین کسی روی سرورت که به بات پیام بده صاحبش می‌شه. بفرست
`help`؛ با `addnetwork` و `addserver` و `open` وصل می‌شی. یه
[ویدیوی دمو](https://www.youtube.com/watch?v=nQk1Bp4tk4I) پایه‌ش رو نشون می‌ده.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-heisenbridge.md)

## دیسکورد (matrix-appservice-discord)

یه بات که کانال‌های دیسکورد و روم‌های ماتریکس رو برای یه کامیونیتی کامل به هم
وصل می‌کنه، نه برای حساب خودت (برای اون، دیسکورد mautrix رو بردار).

**تنظیمات:** توی [Discord Developer Portal](https://discord.com/developers/applications)
یه اپلیکیشن بساز، یه بات بهش اضافه کن، و **Client ID** (General Information)
و **Bot token** (Bot › Reset Token) رو کپی کن.

**استفاده:** برو توی `#_discord_GUILDID_CHANNELID:example.org` (آیدی‌ها از
دیسکورد با Developer Mode روشن: راست‌کلیک › Copy ID). روم‌هایی که اینطوری ساخته
می‌شن عمومی‌ان.

**خوبه بدونی:** از Synapse 1.90 به بعد، این بریج فقط وقتی کار می‌کنه که لاگین
قدیمی و کم‌امن‌تر اپ‌سرویس‌های Synapse روشن باشه. این خط‌ها رو توی Settings زیر
**Advanced** بذار:

<div dir="ltr">

```yaml
matrix_synapse_configuration_extension_yaml: |
  use_appservice_legacy_authorization: true
```

</div>

[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-appservice-discord.md)

## هوک‌شات (matrix-hookshot)

از وب‌هوک‌ها، گیت‌هاب، گیت‌لب، JIRA و فیدهای RSS توی روم‌ها پست می‌ذاره.

**بات:** `@hookshot:example.org` · **تنظیمات:** نداره.

**استفاده:** یه روم بساز، بات رو دعوت کن، سطح **Moderator** بهش بده، و بفرست
`!hookshot help`. مثلاً `!hookshot feed https://…/rss` یه فید رو دنبال می‌کنه،
`!hookshot webhook name` یه آدرس بهت می‌ده که بهش پست کنی.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-hookshot.md) ·
[داکیومنت Hookshot](https://matrix-org.github.io/matrix-hookshot/latest/usage.html)

## لاین (Beeper)

**بات:** `@linebot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login`، ایمیل و پسورد LINEت رو بده، بعد پین‌کدی که بات نشون
می‌ده رو توی اپ LINE گوشیت بزن.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-beeper-line.md)

## لینکدین (Beeper)

سازنده‌ش آرشیوش کرده؛ به جاش **لینکدین (mautrix)** رو بردار. این دوتا با هم
نمی‌تونن اجرا شن: هر دو `@linkedinbot` رو می‌خوان.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-beeper-linkedin.md)

## گروپ‌می (mx-puppet)

**بات:** `@_groupmepuppet_bot:example.org` · **تنظیمات:** نداره.

**لاگین:** توی [dev.groupme.com](https://dev.groupme.com) وارد شو، بالای صفحه
روی **Access Token** کلیک کن، و به بات بفرست `link YOUR_TOKEN`. بعد `listrooms`
چت‌هات رو لیست می‌کنه؛ روی هرکدوم کلیک کنی دعوتش میاد.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mx-puppet-groupme.md)

## استیم (Steam)

**بات:** `@steambot:example.org` · **تنظیمات:** نداره.

**لاگین:** بفرست `login qr` و با اپ استیم اسکنش کن، یا `login password` و
یوزرنیم و پسورد و کد Steam Guardت رو بده. `search NAME` یه دوست رو پیدا می‌کنه،
`start-chat NAME` باهاش چت باز می‌کنه.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-steam.md)

## استیم (mx-puppet)

منسوخ شده؛ **استیم** بالایی رو بردار.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-mx-puppet-steam.md)

## ایمیل با Postmoogle

یه روم رو صندوق ایمیل می‌کنه: ایمیلی که به یه آدرس فرستاده بشه توی روم میاد،
و می‌تونی از ماتریکس جواب بدی.

**بات:** `@postmoogle:example.org`

**تنظیمات:** پسورد بات (**Bot password**): خودش ساخته می‌شه.

**رکورد DNS:** برای گرفتن ایمیل، یه رکورد **MX** برای `matrix.example.org` که
به `matrix.example.org` اشاره کنه؛ برای فرستادنش بدون اینکه بیفته تو اسپم،
رکوردهای TXT **SPF** و **DMARC** و **DKIM** که داکیومنت لیست کرده (رکورد DKIM
رو بات با `!pm dkim` بهت می‌ده). پورت‌های `25` و `587` باید باز باشن.

**استفاده:** بات رو به یه روم دعوت کن و بفرست `!pm mailbox NAME`: حالا ایمیل
به `NAME@matrix.example.org` اونجا میاد. `!pm help` بقیه رو لیست می‌کنه.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-postmoogle.md)

## پیامک (matrix-sms-bridge)

پیامک رو از طریق یه گوشی اندرویدی که اپ
[android-sms-gateway-server](https://github.com/RebekkaMa/android-sms-gateway-server)
روشه می‌فرسته و می‌گیره.

**تنظیمات:** **منطقه‌ی پیش‌فرض** (**default region**، مثلاً `IR`) و منطقه‌ی
زمانی (**timezone**، مثلاً `Asia/Tehran`)، و **gateway URL** و **username** و
**password** اپ گوشی. فقط اگه سرتیفیکیت گیت‌وی خودامضاست: مسیر فایل `.p12`
**truststore**ش روی کامپیوترت، و پسوردش.

**استفاده:** [راهنمای کاربر](https://github.com/benkuly/matrix-sms-bridge/blob/master/README.md#user-guide) رو ببین.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-matrix-bridge-sms.md)

## رله‌ی مش‌تستیک (Meshtastic relay)

روم‌های ماتریکس رو به رادیوهای LoRa ی [Meshtastic](https://meshtastic.org)
وصل می‌کنه، که بدون اینترنت و شبکه‌ی موبایل تا چند کیلومتر با هم حرف می‌زنن.
وقتی هر دوشون قطعن به کار میاد.

**تنظیمات:**
- پسورد بات (**Bot password**): خودش ساخته می‌شه.
- نوع اتصال (**Connection type**): `tcp` برای رادیویی که روی شبکه‌ته (وای‌فای)،
  `serial` برای رادیویی که به سرور وصله، `ble` برای بلوتوث.
- آدرس رادیو (**Meshtastic node host**): برای `tcp`.
- روم‌ها (**Rooms**): کدوم روم با کدوم کانال رادیو؛ مثالش
  `#meshtastic:example.org` رو با کانال `0` وصل می‌کنه.

**استفاده:** روم‌ها رو بساز، بات رو دعوت کن، و پیام‌ها از هر دو طرف رد و بدل
می‌شن. بیشترش توی [ویکی پروژه](https://github.com/jeremiah-k/meshtastic-matrix-relay/wiki).
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-meshtastic-relay.md)

## وی‌چت (WeChat)

با نسخه‌های فعلی Synapse کار نمی‌کنه؛ نصبش نکن مگه اینکه داکیومنت پلی‌بوک بگه
درست شده.
[داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-bridge-wechat.md)

</div>
