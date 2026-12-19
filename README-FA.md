# MAX SUBTITLE

ویرایشگر دستی زیرنویس فارسی با خروجی SRT و VTT و امکان ذخیره/بازکردن پروژه.

## فایل‌ها
- `index.html`: نسخه وب و رابط برنامه
- `package.json` و `capacitor.config.ts`: تنظیمات تبدیل به اپ اندروید
- `.github/workflows/android-apk.yml`: ساخت خودکار APK با GitHub Actions

## روش قرار دادن در مخزن
محتویات این بسته را در ریشه مخزن `maxmcn10-stack/max-subtitle` قرار دهید و فایل `index.html` قبلی را جایگزین کنید. پوشه `.github/workflows` باید با همین مسیر حفظ شود.

## ساخت APK
پس از ثبت تغییرات در شاخه `main`:
1. در GitHub مخزن را باز کنید.
2. وارد زبانه Actions شوید.
3. گردش‌کار `Build MAX SUBTITLE APK` را باز کنید.
4. در صورت نیاز روی `Run workflow` بزنید.
5. پس از پایان موفق، وارد همان اجرای workflow شوید و از بخش Artifacts فایل `MAX-SUBTITLE-APK` را دریافت کنید.
6. فایل `app-debug.apk` داخل بسته artifact است.

این خروجی APK آزمایشی/قابل نصب است؛ برای انتشار رسمی در Google Play باید نسخه release امضاشده ساخته شود.
