معماری PriceStageTrader

نسخه 1.0

1. اصول

- معماری ماژولار و جداسازی منطق قیمت، مراحل، ریسک، سفارش و اعلان
- یک نقطه ورود اصلی در فایل EA
- جلوگیری از سفارش تکراری با State Machine، Symbol و Magic Number
- رفتار Fail-safe: در وضعیت مبهم، توقف و اعلان
- اعتبارسنجی ورودی‌ها پیش از شروع و پیش از ارسال سفارش

2. ساختار پیشنهادی

PriceStageTrader/
├── PriceStageTrader.mq5
├── Include/
│   ├── Inputs.mqh
│   ├── Models.mqh
│   ├── PriceEngine.mqh
│   ├── StageManager.mqh
│   ├── RiskManager.mqh
│   ├── TradeManager.mqh
│   ├── AlertManager.mqh
│   └── StateManager.mqh
├── Documentation/
│   ├── Requirements.md
│   └── Architecture.md
└── Tests/
    └── TestPlan.md

3. مسئولیت ماژول‌ها

- PriceStageTrader.mq5: رویدادهای OnInit، OnTick، OnTradeTransaction و OnDeinit؛ هماهنگ‌کننده ماژول‌ها.
- Inputs.mqh: تعریف و گروه‌بندی ورودی‌های کاربر؛ بدون منطق معاملاتی.
- Models.mqh: انواع داده مشترک مانند StageDirection، StageId و CycleState.
- PriceEngine.mqh: دریافت Bid و مشخصات نماد، بررسی Quote و Tick Size.
- StageManager.mqh: نگهداری Reference Price و تشخیص مراحل تا C، تشخیص جهت و پردازش جهش چندمرحله‌ای پیش از C؛ پس از فعال‌شدن C برای باقی چرخه غیرفعال می‌شود.
- RiskManager.mqh: اعتبارسنجی Lot، Tick Size، TP/SL، Stop Level و محدودیت‌های نماد.
- TradeManager.mqh: بررسی پوزیشن‌های موجود، ارسال سفارش، بررسی ResultRetcode، پایش پوزیشن باز و تشخیص بسته‌شدن کامل.
- AlertManager.mqh: اعلان مرحله C، نتیجه سفارش، هشدار نزدیک TP/SL و پایان چرخه؛ جلوگیری از تکرار.
- StateManager.mqh: انتقال وضعیت، ذخیره و بازیابی امن چرخه و تطبیق با پوزیشن واقعی.

4. جریان اصلی

راه‌اندازی

1. OnInit ورودی‌ها را می‌خواند.
2. RiskManager اعتبار اولیه را بررسی می‌کند.
3. StateManager وضعیت ذخیره‌شده و پوزیشن‌های Symbol/Magic را بررسی می‌کند.
4. در صورت اعتبار، EA وارد Ready/Tracking می‌شود؛ در وضعیت مبهم متوقف می‌شود.

هر Tick پیش از C

1. PriceEngine یک Tick معتبر می‌گیرد.
2. StageManager آستانه‌های کامل را تا C به‌ترتیب پردازش می‌کند.
3. با فعال‌شدن C، StageManager فوراً برای باقی چرخه غیرفعال می‌شود و جهت محرک به TradeManager تحویل داده می‌شود.
4. RiskManager تنظیمات سناریو را اعتبارسنجی می‌کند.
5. TradeManager فقط یک درخواست ورود ارسال می‌کند.
6. نتیجه درخواست به StateManager و AlertManager گزارش می‌شود.

هنگام بازبودن پوزیشن

- پوزیشن با Symbol و Magic Number شناسایی می‌شود.
- فاصله قیمت تا TP و SL پایش می‌شود.
- ثبت و پردازش D/E/F کاملاً متوقف است.
- هشدار هر هدف فقط یک بار صادر می‌شود.
- دریافت Tick ادامه دارد، اما StageManager دیگر اجرا نمی‌شود.
- فقط TradeManager و AlertManager مسئول پایش پوزیشن و هشدارها هستند.
- EA صرف نزدیک‌شدن به هدف، پوزیشن را نمی‌بندد.

پایان معامله

OnTradeTransaction رویداد را دریافت می‌کند؛ وضعیت واقعی پوزیشن دوباره بررسی می‌شود؛ پس از بسته‌شدن کامل، چرخه Stopped و اعلان پایان صادر می‌شود.

5. نکات فنی MQL5

- دریافت Tick با SymbolInfoTick.
- دریافت مشخصات نماد با SymbolInfoDouble و SymbolInfoInteger.
- نرمال‌سازی قیمت بر اساس SYMBOL_TRADE_TICK_SIZE و Digits؛ Digits به‌تنهایی کافی نیست.
- اعتبارسنجی حجم با SYMBOL_VOLUME_MIN، SYMBOL_VOLUME_MAX و SYMBOL_VOLUME_STEP.
- بررسی ResultRetcode؛ مقدار بازگشتی تابع ارسال سفارش به‌تنهایی تضمین‌کننده اجرای نهایی نیست.
- استفاده از OnTradeTransaction همراه با بررسی مجدد وضعیت واقعی حساب.
- پشتیبانی آگاهانه از حساب‌های Netting و Hedging.
- استفاده از Magic Number اختصاصی و کنترل Symbol.
- داده ذخیره‌شده باید کلید یکتا و نسخه داشته باشد.

6. انتقال وضعیت

وضعیت| رویداد| وضعیت بعد
Uninitialized| ورودی معتبر و بازیابی ایمن| Ready
Ready| شروع چرخه| Tracking
Tracking| فعال‌شدن C و غیرفعال‌سازی StageManager| Trade Submitted
Trade Submitted| سفارش موفق و پوزیشن موجود| Position Open
Trade Submitted| رد سفارش یا وضعیت نامعلوم| Error
Position Open| بسته‌شدن کامل| Stopped
Stopped| Reset معتبر و بدون پوزیشن| Ready
هر وضعیت| خطای بحرانی/ناسازگاری| Error

هیچ انتقال خودکاری از Error به Tracking مجاز نیست.

7. مدیریت خطا

- Tick نامعتبر: بدون سفارش؛ ثبت خطا.
- ورودی نامعتبر: عدم شروع.
- محدودیت حجم یا قیمت: عدم ارسال سفارش.
- سفارش ردشده: توقف و اعلان؛ بدون Retry خودکار.
- پوزیشن ناشناخته با همان Symbol/Magic: جلوگیری از ورود جدید.
- Restart با وضعیت مبهم: توقف و درخواست بررسی دستی.
- پس از قطع اتصال: پس از وصل‌شدن، وضعیت واقعی حساب دوباره بررسی شود.

8. محیط اجرا

EA روی MT5 دسکتاپ ویندوز یا VPS اجرا می‌شود. اپ MT5 اندروید فقط برای مشاهده حساب و دریافت اعلان مناسب است و اجرای MQL5 EA یا Strategy Tester را میزبانی نمی‌کند.
