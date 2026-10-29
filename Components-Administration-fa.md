<div dir="rtl">

[کامپوننت‌ها](Components-fa) · [خونه](Home) · [English](Components-Administration)

# مدیریت سرور

زیر نظر داشتن سرور، بکاپ گرفتن روی یه جای دیگه، و تمیزکاری. صفحه‌ی Manage
خود interzone خیلی از اینا رو بدون نصب چیزی داره: **Dashboard**، **Backups**
دیتابیس، **Alerts**، **Disk space**. [راهنمای نصب](Setup-guide-fa) رو ببین.

اضافه کردن هرکدوم: [کامپوننت‌ها](Components-fa).

![تب Administration](images/comp-administration.png)

![تنظیماتشون](images/set-administration.png)

## پرومتئوس و گرافانا (Prometheus + Grafana)

نمودار همه‌چی در طول زمان: CPU، رم، دیسک، شبکه، فعالیت و کندی Synapse،
پستگرس.

**رکورد DNS:** `stats.example.org`.

**تنظیمات:** یوزر ادمین گرافانا (**Grafana admin user**، یعنی `admin`) و
**password**ش (خودش ساخته می‌شه؛ `ctrl+r` نشونش می‌ده). فقط مال گرافاناست، حساب
ماتریکس نیست.

**بعد از دیپلوی:** آدرس `https://stats.example.org` رو باز کن، وارد شو، و
**Dashboards** رو باز کن: Synapse و Node Exporter (خود سرور) و Postgres از قبل
اونجان.

**خوبه بدونی:** هرکی این نمودارها رو ببینه می‌تونه کلی درباره‌ی اینکه سرورت
چطوری استفاده می‌شه حدس بزنه. پسورد رو پیش خودت نگه دار.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-prometheus-grafana.md)

## گیرنده‌ی آلرت‌منیجر (Alertmanager receiver)

آلرت‌های یه **Alertmanager** پرومتئوس رو می‌فرسته توی روم‌های ماتریکس.
پلی‌بوک خود Alertmanager رو نصب نمی‌کنه؛ این برای کساییه که یکی دارن. برای
آلرت ساده بدون این چیزا، Manage › **Alerts** (`A`) رو استفاده کن.

**تنظیمات:**
- توکن بات (**Bot access token**): مال یه حساب که براش ساختی (ببین:
  [گرفتن توکن بات](Components-Bots-fa)).
- نقشه‌ی روم‌ها (**Room mapping**): یه اسم برای هر روم:
  `alerts: "!ROOMID:example.org"`. بات رو به هر روم دعوت کن.

**بعد از دیپلوی:** وب‌هوک Alertmanager رو بذار روی
`https://matrix.example.org/matrix-alertmanager-receiver-…/alert/alerts`؛ آدرس
کامل و یه نمونه کانفیگ توی داکیومنت پلی‌بوک هست.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-alertmanager-receiver.md)

## ریج‌شیک (Rageshake)

باگ‌ریپورت‌هایی که آدم‌ها از Element می‌فرستن (**Settings › Help & About ›
Submit debug logs**) رو می‌گیره، که به جای توسعه‌دهنده‌های Element به خودت
برسن.

**رکورد DNS:** `rageshake.example.org`.

**بعد از دیپلوی:** ریپورت‌ها روی سرور زیر `/matrix/rageshake` ذخیره می‌شن.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-rageshake.md)

## آمار استفاده (synapse-usage-exporter)

فقط Synapse. آمار استفاده‌ی Synapse (کاربر، روم، پیام در روز) رو برای یه نمودار
گرافانا به متریک پرومتئوس تبدیل می‌کنه. فقط با **Prometheus + Grafana** به
درد می‌خوره.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-synapse-usage-exporter.md)

## فشرده‌ساز خودکار (synapse-auto-compressor)

فقط Synapse. هر شب نصفه‌شب بزرگ‌ترین جدول‌های دیتابیس Synapse رو کوچیک
می‌کنه، که دیتابیس آروم‌تر بزرگ شه. Manage › **Compress Synapse's state** همین
کار رو یه بار، دستی، انجام می‌ده.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-synapse-auto-compressor.md)

## تمیزکاری سیستم (System cleanup)

ایمیج‌ها و کانتینرهای داکری که دیگه هیچ سرویسی ازشون استفاده نمی‌کنه رو هر
روز پاک می‌کنه، که آپدیت‌ها کم‌کم دیسک رو پر نکنن. Manage › **Disk space** یه
بار دستی همین کار رو می‌کنه. برای دیدن اینکه چی رو پاک می‌کنه، روی سرور
`/matrix/system-cleanup/bin/cleanup-docker --dry-run` رو اجرا کن.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-system-cleanup.md)

## بکاپ با Borg (BorgBackup)

بکاپ کامل، رمزدار و بدون تکرار از کل سرور (`/matrix` و دیتابیس) روی یه
سیستم دیگه، هر شب حدود ساعت ۴. ۷تا بکاپ روزانه، ۴تا هفتگی، ۱۲تا ماهانه و ۲تا
سالانه نگه می‌داره. **Backups** خود interzone فقط دیتابیسه؛ این همه‌چی رو
می‌گیره، فایل‌ها هم.

**قبل از شروع:** یه جا برای نگه داشتنشون که با SSH بهش برسی: یه سرور دیگه، یا
یه استوریج باکس (Hetzner Storage Box، BorgBase، rsync.net و…). روی کامپیوترت یه
کلید براش بساز و نصفه‌ی عمومیش رو اونجا اضافه کن:

<div dir="ltr">

```sh
ssh-keygen -t ed25519 -N '' -f borg-key
cat borg-key.pub | ssh USER@HOST 'dd of=.ssh/authorized_keys oflag=append conv=notrunc'
```

</div>

**تنظیمات:**
- مخزن‌ها (**Repositories**): `ssh://USER@HOST/./matrix`؛ اولین بکاپ خودش
  می‌سازدش.
- رمز رمزنگاری (**Encryption passphrase**): خودش ساخته می‌شه. **یه جای دیگه
  هم بنویسش**: بدونش بکاپ‌ها خونده نمی‌شن.
- کلید خصوصی (**SSH private key**): محتوای `borg-key` (نه `.pub`): خط اول فقط
  یه `|`، بعد خود کلید، هر خطش با دوتا فاصله تورفته.

**بعد از دیپلوی:** برای اینکه همین الان یکی بگیری، روی سرور
`systemctl start matrix-backup-borg` رو بزن. ریستور با خود `borg` انجام می‌شه؛
[داکیومنت رولش](https://github.com/mother-of-all-self-hosting/ansible-role-backup_borg/blob/main/docs/configuring-backup-borg.md)
رو ببین.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-backup-borg.md)

</div>
