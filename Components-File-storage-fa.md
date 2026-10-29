<div dir="rtl">

[کامپوننت‌ها](Components-fa) · [خونه](Home) · [English](Components-File-storage)

# ذخیره‌ی فایل

جایی که عکس و ویدیو و فایل‌هایی که آدم‌ها می‌فرستن نگه داشته می‌شن. پیش‌فرض
روی دیسک خود سرورن، توی `/matrix/synapse/storage/media-store`، که تا وقتی
دیسک پر نشده انتخاب درستیه. از اینا **حداکثر یکی** رو بردار.

اضافه کردن هرکدوم: [کامپوننت‌ها](Components-fa).

![تب File storage](images/comp-file-storage.png)

![تنظیماتش](images/set-file-storage.png)

## ذخیره روی S3 (S3 storage provider، از این سه‌تا پیشنهادیه)

فقط Synapse. فایل‌ها رو توی یه آبجکت استوریج سازگار با S3 نگه می‌داره (AWS،
Backblaze B2، Wasabi، Cloudflare R2، MinIO، آبجکت استوریج آروان و…). فایل‌های
جدید اول می‌رن روی دیسک خود سرور و بعد توی باکت کپی می‌شن؛ کپی‌های روی دیسک
هر از گاهی پاک می‌شن و هر وقت لازم شد از باکت برمی‌گردن.

**تنظیمات:** از پنل سرویس استوریجت، بعد از ساختن یه باکت:
- اسم باکت (**Bucket**).
- ریجن (**Region**): مثلاً `eu-central-1`؛ بعضی سرویس‌ها اهمیتی بهش نمی‌دن،
  ولی نمی‌تونه خالی باشه.
- آدرس (**Endpoint URL**): مثلاً `https://s3.eu-central-1.wasabisys.com`.
- کلیدها (**Access key ID** و **Secret access key**): یه کلید که اجازه‌ی خوندن
  و نوشتن اون باکت رو داره.

**بعد از دیپلوی:** فایل‌هایی که از قبل روی دیسکن همونجا می‌مونن. داکیومنت
پلی‌بوک می‌گه چطوری ببریشون توی باکت.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-synapse-s3-storage-provider.md)

## اس‌تری با Goofys (S3 via Goofys)

فقط Synapse. باکت رو جوری مونت می‌کنه که انگار پوشه‌ی فایل‌های Synapseـه. از
S3 storage provider ساده‌تره ولی کندتره؛ اون یکی رو ترجیح بده.

**تنظیمات:** **Bucket**، **Access key**، **Secret key**، **Region**، و برای هر
چیزی که AWS نیست، **Custom endpoint** رو تیک بزن و **Endpoint URL**ش رو بده.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-s3-goofys.md)

## مدیا ریپو (matrix-media-repo)

کار فایل‌های هوم‌سرور رو می‌ده دست یه سرویس جدا که هر فایل رو یه بار نگه
می‌داره حتی اگه چند بار فرستاده شه، و می‌تونه از چند جور استوریج استفاده کنه.
برای سرورهای بزرگ یا چندتا هوم‌سرور که فایل‌هاشون مشترکه ساخته شده؛ برای یه
سرور کوچیک زیادیه.

**تنظیمات:** شناسه‌ی **Datastore ID**: خودش ساخته می‌شه.

**بعد از دیپلوی:** قبل از روشن کردنش روی سروری که از قبل فایل داره، داکیومنت
پلی‌بوک رو بخون؛ بردن فایل‌های قبلی یه مرحله‌ی جداست.
[داکیومنت پلی‌بوک](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-matrix-media-repo.md)

---

قبل از اینکه به اینا نیاز داشته باشی جا کم آوردی؟ Manage › **Disk space** نشون
می‌ده چی دیسک رو پر کرده و می‌تونه فایل‌های قدیمی که از سرورهای دیگه کش شدن رو
پاک کنه.

</div>
