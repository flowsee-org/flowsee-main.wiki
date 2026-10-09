# توسعه و تست

## پیش‌نیازها

- PHP 8.3 یا جدیدتر (CI و سرور از PHP 8.4 استفاده می‌کنند)
- Composer 2
- افزونه‌های PHP موردنیاز Laravel؛ در CI دست‌کم `mbstring`, `intl`, `pdo_sqlite` و `zip` فعال‌اند
- Python 3 برای تست ابزارهای استقرار

Node.js و npm برای اجرای فعلی سایت لازم نیستند.

## نصب محلی

از ریشهٔ مخزن در PowerShell:

```powershell
composer install
if (!(Test-Path .env)) { Copy-Item .env.example .env }
php artisan key:generate
php artisan serve
```

سرور توسعه در `http://127.0.0.1:8000` اجرا می‌شود. اگر `.env` موجود است، آن را بازنویسی نکنید. مقادیر `.env` محلی را commit نکنید.

فرمان `composer install` وابستگی‌های تعریف‌شده در `composer.json` را نصب می‌کند. Composer در صورت نیاز کش autoload و سرویس‌های Laravel را آماده می‌کند.

## اجرای تست‌ها

```powershell
composer test
```

برای اجرای تست‌های Python ابزار وب‌هوک:

```powershell
python -m unittest discover -s ops -p "test_*.py"
```

گردش‌کار GitHub Actions علاوه بر این تست‌ها، فایل‌های Python را با `py_compile` بررسی می‌کند، viewهای Laravel را cache می‌کند و پس از تست موفق، مرحلهٔ انتشار را اجرا می‌کند.

## تنظیمات محلی

`.env.example` تنظیمات پایهٔ توسعه را ارائه می‌دهد:

- `APP_ENV=local` و `APP_DEBUG=true` برای توسعه
- `APP_URL=http://localhost:8000`
- `APP_LOCALE=fa`
- `DB_CONNECTION=sqlite`
- ایمیل با `MAIL_MAILER=log` و صف همگام با `QUEUE_CONNECTION=sync`

این مقادیر نمونه‌اند، نه پیکربندی تولید. کلید برنامه را با `php artisan key:generate` بسازید. اسرار، کلیدها و تنظیمات محیط تولید نباید به مخزن افزوده شوند.

## راهنمای تغییر

- مسیرهای وب را در `routes/web.php` نگه دارید.
- محتوای صفحهٔ اصلی را در `resources/views/home.blade.php` و چیدمان مشترک آن را در `resources/views/layouts/site.blade.php` تغییر دهید.
- محتوای مطالعهٔ موردی در `resources/views/case-study.blade.php` است.
- استایل صفحهٔ اصلی را بین `site.css` و `mobile.css` متناسب با دامنهٔ تغییر حفظ کنید.
- رفتار تعاملی صفحهٔ اصلی در `public/assets/js/site.js` قرار دارد.
- برای رفتار جدید، تست‌های ویژگی مرتبط را به `tests/Feature/` اضافه یا به‌روزرسانی کنید.
- دارایی‌های قابل‌دسترسی مرورگر باید زیر `public/` باشند.

پیش از بازبینی تغییر، تست مرتبط را اجرا کنید. برای تغییرات بصری، اندازه‌های موبایل و دسکتاپ را بررسی کنید و مطمئن شوید صفحه پیمایش افقی ناخواسته ندارد.
