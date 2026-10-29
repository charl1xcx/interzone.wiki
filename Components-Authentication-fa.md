<div dir="rtl">

[کامپوننت‌ها](Components-fa) · [خونه](Home) · [English](Components-Authentication)

# احراز هویت

اینکه آدم‌ها چطوری لاگین کنن، پنل‌های ادمین، و ماژول ضد اسپم.

اضافه کردن هرکدوم: [کامپوننت‌ها](Components-fa).

![تب Authentication](images/comp-authentication.png)

![تنظیماتشون](images/set-authentication.png)

> **یا MAS یا پسورد پروایدر، نه هر دو.** با MAS همه‌ی لاگین‌ها دست MASـه،
> پس پسورد پروایدرهای خود Synapse (REST auth، Shared Secret Auth، LDAP auth،
> و Matrix Corporal که دوتاشون رو لازم داره) نمی‌تونن کار کنن. اگه هر دو تیک
> خورده باشن Review نمی‌ذاره دیپلوی کنی. بعد از نصب سرور هم MAS رو نمی‌شه
> روشن یا خاموش کرد، پس قبل از اولین دیپلوی انتخاب کن.

## سرویس احراز هویت ماتریکس (MAS)

فقط Synapse. لاگین و حساب‌ها رو دست می‌گیره: صفحه‌ی ورود، سشن‌ها، ثبت‌نام.
**Element X**، اپ جدید Element برای گوشی، لازمش داره. همه‌ی پریست‌های Synapse
تیکش می‌زنن.

**تنظیمات:** نداره.

**بعد از دیپلوی:** اپ‌ها آدم‌ها رو می‌فرستن به یه صفحه‌ی ورود روی
`matrix.example.org` و بعد برشون می‌گردونن. حساب‌ها رو با Manage › **Add a
user** (`a`) اضافه کن. برای اینکه آدم‌ها خودشون ثبت‌نام کنن، Manage › **Open
registration** (`g`) یه توکن ثبت‌نام می‌سازه؛ بدش به کسایی که می‌خوای بیان، و
هر وقت خواستی دوباره ببندش.

**خوبه بدونی:** وقتی MAS روشنه دیگه نمی‌شه خاموشش کرد، وگرنه همه پشت در
می‌مونن؛ روشن کردنش هم روی سروری که از قبل کاربر داره یه مایگریشن لازم داره
(`syn2mas` پلی‌بوک). interzone جلوی هر دو رو می‌گیره.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-matrix-authentication-service.md)

## دابل پاپت (Appservice Double Puppet)

برای بریج‌ها. بدونش، پیامی که خودت توی خود تلگرام می‌فرستی توی روم ماتریکس
از طرف یه «کاربر تلگرام» جایگزین نشون داده می‌شه، نه از طرف خودت. باهاش به
اسم خودت نشون داده می‌شه، و سین خوردن پیام‌ها هم سینک می‌شه.

**تنظیمات:** نداره. **بعد از دیپلوی:** کاری نداره؛ هر بریجی که پشتیبانیش کنه
ازش استفاده می‌کنه.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-appservice-double-puppet.md)

## پنل ادمین Ketesa

فقط Synapse. یه پنل ادمین توی مرورگر: کاربرها (ساختن، ریست پسورد، غیرفعال
کردن)، روم‌ها، فایل‌ها، ریپورت‌ها، سشن‌ها.

**تنظیمات:** نداره. ساب‌دامین خودش رو هم نداره.

**بعد از دیپلوی:** آدرس `https://matrix.example.org/synapse-admin` رو باز کن و
با حساب ادمینت وارد شو. فقط ادمین‌های سرور می‌تونن ازش استفاده کنن؛ کسی رو
ادمین کردن با Manage › **Manage users** (`m`)ـه.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-ketesa.md)

## پنل Element Admin

اپ وب ادمین خود Element. از Ketesa جوون‌تره و امکاناتش کمتره، و برای سرورهای
با MAS ساخته شده.

**رکورد DNS:** `admin.element.example.org`.

