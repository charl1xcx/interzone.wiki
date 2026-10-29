<div dir="rtl">

[خونه](Home) · [راهنمای نصب](Setup-guide-fa) · [English](Blackout-mode)

# حالت قطعی: نصب بدون اینترنت بین‌الملل

وقتی اینترنت بین‌الملل قطعه، نصب معمولی شکست می‌خوره: پلی‌بوک، رول‌های
Ansible، ایمیج‌های کانتینر، داکر و حتی پکیج‌های خودِ سرور همه از خارج میان.
توی **حالت قطعی** (blackout) interzone همه‌شون رو از میرورهای داخل کشور می‌گیره.

[راهنمای نصب](Setup-guide-fa) رو مثل همیشه برو جلو؛ این صفحه فقط جاهایی رو
می‌گه که فرق داره.

## ۱. توی مرحله‌ی Server حالت قطعی رو بزن

زیر **Downloads** برو رو **Network situation** و با `→` گزینه‌ی
**Blackout: in-country mirrors only** رو انتخاب کن.

![انتخاب حالت قطعی](images/b1-blackout.png)

حالا همه‌ی منبع‌های دانلودِ زیرش رفتن سمت میرورهای داخلی:

![میرورها پر شدن](images/b2-sources.png)

<div dir="ltr">

| What | Default mirror |
|---|---|
| The playbook (git) | `https://itsjustadream.g0th.ir/spantaleev/matrix-docker-ansible-deploy` |
| Ansible roles (git) | `https://itsjustadream.g0th.ir/` |
| Container images | `mechatok.g0th.ir/` |
| Docker Engine packages | `https://infamous.g0th.ir/docker` |
| The server's OS packages | `https://infamous.g0th.ir` |
| Python packages (PyPI, for Ansible) | `https://infamous.g0th.ir/pypi/simple` |

</div>

راهنمای هر فیلد بقیه‌ی میرورهای شناخته‌شده‌ی ایران رو هم لیست کرده (هاست‌بران،
ابرها، آروان‌کلاد، ایران‌سرور، مبین‌هاست، فاماسرور و بقیه) و می‌گه هرکدوم
کدوم نسخه‌های لینوکس رو دارن. لازم نیست خودت انتخاب کنی: موقع دیپلوی،
interzone میرورها رو با نسخه‌ی لینوکس سرورت و ایمیج‌هایی که لازم داره چک
می‌کنه، و اگه یکی کم داشت، می‌ره سراغ یه میرور دیگه که همه‌چی رو داره، توی
لاگ می‌گه و ذخیره‌ش می‌کنه.

## ۲. میرورها رو تست کن

توی مرحله‌ی Server، `ctrl+t` بزن تا همه‌ی منبع‌ها از کامپیوترت تست شن:

![تست همه‌ی منبع‌ها](images/b3-test-sources.png)

صفحه‌ی **Mirrors** (توی منو، یا `interzone mirrors` توی ترمینال) همه‌ی
میرورهای شناخته‌شده رو چک می‌کنه که واقعاً چی دارن، نه فقط اینکه جواب
می‌دن یا نه. میرورهای پکیج باید آپدیت‌های کمتر از دو هفته پیش رو داشته باشن.

![صفحه‌ی Mirrors](images/b4-mirrors.png)

تب سومش، **Images**، چک می‌کنه هر ایمیجی که لازم داری از میرورِ رجیستری
کشیده می‌شه یا نه. از سرورت می‌پرسه و اول باید پلی‌بوک دانلود شده باشه:
بعد از اولین دیپلوی، یا با `./interzone apply --save-only`.

## ۳. گواهی: Let's Encrypt نه

گواهی Let's Encrypt باید از خارج به سرورت برسه، پس توی قطعی کار نمی‌کنه. زیر
**HTTPS certificates** یکی از اینا رو بزن:

- گزینه‌ی **My own certificate** اگه گواهی داری (مثلاً از یه شرکت داخلی). مسیر فایل
  گواهی و کلیدش روی کامپیوتر خودت رو بده، یا
- گزینه‌ی **Self-signed**. interzone خودش یکی می‌سازه. مرورگرها و اپ‌ها اخطار می‌دن
  که معتبر نیست تا وقتی روی هر دستگاه قبولش کنی؛ برای یه جمع کوچیک خوبه.

اینترنت که برگشت، می‌تونی بری رو Let's Encrypt و **Update the server** بزنی.

## ۴. فدریشن

توی قطعی سرورهای خارج به سرورت نمی‌رسن و سرورت هم به اونا نمی‌رسه، ولی
سرورهای داخل کشور چرا. فدریشن رو روشن بذار، یا توی
**Networking › Federate only with** سرورهایی که می‌خوای باهاشون حرف بزنی رو بنویس.

## ۵. هیچ اینترنتی نداری: باندل آفلاین

اگه کامپیوتری که interzone رو روش اجرا می‌کنی حتی به میرورها هم دسترسی
نداره، یه جا که اینترنت داره یه **باندل** بساز:

<div dir="ltr">

```sh
./interzone bundle -o interzone-bundle.tar.gz
```

</div>

توش پلی‌بوک با همه‌ی رول‌های Ansible، پکیج‌های پایتونِ Ansible و خودِ
interzone هست. ببرش اون‌ور و بعد:

<div dir="ltr">

```sh
tar xzf interzone-bundle.tar.gz
./interzone-bundle/interzone unbundle interzone-bundle
./interzone-bundle/interzone
```

</div>

ایمیج‌های کانتینر توی باندل نیستن: سرور هنوز یه میرور رجیستری لازم داره که
بهش دسترسی داشته باشه (فیلد **Container registry mirror**).

</div>
