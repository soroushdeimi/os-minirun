# پروژه‌ی درس سیستم‌عامل: minirun

پیاده‌سازی `minirun`: زمان‌بند سهم‌محور (stride scheduling) و فایل‌سیستم ساده به سبک vsfs در فضای کاربر.

صورت پروژه: [`os_project.pdf`](os_project.pdf)

## دریافت و تحویل

مخزن را fork می‌کنید، در branch خودتان کار می‌کنید و آخر کار Pull Request می‌زنید. دسترسی خاصی از من لازم ندارید.

1. بالای همین صفحه **Fork** را بزنید تا یک کپی روی حساب خودتان ساخته شود.
2. fork خودتان را clone کنید و یک branch به اسم شماره‌ی دانشجویی‌تان بسازید:

   ```sh
   git clone https://github.com/<YOUR-USERNAME>/os-minirun.git
   cd os-minirun
   git switch -c <STUDENT-ID>
   git push -u origin <STUDENT-ID>
   ```

3. کد، تست‌ها، README و گزارش همه در همین branch می‌روند. مرتب commit و push کنید.
4. **تحویل:** از branch خودتان در fork یک Pull Request به branch `main` مخزن `soroushdeimi/os-minirun` باز کنید، با عنوان `<STUDENT-ID> - <NAME>`. PR مرج نمی‌شود؛ همان‌جا کارتان را می‌بینم و بررسی می‌کنم. آخرین commit قبل از مهلت ملاک است.
5. اگر صورت پروژه عوض شد (خط اول فقط بار اول):

   ```sh
   git remote add upstream https://github.com/soroushdeimi/os-minirun.git
   git fetch upstream && git merge upstream/main
   ```

توجه: fork یک مخزن عمومی خودش هم عمومی است، پس کد و PR شما برای بقیه قابل دیدن است. کپی کردن کد دیگران یعنی صفر برای همان بخش.
