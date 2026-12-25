<div dir="rtl">

# 🔒 حریم خصوصی (قاصدک / Love Page)

کوتاه و صریح: چی ذخیره می‌شه، کجا، تا کی، و چطور پاکش کنید.

## دعوت اختصاصی (با بات)

**چی ذخیره می‌شه**
- شماره‌ی چت تلگرام سازنده‌ی دعوت (برای رسوندن جواب به خودش).
- اسمی که سازنده برای طرف مقابل نوشته، پیام کوتاه (اگه گذاشته)، زبان صفحه و زمان ساخت.
- چیزهایی که طرف مقابل خودش توی صفحه انتخاب می‌کنه: اسم، «بله»، روز قرار، نوع قرار، جای قرار (اسم یا پینی که خودش زده)، ساعت و پیام کوتاه آخر.
- اگه سازنده Username داشته باشه و Start بزنه، Username و شماره‌ی چتش برای «لینک عمومی» ثبت می‌شه.

**چی ذخیره نمی‌شه**
- آی‌پی، کشور، مدل گوشی یا مرورگر بازدیدکننده.
- موقعیت مکانی بازدیدکننده. دکمه‌ی «شهرم رو تشخیص بده» اگه با اجازه‌ی خودش زده بشه، فقط روی دستگاه خودش کار می‌کنه و مختصاتش نه ذخیره می‌شه نه می‌ره.

**کجا و تا کی**
- روی پایگاه داده‌ی Cloudflare D1.
- هر دعوت **۷ روز** بعد از ساخت همراه با جواب‌هاش کامل پاک می‌شه.
- سازنده با `/mine` هر دعوت رو زودتر حذف می‌کنه و با `/forget` همه‌ی اطلاعاتش (دعوت‌ها و ثبت‌نام) پاک می‌شه.

**کی می‌بینه؟**
- جواب هر دعوت فقط توی تلگرام **سازنده‌ی همون دعوت** می‌رسه.
- بات محتوای دعوت‌ها رو برای صاحب پروژه نمی‌فرسته؛ صاحب پروژه فقط آمار کلی (تعداد) می‌بینه.
- شفاف: چون پایگاه داده روی حساب صاحب پروژه اجرا می‌شه، او از نظر فنی به داده دسترسی داره.

## لینک عمومی (حالت قبلی)

- بازدیدکننده می‌تونه آیدی تلگرام کسی که لینک رو فرستاده بنویسه (اختیاری؛ «ننویسم» داره).
- جواب‌ها (اسم، انتخاب‌ها، زمان، کشور و مرورگر) توی یه مخزن **خصوصی** گیت‌هاب صاحب پروژه ذخیره می‌شن. حذف فایل، تاریخچه‌ی کامیت‌های گیت‌هاب رو پاک نمی‌کنه.

## محدودیت‌ها و جلوگیری از سوءاستفاده

- هر نفر روزی ۳ دعوت می‌تونه بسازه. توی پیام لینک مجاز نیست.
- برای جلوگیری از حمله، آی‌پی فقط به‌صورت هش کوتاه‌شده و چند دقیقه‌ای برای شمارش درخواست‌ها نگه داشته می‌شه و کنار جواب‌ها ذخیره نمی‌شه.
- بات فقط به کسانی پیام می‌ده که خودشون با بات حرف زدن. به آیدی‌های ناشناس پیام نمی‌فرسته.

## تماس

سؤال، درخواست حذف یا گزارش سوءاستفاده: [@es_gehtt](https://t.me/es_gehtt)

</div>

---

# 🔒 Privacy (Ghased / Love Page)

**Personal invitations (bot).** Stored: the creator's Telegram chat number (to deliver answers), the recipient's name and optional short message the creator wrote, the page language, creation time, and what the recipient chooses on the page (name, yes, day, kind of date, place they typed or pinned, time, short note). If the creator has a Username and presses Start, the Username and chat number are registered for the public-link mode. **Not stored:** IP, country, device or browser, or the visitor's location (the optional "detect my city" button runs on the visitor's own device and sends nothing).

**Where and for how long.** Cloudflare D1. Each invitation and its answers are deleted automatically **7 days** after creation. The creator can delete one invitation with `/mine` or everything with `/forget`.

**Who sees it.** Answers go only to the creator of that invitation. The bot does not forward invitation content to the project owner (only overall counts). For transparency: the database runs on the owner's account, so the owner technically has access.

**Public link (original mode).** Answers (name, choices, time, country, browser) are saved in a private GitHub repository of the owner. Deleting a file does not erase git history.

**Limits and abuse.** 3 invitations per person per day; no links in messages. For abuse protection a short hashed IP is kept for a few minutes to count requests; it is not stored with answers. The bot only messages people who started a chat with it.

**Contact.** Questions, deletion requests or abuse reports: [@es_gehtt](https://t.me/es_gehtt)
