<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:5210aec69a419094245d6ac900485e5d38a5a431f350dfd382e0f0fe5b88e3b6 -->

# ساخت بستهٔ انتشار

از یک کامیت بررسی‌شده و پوشهٔ خروجی خالی استفاده کنید. نسخهٔ داخل اسکریپت، نام ZIP و تگ باید مطابق باشند. نمونه برای نسخهٔ ۱٫۰٫۱ در Bash:

```bash
python -m pip install -r requirements.txt
python telegram_intelligence_bot.py --selftest
mkdir dist
git archive --format=zip --prefix=userinfobot-1.0.1/ -o dist/userinfobot-1.0.1.zip HEAD -- telegram_intelligence_bot.py requirements.txt .env.example .gitignore README.md SECURITY.md GITHUB_UPLOAD_FA.md LICENSE
git show HEAD:telegram_intelligence_bot.py > dist/telegram_intelligence_bot.py
cd dist
sha256sum userinfobot-1.0.1.zip telegram_intelligence_bot.py > SHA256SUMS
sha256sum -c SHA256SUMS
```

فهرست ZIP را کنترل کنید. فقط همین سه خروجی را به انتشار جدید پیوست کنید. پس از دانلود مجدد، چک‌سام‌ها را بررسی و تست را از پوشهٔ استخراج‌شده اجرا کنید. برای اصلاح یک بستهٔ منتشرشده نسخهٔ جدید بسازید. دیتابیس، فایل محیط واقعی، لاگ یا پشتیبان در بسته جایی ندارد.

[نصب، ارتقا و پشتیبان‌گیری](README.md) · [گزارش خصوصی مشکل](SECURITY.md)


<!-- /coderabbit-ai-generated:v1 -->