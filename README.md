# پروژه‌ی درس سیستم‌عامل: minirun

پیاده‌سازی `minirun`: زمان‌بند سهم‌محور (stride scheduling) و فایل‌سیستم ساده به سبک vsfs در فضای کاربر.

- صورت پروژه: [`os_project.pdf`](os_project.pdf)
- سورس LaTeX: [`os_project.tex`](os_project.tex)

## دریافت پروژه

1. بالای همین صفحه روی **Use this template** و بعد **Create a new repository** بزنید و مخزن را روی حساب خودتان و با حالت **Private** بسازید. از Fork استفاده نکنید؛ fork یک مخزن عمومی، عمومی می‌ماند.
2. مخزن خودتان را clone کنید و همه‌ی کار را همان‌جا انجام دهید:

   ```sh
   git clone https://github.com/<YOUR-USERNAME>/<YOUR-REPO>.git
   ```

3. فقط برای گرفتن یا دیدن نسخه‌ی تازه‌ی صورت پروژه:

   ```sh
   git clone https://github.com/soroushdeimi/os-minirun.git
   ```

تغییرات صورت پروژه در تاریخچه‌ی commitهای همین مخزن ثبت می‌شود.

## ساخت PDF

```sh
tectonic os_project.tex    # یا: xelatex os_project.tex
```

اگر فونت XB Niloofar نصب نباشد، فونت Vazirmatn از پوشه‌ی `fonts/` استفاده می‌شود.
