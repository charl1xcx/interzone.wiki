<div dir="rtl">

[کامپوننت‌ها](Components-fa) · [خونه](Home) · [English](Components-Clients)

# کلاینت‌ها

اپ‌های وب برای چت، هرکدوم روی آدرس خودش. هر اپ ماتریکسی با سرورت کار می‌کنه،
چه اینجا باشه چه نباشه (مثلاً Element X و FluffyChat روی گوشی)؛ نصب کردنشون
اینجا فقط یه نسخه‌ی وب روی دامنه‌ی خودت به آدم‌هات می‌ده، که وقتی سایت خود
اپ فیلتره خیلی به کار میاد.

اضافه کردن هرکدوم: [کامپوننت‌ها](Components-fa).

![تب Clients](images/comp-clients.png)

**تنظیمات:** چیزی نداره، جز اینکه هرکدوم زیر **Addresses** کجا باشه. پیش‌فرضش
`<name>.example.org`ـه؛ برای عوض کردنش یه هاست‌نیم دیگه بزن.

![آدرس‌هاشون](images/set-clients.png)

**رکورد DNS:** برای آدرس هرکدوم (`element`، `cinny` و…) یه رکورد A که به سرور
اشاره کنه. `z` توی Review لیستشون رو نشون می‌ده.

**بعد از دیپلوی:** آدرسش رو باز کن، **Sign in** رو بزن، و اگه پرسید اسم سرورت
رو `example.org` بده. با MAS خود لاگین توی یه صفحه از سرورت انجام می‌شه و
بعدش برمی‌گردی توی اپ.

| کلاینت | آدرس | چه شکلیه |
|---|---|---|
| **Element Web** | `element.example.org` | کامل‌ترینشون: اسپیس، ترد، تماس، ویجت، همه‌ی تنظیمات. پیش‌فرض تیک خورده. [داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-element-web.md) |
| **Cinny** | `cinny.example.org` | ساده و مرتب، شبیه دیسکورد. با اینترنت کند هم سبکه. [داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-cinny.md) |
| **Sable** | `sable.example.org` | ظاهر تمیز و امروزی؛ کنار Element پیشنهاد می‌شه. [داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-sable.md) |
| **Hydrogen** | `hydrogen.example.org` | خیلی سبک، روی مرورگرهای قدیمی و گوشی هم کار می‌کنه. امکاناتش کمتره. [داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-hydrogen.md) |
| **SchildiChat Web** | `schildichat.example.org` | همون Element با چندتا چیز اضافه: یه لیست چت یکی، پیام‌های حبابی. [داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-schildichat-web.md) |
| **FluffyChat Web** | `fluffychat.example.org` | دوست‌داشتنی و رنگی، مثل پیام‌رسون‌های گوشی. [داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-fluffychat-web.md) |
| **Commet** | `commet.example.org` | پر از امکانات، با چیدمانی شبیه دیسکورد. [داکیومنت](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-commet.md) |

دو سه‌تا بسه: پیام‌ها و روم‌های همه روی سرورن، پس هرکی هر وقت خواست می‌تونه
بینشون جابه‌جا شه.

</div>
