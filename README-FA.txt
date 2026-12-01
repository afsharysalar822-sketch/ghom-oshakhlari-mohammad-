فریم‌魔 — نسخه آماده استقرار Netlify

قابلیت فعال‌شده در این بسته: تبدیل عکس به ویدیو با Agnes Video 2.5 Flash (۴ تا ۱۲ ثانیه، 720P و مشروط به سهمیه/دسترسی سرویس).

نکته مهم: تعویض چهره و تولید صدای ویدیو در این بسته فعال نیستند؛ Agnes Video API خام این قابلیت‌ها را به‌عنوان endpoint تعویض چهره یا تولید گفتار ارائه نمی‌کند. برای فعال‌کردن آن‌ها باید سرویس جداگانه و کلید API مجاز تهیه شود. فرم‌ها حفظ شده‌اند و دکمه‌ها به‌جای نمایش نتیجه جعلی، نیاز به سرویس جداگانه را اعلام می‌کنند.

استقرار:
1) ZIP را استخراج کن.
2) کل پوشه پروژه را به یک مخزن GitHub منتقل و در Netlify از مسیر Add new project > Import an existing project وصل کن؛ Netlify Drop برای اجرای Functions کافی نیست.
3) در Site configuration > Environment variables مقدار AGNES_API_KEY را با همان کلید محرمانه تنظیم کن (کلید را در فایل‌ها ننویس).
4) Deploy کن.

API طبق مستندات فعلی Agnes: POST /v1/videos و سپس GET /agnesapi?video_id=...&model_name=agnes-video-2.5-flash. صف رایگان ممکن است موقتاً پر باشد و زمان/سهمیه تضمین نمی‌شود.

منابع: https://github.com/lcy362/agnes-video-generator/wiki/API-Docs
https://docs.netlify.com/build/functions/overview/
