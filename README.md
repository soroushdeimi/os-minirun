# پروژه‌ی درس سیستم‌عامل: minirun

پیاده‌سازی `minirun`: زمان‌بند سهم‌محور (stride scheduling) و فایل‌سیستم ساده به سبک vsfs در فضای کاربر.

صورت پروژه: [`os_project.pdf`](os_project.pdf)

این مخزن عمومی (public) است: همه بدون دسترسی می‌توانند ببینند و clone کنند، و branchها و PRهای همه برای همه قابل دیدن است.

## دریافت و تحویل

1. برای push کردن باید collaborator باشید: نام کاربری GitHub خودتان را برایم بفرستید تا اضافه‌تان کنم، بعد دعوت‌نامه را قبول کنید. از Fork استفاده نکنید.
2. مخزن را clone کنید و از `main` یک branch با شماره‌ی دانشجویی خود بسازید:

   ```sh
   git clone https://github.com/soroushdeimi/os-minirun.git
   cd os-minirun
   git switch -c <STUDENT-ID>
   git push -u origin <STUDENT-ID>
   ```

3. همه‌ی کار را در همین branch با commitهای منظم push کنید. `main` محافظت‌شده است. به branch دیگران دست نزنید.
4. برای تحویل از branch خود یک Pull Request به `main` با عنوان `<STUDENT-ID> - <NAME>` باز کنید و آن را merge نکنید. همان‌جا بررسی می‌کنم و آخرین commit قبل از مهلت ملاک است.
5. اگر صورت پروژه عوض شد: `git fetch origin && git merge origin/main`
