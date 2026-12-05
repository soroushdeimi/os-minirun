# پروژه‌ی درس سیستم‌عامل: minirun

پیاده‌سازی `minirun`: زمان‌بند سهم‌محور (stride scheduling) و فایل‌سیستم ساده به سبک vsfs در فضای کاربر.

- صورت پروژه: [`os_project.pdf`](os_project.pdf)
- سورس LaTeX: [`os_project.tex`](os_project.tex)

## دریافت و تحویل

1. نام کاربری GitHub خود را برای دستیار آموزشی بفرستید تا به‌عنوان collaborator اضافه شوید، و دعوت‌نامه را قبول کنید. از Fork استفاده نکنید.
2. مخزن را clone کنید و از `main` یک branch با شماره‌ی دانشجویی خود بسازید:

   ```sh
   git clone https://github.com/soroushdeimi/os-minirun.git
   cd os-minirun
   git switch -c <STUDENT-ID>
   git push -u origin <STUDENT-ID>
   ```

3. همه‌ی کار را در همین branch با commitهای منظم push کنید. `main` محافظت‌شده است. به branch دیگران دست نزنید.
4. برای تحویل از branch خود یک Pull Request به `main` با عنوان `<STUDENT-ID> - <NAME>` باز کنید و آن را merge نکنید. آخرین commit پیش از مهلت ملاک است.
5. برای گرفتن به‌روزرسانی‌های صورت پروژه: `git fetch origin && git merge origin/main`

## ساخت PDF

```sh
tectonic os_project.tex    # یا: xelatex os_project.tex
```

اگر فونت XB Niloofar نصب نباشد، فونت Vazirmatn از پوشه‌ی `fonts/` استفاده می‌شود.
