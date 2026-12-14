ابزار ساده برای رفع مشکل «بلک‌لیست TeamSpeak» روی ویندوز.

## این برنامه چیکار می‌کنه؟
کلاینت TeamSpeak قبل از اتصال، وضعیت سرور را از سایت رسمی بلک‌لیست چک می‌کند. این برنامه با اضافه کردن چند خط به فایل hosts ویندوز، جلوی این بررسی را می‌گیرد تا کلاینت سرور را رد نکند.

> فقط چک بلک‌لیست را دور می‌زند؛ مشکل فیلترینگ شبکه یا بسته بودن پورت را حل نمی‌کند.

## نحوه استفاده
1. برنامه را اجرا کنید و پیام Administrator را تأیید کنید.
2. روی «فعال‌سازی رفع بلاک» بزنید.
3. برنامه به‌طور خودکار TeamSpeak را می‌بندد و دوباره باز می‌کندد.
4. براج برگشت به حالت اول، «بازگردانی تنظمات» را بزنید.

## امکانات
- ظاهر تیره و مدرن با نمایش وضعیت
- بستن و باز کردن خودکار TeamSpeak بعد از فعال‌سازی
- بکاپ خودکار از فایل hosts قبل از هر تغییر
- بازگردانی کامل تنظیمات
- اجرای خودکار flush DNS

---

## English

A simple tool to fix the TeamSpeak blacklist issue on Windows.

### What does it do?
Before connecting, the TeamSpeak client checks the server status on the official blacklist site. This tool blocks that check by adding a few lines to the Windows hosts file, so the client cannot reject the server.

> This only bypasses the blacklist check; it does not fix network filtering or blocked ports.

### How to use
1. Run the program and approve the Administrator prompt.
2. Click "Enable Unblock".
3. The program automatically closes TeamSpeak and opens it again.
4. To revert, click "Restore Settings".

### Features
- Dark, modern UI with live status
- Automatically restarts TeamSpeak after enabling
- Automatic backup of the hosts file before any change
- Full restore of settings
- Automatic DNS flush

---
made by **AHORA** — Telegram: [@ahoraw](https://t.me/ahoraw)
