<div dir="rtl">

[مؤلفه‌ها](Components-fa) · [خانه](Home) · [English](Components-Clients)

# کلاینت‌ها

برنامه‌های وب برای گفتگو، هر یک روی نشانی خود. هر برنامه‌ی ماتریکسی با سرور
شما کار می‌کند، چه در این فهرست باشد چه نباشد (برای نمونه Element X و
FluffyChat روی تلفن همراه)؛ نصب آن‌ها در اینجا تنها یک نسخه‌ی وب روی دامنه‌ی
خودتان در اختیار کاربران قرار می‌دهد، که هنگام فیلتر بودن وب‌سایت خودِ برنامه
بسیار سودمند است.

روش افزودن هر یک: [مؤلفه‌ها](Components-fa).

![زبانه‌ی Clients](images/comp-clients.png)

**تنظیمات:** تنظیمی ندارند، جز محل هر یک در بخش **Addresses**. مقدار پیش‌فرض
`<name>.example.org` است؛ برای تغییر آن، نام میزبان دیگری وارد کنید.

![نشانی‌های آن‌ها](images/set-clients.png)

**رکورد DNS:** برای نشانی هر یک (`element`، `cinny` و…) یک رکورد A که به سرور
اشاره کند. کلید `z` در Review فهرست آن‌ها را نشان می‌دهد.

**پس از استقرار:** نشانی آن را باز کنید، **Sign in** را بزنید و اگر نام سرور را
پرسید، `example.org` را وارد کنید. با MAS، خودِ ورود در صفحه‌ای از سرور شما
انجام می‌شود و سپس به برنامه بازمی‌گردید.

| کلاینت | نشانی | ویژگی‌ها |
|---|---|---|
| **Element Web** | `element.example.org` | کامل‌ترین گزینه: فضاها، رشته‌ها، تماس، ابزارک‌ها، همه‌ی تنظیمات. به‌طور پیش‌فرض انتخاب شده است. [مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-element-web.md) |
| **Cinny** | `cinny.example.org` | ساده و مرتب، شبیه دیسکورد. با اینترنت کند نیز سبک است. [مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-cinny.md) |
| **Sable** | `sable.example.org` | رابطی تمیز و امروزی؛ در کنار Element پیشنهاد می‌شود. [مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-sable.md) |
| **Hydrogen** | `hydrogen.example.org` | بسیار سبک، روی مرورگرهای قدیمی و تلفن همراه نیز کار می‌کند. امکانات کمتری دارد. [مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-hydrogen.md) |
| **SchildiChat Web** | `schildichat.example.org` | همان Element با چند امکان افزوده: فهرست یکپارچه‌ی گفتگوها، پیام‌های حبابی. [مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-schildichat-web.md) |
| **FluffyChat Web** | `fluffychat.example.org` | دوستانه و رنگارنگ، مانند پیام‌رسان‌های تلفن همراه. [مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-fluffychat-web.md) |
| **Commet** | `commet.example.org` | پرامکانات، با چیدمانی شبیه دیسکورد. [مستندات](https://github.com/spantaleev/matrix-docker-ansible-deploy/blob/master/docs/configuring-playbook-client-commet.md) |

دو یا سه مورد کافی است: پیام‌ها و اتاق‌های همه روی سرور نگهداری می‌شوند، پس
کاربران هر زمان بخواهند می‌توانند میان آن‌ها جابه‌جا شوند.

</div>
