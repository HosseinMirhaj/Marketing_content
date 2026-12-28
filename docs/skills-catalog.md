# دسته‌بندی اسکیل‌ها

<div dir="rtl">

اطلاعات این صفحه در ۲۸ دسامبر ۲۰۲۶ از خود ریپوها خوانده شده است. تعداد ستاره‌ها و امکانات عوض می‌شوند.

- [دسته‌بندی بر اساس کار](#دسته‌بندی-بر-اساس-کار)
- [معرفی بسته‌ها](#معرفی-بسته‌ها)
- [نصب](#نصب)
- [تداخل‌ها و نکته‌های مهم](#تداخل‌ها-و-نکته‌های-مهم)

## دسته‌بندی بر اساس کار

ستون «دستور فارسی» از بستهٔ امید خاوری است. معادل آن در بستهٔ ehsan6793 با الگوی `/ig-…-fa` و در بستهٔ Z-Hp و نسخهٔ اصلی با الگوی `/ig-…` است؛ مثلاً `/insta-reel` برابر است با `/ig-reel-fa` و `/ig-reel`.

| دسته | کار | دستور فارسی | مکمل انگلیسی |
|---|---|---|---|
| ۱. تحقیق و ایده | پیدا کردن ریلزهای موفق حوزه | `/insta-viral` | `reel-analyzer`، `trend-spotter`، `comment-mining` (Ootto)، `ig-audience-insights` (sergebulaev) |
| | ایده‌پردازی انبوه | – | `viral-short-form-ideas` (vyral)، `content-pillar-builder` (Ootto) |
| ۲. هوک و سناریو | هوک امتیازدار، سناریو و زمان‌بندی | `/insta-reel` | `viral-hooks`، `viral-instagram-reels` (vyral)، `reel-scripter` (Ootto) |
| | درآوردن فرمول هوک از یک ریلز | – | `ig-hook-extractor` (sergebulaev) |
| ۳. ساخت ویدیو | تبدیل سلفی به ریلز | [persian-reel](#ساخت-ویدیو)، `/reel-story`، `/reel-split` | – |
| | انیمیشن از روی متن | – | `/hyperframes` |
| | فهرست پلان‌ها و کاور | – | `b-roll-shot-list`، `cover-thumbnail-brief` (Ootto) |
| ۴. کاروسل و استوری | کاروسل ۱۰۸۰×۱۳۵۰ | `/insta-carousel` | `ig-carousel-planner` (sergebulaev) |
| | استوری روزانه | `/insta-story` | `story-sequencer` (Ootto) |
| ۵. کپشن و ویرایش | کپشن، هشتگ و دعوت به اقدام | `/insta-caption` | `viral-captions-and-ctas` (vyral)، `ig-hashtag-strategist` (sergebulaev) |
| | حذف لحن ماشینی | `/insta-human` | برای متن فارسی از ابزار انگلیسی استفاده نکن ([چرا؟](#تداخل‌ها-و-نکته‌های-مهم)) |
| ۶. برنامه‌ریزی | برنامهٔ هفته | `/insta-plan` | `ig-content-planner` (sergebulaev)، `content-calendar` (Ootto) |
| | یک محتوای بلند به چند پست | `/insta-repurpose` | `ig-repurposer` (sergebulaev) |
| ۷. تعامل و فروش | جواب کامنت‌های خودت | `/insta-reply` | – |
| | کامنت زیر پست دیگران | `/insta-comment` | – |
| | دایرکت و پیگیری | `/insta-dm` | `dm-script-writer` (Ootto) |
| ۸. رشد و تحلیل | نمرهٔ پروفایل از ۱۰۰ | `/insta-profile` | `ig-profile-optimizer` (sergebulaev) |
| | تحلیل پست‌های قبلی | `/insta-audit` | `reel-scorecard`، `analytics-readout` (Ootto) |

## معرفی بسته‌ها

### متن فارسی: فقط یکی را انتخاب کن

هر سه از روی [instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) ساخته شده‌اند، ۱۳ اسکیل دارند و لایسنسشان MIT است. هر سه تازه‌اند و هنوز ستاره‌ای ندارند، ولی تست‌های خودشان اجرا و قبول شد (ستون آخر).

| بسته | دستورها | فرق اصلی | مناسب برای | تست |
|---|---|---|---|---|
| [omidkhavari1708-pixel/instagram-agent-fa](https://github.com/omidkhavari1708-pixel/instagram-agent-fa) | `/insta-reel` و… | ۲۷ فرمول هوک، تبدیل کتابی به گفتاری، تقویم شمسی و ساعت تهران | پیشنهاد اصلی | ۳۱ از ۳۱ |
| [ehsan6793/instagram-agent-skill-fa](https://github.com/ehsan6793/instagram-agent-skill-fa) | `/ig-reel-fa` و… | ۲۹ فرمول هوک، از جمله فرمول «جواب قیمت»؛ تومان و کامنت‌های «قیمت؟» | پیج فروشگاهی و خدماتی | ۵۲ از ۵۲ |
| [Z-Hp/instagram-agent-skill-fa](https://github.com/Z-Hp/instagram-agent-skill-fa) | `/ig-reel` و… | ۲۶ فرمول؛ بازخوردهایت را به‌صورت قاعده در `feedback.md` نگه می‌دارد | پیج آموزشی، به‌ویژه آموزش هوش مصنوعی | ۷۰ از ۷۰ |

### متن انگلیسی: مکمل

| بسته | تعداد | ستاره | به چه درد می‌خورد |
|---|---|---|---|
| [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | ۱۳ | حدود ۱۴٬۷۰۰ | نسخهٔ اصلی؛ فقط برای محتوای انگلیسی |
| [sergebulaev/instagram-skills](https://github.com/sergebulaev/instagram-skills) | ۹ | حدود ۱٬۱۰۰ | کپشن، هوک، هشتگ و برنامه. انتشار خودکار (Publora) و دادهٔ واقعی (Apify) اختیاری‌اند و کلید API می‌خواهند |
| [vyralcontent/content-skills](https://github.com/vyralcontent/content-skills) | ۷ | حدود ۵۸۰ | هوک، ایده‌پردازی و نکته‌های اختصاصی Reels، TikTok و Shorts؛ رسماً با Claude و Cursor |
| [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) | ۵۷ | حدود ۷۸۰ | تحلیل ریلز، سناریو و شات‌لیست. `clone-yourself` پولی است |

### ساخت ویدیو

| ابزار | ورودی | خروجی | سیستم لازم |
|---|---|---|---|
| [persian-reel](https://github.com/aradazr/persian-reel) | سلفی خام | پنل گرافیکی بالا، زیرنویس فارسی هماهنگ، افکت و موزیک | مک یا لینوکس (ویندوز فقط با WSL)، Node 22+، Python 3.10+، ffmpeg، Chrome؛ با Claude Code و Codex |
| [Arta Edit Studio](https://github.com/Jenesyx/arta-edit-studio) | سلفی خام یا ادیت‌شده | `/reel-story` تمام‌صفحه و پرانرژی، `/reel-split` پنل آرام آموزشی | Claude Code، Python 3.10+، Node 18+، ffmpeg، ۱۶ گیگ رم، ۱۰ گیگ فضا؛ روی ویندوز ۱۱ تست شده |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | متن، لینک یا فیلم | موشن‌گرافیک و انیمیشن؛ موتور رندر دو ابزار بالا | Node 22.19+ و ffmpeg |
| [FFmpeg](https://ffmpeg.org) | ویدیو و صدا | برش، تبدیل و میکس | همهٔ سیستم‌ها |
| [Whisper](https://github.com/openai/whisper) | صدا | متن زمان‌بندی‌شده برای زیرنویس | Python و ffmpeg؛ برای فارسی مدل `large-v3` |

**Arta به‌صورت پیش‌فرض زیرنویس نمی‌گذارد.** اگر زیرنویس می‌خواهی در دستور `/reel-story` بگو، یا از persian-reel استفاده کن.

## نصب

قبل از نصب، محتوای هر ریپو را نگاه کن. اسکیل با دسترسی کامل ایجنت روی کامپیوترت اجرا می‌شود.

### بستهٔ فارسی پیشنهادی

مک و لینوکس:

</div>

```bash
git clone https://github.com/omidkhavari1708-pixel/instagram-agent-fa.git
mkdir -p ~/.claude/skills ~/.claude/instagram
cp -r instagram-agent-fa/skills/insta-* ~/.claude/skills/
cp instagram-agent-fa/templates/voice.md ~/.claude/instagram/voice.md
```

<div dir="rtl">

اگر از قبل `voice.md` داری، خط آخر را نزن؛ فایلت را بازنویسی می‌کند.

ویندوز (PowerShell):

</div>

```powershell
git clone https://github.com/omidkhavari1708-pixel/instagram-agent-fa.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills", "$HOME\.claude\instagram" | Out-Null
Copy-Item -Recurse instagram-agent-fa\skills\insta-* "$HOME\.claude\skills\"
Copy-Item instagram-agent-fa\templates\voice.md "$HOME\.claude\instagram\voice.md"
```

<div dir="rtl">

یا به‌صورت پلاگین در Claude Code. از هر گروه فارسی فقط یکی را نصب کن:

</div>

```
/plugin marketplace add omidkhavari1708-pixel/instagram-agent-fa
/plugin install instagram-agent-fa@instagram-agent-fa

/plugin marketplace add ehsan6793/instagram-agent-skill-fa
/plugin install instagram-agent-fa@instagram-agent-skill-fa

/plugin marketplace add Z-Hp/instagram-agent-skill-fa
/plugin install instagram-agent-fa@instagram-agent-skill-fa
```

<div dir="rtl">

### مکمل‌های انگلیسی

</div>

```bash
# vyral: Claude Code و Cursor
npx skills add vyralcontent/content-skills --skill viral-instagram-reels
npx skills add vyralcontent/content-skills --skill viral-short-form-ideas

# sergebulaev: بدون --full-depth فقط یک اسکیل کلی نصب می‌شود
npx skills add sergebulaev/instagram-skills --full-depth

# Ootto: فقط اسکیل‌هایی که لازم داری
npx skills add Ootto-AI/claude-content-skills --skill reel-analyzer
```

<div dir="rtl">

### ابزارهای ویدیو

</div>

```bash
# persian-reel (مک و لینوکس)
git clone https://github.com/aradazr/persian-reel ~/.claude/skills/persian-reel

# HyperFrames
npx skills add heygen-com/hyperframes                               # Claude Code، Cursor، Codex
gemini extensions install https://github.com/heygen-com/hyperframes # Gemini CLI

# Whisper
pip install -U openai-whisper

# Arta: پوشه را در Claude Code باز کن و /reel-setup را بزن
git clone https://github.com/Jenesyx/arta-edit-studio.git
```

<div dir="rtl">

persian-reel و Arta فونت فارسی همراه ندارند. [وزیرمتن](https://github.com/rastikerdar/vazirmatn) رایگان است.

## تداخل‌ها و نکته‌های مهم

1. **Z-Hp و نسخهٔ اصلی انگلیسی را با هم نصب نکن.** هر ۱۳ نام دستورشان یکی است و یکی روی دیگری نوشته می‌شود.
2. **نام پلاگین هر سه بستهٔ فارسی `instagram-agent-fa` است.** برای همین در دستور نصب، بخش بعد از `@` را بنویس. نام مارکت‌پلیس ehsan6793 و Z-Hp هم یکی است، پس این دو را با روش پلاگین کنار هم نگذار.
3. **ابزار انسانی‌ساز نسخهٔ انگلیسی، متن فارسی را خراب می‌کند.** در تست ما هر ۴ نیم‌فاصلهٔ جمله را پاک کرد («می‌خواهم» شد «میخواهم»). هر سه نسخهٔ فارسی هر ۴ تا را نگه داشتند.
4. **سقف هشتگ اینستاگرام ۵ تاست** ([راهنمای اینستاگرام](https://help.instagram.com/351460621611097)). اسکیل `caption-and-hashtags` از Ootto هنوز ۱۲ تا ۱۵ هشتگ پیشنهاد می‌دهد؛ برای هشتگ از آن استفاده نکن.
5. **امتیاز هوک پیش‌بینی ویو نیست.** سازندهٔ اصلی می‌گوید ابزار هوک بد را خوب تشخیص می‌دهد، ولی در جدا کردن ریلز موفق از ناموفق تقریباً شانسی است. نسخه‌های فارسی هم روی دادهٔ فارسی کالیبره نشده‌اند.
6. **`voice.md` مشترک است.** هر سه بستهٔ فارسی و نسخهٔ اصلی `~/.claude/instagram/voice.md` را می‌خوانند؛ اگر بسته را عوض کنی لازم نیست دوباره پرش کنی.
7. **رمز اینستاگرام را به هیچ اسکیلی نده** و سراغ کامنت، فالو یا دایرکت انبوه خودکار نرو؛ خلاف قوانین اینستاگرام است و حساب را محدود می‌کند.

</div>