**بعد از دیپلوی:** آدرس `https://admin.element.example.org` رو باز کن و با حساب
ادمینت وارد شو.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-element-admin.md)

## پسورد پروایدر REST auth

فقط Synapse، نه با MAS. یوزرنیم و پسورد رو با یه سرویس وب که خودت داری چک
می‌کنه، برای وقتی که حساب‌هات از قبل توی یه سیستم دیگه‌ن.

**تنظیمات:** آدرس سرویست (**Endpoint URL**). باید
[پروتکل REST auth](https://github.com/ma1uta/matrix-synapse-rest-password-provider)
رو بلد باشه.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-rest-auth.md)

## شیرد سیکرت (Shared Secret Auth)

فقط Synapse، نه با MAS. به برنامه‌ای که یه رمز رو بلده اجازه می‌ده به جای هر
کاربری لاگین کنه. چندتا بریج قدیمی و Matrix Corporal ازش استفاده می‌کنن؛
بریج‌های امروزی به جاش دابل پاپت دارن.

**تنظیمات:** رمز مشترک (**Shared secret**): خودش ساخته می‌شه؛ `ctrl+r` نشونش
می‌ده.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-shared-secret-auth.md)

## پسورد پروایدر LDAP

فقط Synapse، نه با MAS. آدم‌ها با حسابشون توی یه دایرکتوری LDAP (Active
Directory، OpenLDAP و…) لاگین می‌کنن، و حساب ماتریکسشون اولین بار که لاگین
کنن ساخته می‌شه.

**تنظیمات:**
- آدرس‌ها (**LDAP URIs**): مثلاً `ldaps://ldap.example.org:636`، اگه بیشتر از
  یکی بود با کاما جدا کن.
- گزینه‌ی **Use StartTLS**: برای آدرس‌های `ldap://` روشن؛ با `ldaps://` خاموش.
- مسیر **Base DN**: جایی که حساب‌ها هستن، مثلاً `ou=users,dc=example,dc=org`.
- فیلدهای **UID / Mail / Name attribute**: کدوم اتریبیوت‌های LDAP یوزرنیم و
  ایمیل و اسم رو دارن. پیش‌فرض‌ها (`uid`، `mail`، `cn`) به OpenLDAP می‌خورن؛
  Active Directory برای یوزرنیم `sAMAccountName` داره.
- فیلدهای **Bind DN** و **Bind password**: یه حساب که اجازه‌ی گشتن توی
  دایرکتوری رو داره، اگه دایرکتوری گشتن ناشناس رو قبول نمی‌کنه.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-ldap-auth.md)

## ضد اسپم ساده (Synapse Simple Antispam)

فقط Synapse. دعوت‌هایی که از سرورهای توی لیستت میان رو دور می‌ریزه، که منبع
همیشگی اسپم دعوته.

**تنظیمات:** سرورهای بلاک‌شده (**Blocked homeservers**): اسمشون، با کاما جدا،
مثلاً `spam.example.com, badserver.net`.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-synapse-simple-antispam.md)

## سرویس تأیید کاربر (User Verification Service)

به یه سرور جیتسی اجازه می‌ده چک کنه کسی که میاد توی تماس واقعاً عضو روم
ماتریکسیه که تماس مال اونه.

**تنظیمات:**
- توکن یه بات (**Access token of a bot user**): با Manage › **Add a user**
  (`a`) یه حساب براش بساز، توی Element باهاش وارد شو، و توکنش رو از **Settings
  › Help & About › Advanced › Access Token** کپی کن. اون سشن رو Sign out نکن.
- توکن **Auth token**: خودش ساخته می‌شه.

**بعد از دیپلوی:** برای اینکه جیتسی خود پلی‌بوک ازش استفاده کنه، لاگین ماتریکس
جیتسی باید روشن باشه: [بخش ماتریکس داکیومنت جیتسی](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-jitsi.md#authenticate-using-matrix-openid-auth-type-matrix)
رو ببین و اون خط‌ها رو توی Settings زیر **Advanced** بذار.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-user-verification-service.md)

</div>
