PowerShell یکی از ابزارهای قدرتمند ویندوز برای مدیریت سیستم، خودکارسازی عملیات و توسعه نرم‌افزار است. با وجود اینکه بسیاری از توسعه‌دهندگان از PowerShell فقط برای اجرای چند دستور ساده استفاده می‌کنند، این ابزار قابلیت‌های بسیار گسترده‌تری دارد و می‌تواند به بخش مهمی از گردش کار روزانه توسعه نرم‌افزار تبدیل شود.

در این راهنما، PowerShell را از سطح مقدماتی تا کاربردهای پیشرفته و عملی بررسی می‌کنیم؛ با تمرکز ویژه بر توسعه‌دهندگان Go که در محیط ویندوز فعالیت می‌کنند.

چرا یادگیری PowerShell برای توسعه‌دهندگان مهم است؟

در پروژه‌های واقعی، توسعه‌دهنده فقط با نوشتن کد سروکار ندارد. مدیریت فایل‌ها و پوشه‌ها، اجرای سرویس‌ها، بررسی پردازش‌ها، کنترل پورت‌های شبکه، تحلیل لاگ‌ها، اجرای تست‌ها و مدیریت پایگاه داده نیز بخشی از کار روزانه هستند.

PowerShell این امکان را فراهم می‌کند که بسیاری از این عملیات را به شکل ساختاریافته، قابل تکرار و خودکار انجام دهیم.

یکی از ویژگی‌های مهم PowerShell کار با Objectها به‌جای پردازش صرف متن است. به همین دلیل می‌توان خروجی یک دستور را مستقیماً به دستور دیگری منتقل کرد، اطلاعات موردنیاز را فیلتر کرد و گزارش‌های کاربردی ساخت.

در این آموزش چه چیزهایی یاد می‌گیریم؟

۱. آشنایی با PowerShell

با محیط PowerShell، نحوه اجرای دستورات، ساختار Verb-Noun، راهنمای داخلی و تفاوت PowerShell با محیط‌های سنتی خط فرمان آشنا می‌شویم.

۲. مدیریت فایل‌ها و پوشه‌ها

یاد می‌گیریم چگونه فایل‌ها و پوشه‌ها را ایجاد، حذف، کپی، جابه‌جا و بررسی کنیم؛ ساختار پروژه را نمایش دهیم و فایل‌های موردنیاز را با فیلترهای مختلف پیدا کنیم.

۳. جست‌وجو و تحلیل سورس‌کد

با ابزارهایی مانند Select-String، Regular Expression و Pipeline می‌توانیم توابع، متغیرها، عبارت‌های مشخص و خطاهای احتمالی را در تعداد زیادی فایل جست‌وجو کنیم.

۴. مدیریت پردازش‌ها، سرویس‌ها و پورت‌های شبکه

بررسی پردازش‌های در حال اجرا، شناسایی PID، مدیریت Windows Service، پیدا کردن برنامه‌های استفاده‌کننده از پورت‌ها و بررسی وضعیت اتصال شبکه را با مثال‌های عملی یاد می‌گیریم.

۵. متغیرها، آرایه‌ها و Pipeline

با متغیرها، Arrayها، Hashtableها، Objectها و ابزارهایی مانند Where-Object، Select-Object و Sort-Object آشنا می‌شویم تا بتوانیم داده‌ها را بهتر پردازش کنیم.

۶. نوشتن اسکریپت‌های قابل استفاده مجدد

در این بخش ساخت فایل‌های PS1، تعریف تابع، دریافت پارامتر، اعتبارسنجی ورودی، مدیریت خطا و ساخت ابزارهای مدیریتی را بررسی می‌کنیم.

۷. مدیریت چرخه توسعه Go

یاد می‌گیریم چگونه با PowerShell عملیات متداول توسعه Go را مدیریت کنیم؛ از بررسی محیط Go و اجرای gofmt تا اجرای go test، go vet، Race Detector و go build.

همچنین نحوه ذخیره خروجی تست‌ها، بررسی Exit Code و ساخت گردش‌کارهای خودکار Build و Test را بررسی خواهیم کرد.

۸. لاگ‌گیری و عیب‌یابی پروژه‌ها

با روش‌های جمع‌آوری، فیلتر، جست‌وجو و تحلیل لاگ‌ها آشنا می‌شویم. همچنین یاد می‌گیریم چگونه خطاها را همراه با خطوط قبل و بعد آن‌ها بررسی کنیم و مسیر وقوع یک مشکل را بهتر تشخیص دهیم.

۹. مدیریت PostgreSQL و سرویس‌های محلی ویندوز

در این بخش بررسی سرویس‌های PostgreSQL، MongoDB و Redis، آزمایش اتصال، اجرای دستورات psql، مدیریت متغیرهای محیطی و بررسی Migrationها را با PowerShell تمرین می‌کنیم.

۱۰. مطالعات موردی پروژه‌های واقعی

در این فصل کاربرد PowerShell را در دو نوع پروژه واقعی بررسی می‌کنیم:

GoStorage: مدیریت سرویس‌های مستقل، بررسی Health، کنترل Nodeها، آزمایش API و بررسی صحت فایل‌های ذخیره‌شده.

NeuroCallAi: بررسی مراحل پردازش صوت، تحلیل لاگ‌های SIP و RTP، بررسی Workerها، مدیریت DLLهای Native و اجرای تست‌های وابسته به کتابخانه‌های خارجی.

۱۱. مدیریت مدل‌های صوتی و وابستگی‌های Native

نحوه بررسی فایل‌های مدل، فایل‌های JSON، Vocabulary، Hash فایل‌ها، معماری DLLها و وابستگی‌های Native را یاد می‌گیریم.

۱۲. امنیت و الگوهای حرفه‌ای PowerShell

در فصل پایانی درباره مدیریت خطا، جلوگیری از عملیات ناخواسته، محافظت از اطلاعات حساس، قابلیت اجرای مجدد اسکریپت‌ها و نوشتن ابزارهای قابل نگهداری صحبت می‌کنیم.

این آموزش برای چه کسانی مناسب است؟

توسعه‌دهندگان Go که از ویندوز استفاده می‌کنند. برنامه‌نویسانی که می‌خواهند عملیات تکراری پروژه را خودکار کنند. افرادی که با PostgreSQL، MongoDB و Redis کار می‌کنند. توسعه‌دهندگانی که نیاز به تحلیل لاگ و عیب‌یابی پروژه دارند. کسانی که با پروژه‌های چندسرویسی، کتابخانه‌های Native و فایل‌های مدل سروکار دارند. افرادی که می‌خواهند از دستورات پراکنده به سمت نوشتن اسکریپت‌های مدیریتی حرفه‌ای حرکت کنند. هدف این مجموعه چیست؟

هدف فقط حفظ کردن دستورات PowerShell نیست. هدف این است که بتوانیم از این ابزار برای مدیریت بهتر محیط توسعه، کاهش عملیات دستی، تشخیص سریع‌تر مشکلات و ساخت گردش‌کارهای قابل تکرار استفاده کنیم.

تمام مطالب همراه با مثال‌ها و سناریوهای عملی نوشته شده‌اند تا بتوانید مفاهیم را در محیط واقعی توسعه نرم‌افزار آزمایش کنید.

مشاهده نسخه کامل آموزش و مثال‌ها

نسخه کامل و به‌روز این راهنما به همراه مثال‌ها و کدهای PowerShell در مخزن GitHub قرار دارد:


می‌توانید 
[سایت](https://www.my-home.ir/blogs/powershell-for-go-developers-windows)

 را مشاهده کنید، مثال‌ها را در محیط ویندوز خود اجرا کنید.

<p align="center">
  <img src="./b.jpg" alt="Minigo - Distributed Object Storage" width="600">
</p>

# راهنمای جامع PowerShell برای توسعه‌دهندگان Go در ویندوز

## از دستورات پایه تا مدیریت و عیب‌یابی پروژه‌های واقعی

### مقدمه

PowerShell فقط یک محیط برای اجرای چند دستور ویندوز نیست؛ یک محیط خط فرمان و زبان اسکریپت‌نویسی قدرتمند است که می‌تواند بخش بزرگی از کارهای روزمره یک توسعه‌دهنده را خودکار کند.

با PowerShell می‌توانیم فایل‌ها و پوشه‌ها را مدیریت کنیم، پردازش‌ها را بررسی و کنترل کنیم، پورت‌های شبکه را عیب‌یابی کنیم، خروجی برنامه‌ها را در فایل ذخیره کنیم، لاگ‌ها را تحلیل کنیم، ابزارهای توسعه را اجرا کنیم و حتی فرایند Build و Test پروژه‌های Go را به شکل خودکار درآوریم.

اهمیت این ابزار زمانی بیشتر مشخص می‌شود که با پروژه‌های واقعی و چندبخشی کار می‌کنیم؛ پروژه‌هایی که ممکن است هم‌زمان به سرویس‌های دیتابیس، پردازش صوت، کتابخانه‌های Native، فایل‌های مدل، ارتباطات شبکه و چندین پردازش مستقل وابسته باشند.

هدف این مقاله آموزش PowerShell از طریق مثال‌های عملی و نزدیک به نیازهای توسعه نرم‌افزار است.

---

# فصل اول: آشنایی با PowerShell

## ۱.۱. PowerShell چیست؟

PowerShell یک محیط تعاملی و زبان اسکریپت‌نویسی است که برای مدیریت سیستم، خودکارسازی عملیات و اجرای ابزارهای توسعه استفاده می‌شود.

در محیط‌های سنتی خط فرمان، معمولاً خروجی دستورها به‌صورت متن منتقل می‌شود. اما PowerShell علاوه بر متن، با آبجکت‌های ساخت‌یافته کار می‌کند. این ویژگی اجازه می‌دهد خروجی یک دستور را مستقیماً به دستور دیگری بدهیم و روی ویژگی‌های آن فیلتر یا پردازش انجام دهیم.

برای مثال، به‌جای اینکه خروجی تمام پردازش‌های ویندوز را به‌صورت متن دریافت و با ابزارهای متنی جست‌وجو کنیم، می‌توانیم مستقیماً پردازش‌ها را بر اساس نام فیلتر کنیم.

```powershell
Get-Process
```

نمایش پردازش‌هایی که نام آن‌ها شامل Go است:

```powershell
Get-Process |
    Where-Object {
        $_.ProcessName -match "go"
    }
```

در این مثال، `Get-Process` اطلاعات پردازش‌ها را تولید می‌کند و `Where-Object` فقط مواردی را نگه می‌دارد که شرط موردنظر را داشته باشند.

## ۱.۲. اجرای PowerShell

برای باز کردن PowerShell می‌توان از منوی Start ویندوز عبارت PowerShell را جست‌وجو کرد.

همچنین می‌توان از Windows Terminal استفاده کرد و یک تب PowerShell باز کرد.

برای مشاهده مسیر فعلی:

```powershell
Get-Location
```

برای تغییر مسیر:

```powershell
Set-Location C:\xampp\htdocs
```

یا به شکل کوتاه‌تر:

```powershell
cd C:\xampp\htdocs
```

برای رفتن به پوشه بالاتر:

```powershell
Set-Location ..
```

برای رفتن به ریشه درایو جاری:

```powershell
Set-Location \
```

## ۱.۳. شناخت دستورها و راهنمای داخلی

یکی از قابلیت‌های مهم PowerShell، سیستم راهنمای داخلی آن است.

برای مشاهده راهنمای یک دستور:

```powershell
Get-Help Get-Process
```

برای مشاهده مثال‌های کاربردی:

```powershell
Get-Help Get-Process -Examples
```

برای مشاهده راهنمای کامل‌تر:

```powershell
Get-Help Get-Process -Full
```

برای جست‌وجوی دستورهایی که با یک مفهوم مرتبط هستند:

```powershell
Get-Command *Process*
```

مثلاً:

```powershell
Get-Command *Service*
```

این دستورها کمک می‌کنند بدون حفظ کردن تمام فرمان‌ها، ابزار مناسب را پیدا کنیم.

## ۱.۴. ساختار نام‌گذاری دستورها

بسیاری از دستورهای PowerShell از الگوی زیر پیروی می‌کنند:

```text
Verb-Noun
```

یعنی ابتدا عملیاتی که قرار است انجام شود و سپس موضوع عملیات نوشته می‌شود.

چند نمونه:

| دستور | کاربرد |
|---|---|
| `Get-Process` | دریافت اطلاعات پردازش‌ها |
| `Stop-Process` | متوقف کردن پردازش |
| `Get-Service` | مشاهده سرویس‌ها |
| `Get-ChildItem` | مشاهده فایل‌ها و پوشه‌ها |
| `Set-Location` | تغییر مسیر جاری |
| `Get-Content` | خواندن محتوای فایل |
| `Set-Content` | نوشتن محتوا در فایل |
| `Select-String` | جست‌وجوی متن در فایل‌ها |

این الگوی نام‌گذاری باعث می‌شود حتی اگر نام دقیق یک دستور را ندانیم، بتوانیم با جست‌وجوی فعل یا موضوع آن را پیدا کنیم.

## ۱.۵. تفاوت دستورهای کوتاه و نام کامل

در PowerShell بعضی دستورها دارای نام مستعار یا Alias هستند.

برای مثال:

```powershell
Get-ChildItem
```

معادل رایج:

```powershell
dir
```

و:

```powershell
Set-Location
```

معادل:

```powershell
cd
```

برای اسکریپت‌های جدی و قابل‌نگهداری، بهتر است تا حد امکان از نام کامل دستورها استفاده کنیم؛ چون خوانایی کد بیشتر می‌شود و وابستگی به Aliasهای محیط کاهش پیدا می‌کند.

## ۱.۶. مشاهده اطلاعات سیستم

هنگام عیب‌یابی یک پروژه، گاهی لازم است مشخصات سیستم و نسخه ویندوز را بررسی کنیم.

برای مشاهده اطلاعات ویندوز:

```powershell
Get-ComputerInfo |
    Select-Object WindowsProductName, WindowsVersion, OsBuildNumber, OsArchitecture
```

برای مشاهده اطلاعات پردازنده:

```powershell
Get-CimInstance Win32_Processor |
    Format-List Name, Manufacturer, NumberOfCores, NumberOfLogicalProcessors
```

برای بررسی معماری پردازنده:

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name, Caption, AddressWidth
```

این اطلاعات هنگام بررسی سازگاری برنامه‌ها، کتابخانه‌های Native و فایل‌های DLL اهمیت دارند. برای مثال، در پروژه‌ای که از کتابخانه‌های Native استفاده می‌کند، معماری فایل اجرایی و کتابخانه‌های وابسته باید با یکدیگر سازگار باشند.

---

# فصل دوم: مدیریت مسیرها، فایل‌ها و پوشه‌ها

مدیریت فایل‌ها یکی از پرکاربردترین بخش‌های PowerShell در کار توسعه نرم‌افزار است.

## ۲.۱. مشاهده فایل‌ها و پوشه‌ها

برای مشاهده محتویات مسیر جاری:

```powershell
Get-ChildItem
```

برای مشاهده فقط پوشه‌ها:

```powershell
Get-ChildItem -Directory
```

برای مشاهده فقط فایل‌ها:

```powershell
Get-ChildItem -File
```

برای مشاهده محتویات یک مسیر مشخص:

```powershell
Get-ChildItem C:\xampp\htdocs
```

برای مشاهده تمام فایل‌ها و پوشه‌های زیرمجموعه:

```powershell
Get-ChildItem -Recurse
```

برای مشاهده فایل‌های بازگشتی:

```powershell
Get-ChildItem -Recurse -File
```

در پروژه‌های بزرگ، خروجی `-Recurse` می‌تواند بسیار حجیم باشد. بنابراین بهتر است آن را با فیلترهای مناسب ترکیب کنیم.

مثلاً برای مشاهده فایل‌های Go:

```powershell
Get-ChildItem -Recurse -File -Filter "*.go"
```

## ۲.۲. فیلتر کردن فایل‌ها

برای مشاهده فایل‌هایی با پسوند مشخص:

```powershell
Get-ChildItem -Recurse -File |
    Where-Object {
        $_.Extension -eq ".go"
    }
```

برای مشاهده چند نوع فایل:

```powershell
$extensions = @(
    ".go",
    ".json",
    ".yaml",
    ".yml",
    ".toml",
    ".md"
)

Get-ChildItem -Recurse -File |
    Where-Object {
        $_.Extension -in $extensions
    }
```

در پروژه‌های بزرگ معمولاً پوشه‌هایی وجود دارند که نیازی به بررسی آن‌ها نداریم؛ مانند `vendor`، `.git` و `node_modules`.

نمونه:

```powershell
Get-ChildItem -Recurse -File |
    Where-Object {
        $_.FullName -notmatch '[\\/](vendor|\.git|node_modules)[\\/]'
    } |
    Select-Object FullName
```

این روش برای تهیه فهرست فایل‌های سورس و بررسی ساختار پروژه مفید است.

## ۲.۳. نمایش ساختار درختی پروژه

برای مشاهده ساختار پوشه‌ها و فایل‌ها می‌توان از دستور زیر استفاده کرد:

```powershell
tree /F
```

برای نمایش ساختار یک مسیر مشخص:

```powershell
tree C:\xampp\htdocs\my-project /F
```

## ۲.۴. بررسی وجود فایل یا پوشه

پیش از اجرای عملیات روی یک فایل، بهتر است وجود آن را بررسی کنیم:

```powershell
Test-Path ".\go.mod"
```

بررسی وجود یک پوشه:

```powershell
Test-Path ".\internal"
```

در اسکریپت‌ها می‌توان از نتیجه این دستور برای تصمیم‌گیری استفاده کرد:

```powershell
if (Test-Path ".\go.mod") {
    Write-Host "Go module found."
} else {
    Write-Host "go.mod not found."
}
```

## ۲.۵. مشاهده اطلاعات فایل

برای مشاهده مشخصات یک فایل:

```powershell
Get-Item ".\go.mod" |
    Select-Object FullName, Length, LastWriteTime
```

برای مشاهده حجم فایل‌ها:

```powershell
Get-ChildItem . -File |
    Select-Object Name, Length
```

برای محاسبه مجموع حجم فایل‌ها:

```powershell
Get-ChildItem . -Recurse -File |
    Measure-Object Length -Sum
```

## ۲.۶. خواندن محتوای فایل

برای مشاهده محتوای یک فایل:

```powershell
Get-Content ".\go.mod"
```

برای مشاهده چند خط ابتدایی:

```powershell
Get-Content ".\go.mod" -TotalCount 10
```

برای مشاهده چند خط انتهایی:

```powershell
Get-Content ".\app.log" -Tail 30
```

برای خواندن کل فایل به‌صورت یک رشته:

```powershell
Get-Content ".\config.json" -Raw
```

استفاده از `-Raw` هنگام پردازش فایل‌های JSON بسیار کاربردی است:

```powershell
$config = Get-Content ".\config.json" -Raw |
    ConvertFrom-Json
```

اکنون می‌توانیم به ویژگی‌های آبجکت `$config` دسترسی داشته باشیم.

## ۲.۷. ساخت پوشه

برای ساخت یک پوشه:

```powershell
New-Item -ItemType Directory -Path ".\logs"
```

برای ساخت پوشه در صورت وجود نداشتن آن:

```powershell
New-Item -ItemType Directory -Force -Path ".\logs"
```

گزینه `-Force` در این مثال برای ساخت پوشه در صورت وجود داشتن مسیر نیز مناسب است و از خطای وجود پوشه جلوگیری می‌کند.

## ۲.۸. کپی، انتقال و حذف فایل

کپی کردن:

```powershell
Copy-Item ".\config.json" ".\config.backup.json"
```

انتقال فایل:

```powershell
Move-Item ".\old-config.json" ".\config.json"
```

حذف فایل:

```powershell
Remove-Item ".\temporary.txt"
```

**هشدار:** حذف فایل یا پوشه می‌تواند برگشت‌ناپذیر باشد. پیش از استفاده از گزینه‌های `-Force`، `-Recurse` یا ترکیب آن‌ها، مسیر هدف را دقیق بررسی کنید.

برای مثال، دستور زیر تمام محتویات پوشه هدف را به‌صورت بازگشتی حذف می‌کند:

```powershell
Remove-Item ".\temporary-data" -Recurse -Force
```

این دستور را نباید بدون اطمینان از مسیر و محتوای هدف اجرا کرد.

---

### جمع‌بندی دو فصل نخست

در این دو فصل با محیط PowerShell، ساختار دستورها، راهنمای داخلی، مسیرها، فایل‌ها و پوشه‌ها آشنا شدیم. این دستورات پایه‌ای هستند که در فصل‌های بعد برای مدیریت پردازش‌ها، شبکه، لاگ‌ها و پروژه‌های Go از آن‌ها استفاده خواهیم کرد.

**ادامه مقاله:** فصل سوم، جست‌وجوی هوشمند در فایل‌ها و تحلیل سورس‌کد با `Select-String`، فیلترها و Pipeline.



فصل سوم: جست‌وجو و تحلیل فایل‌ها و سورس‌کد با PowerShell
سطح: متوسط تا پیشرفته · مناسب برای توسعه‌دهندگان Go و عیب‌یابی پروژه‌های بزرگ

در پروژه‌های واقعی، پیدا کردن یک تابع، متغیر، خطای مشخص یا رویداد ثبت‌شده در لاگ ممکن است به جست‌وجو در صدها فایل نیاز داشته باشد.

PowerShell ابزارهایی دارد که این کار را بدون نیاز به باز کردن تک‌تک فایل‌ها انجام می‌دهند.
۳.۱. جست‌وجوی متن با Select-String
مهم‌ترین دستور این فصل Select-String است.

برای جست‌وجوی یک عبارت در فایل:

```powershell
Select-String -Path ".\main.go" -Pattern "func main"
```

برای جست‌وجو در تمام فایل‌های Go پوشه جاری:

```powershell
Get-ChildItem -File -Filter "*.go" |
    Select-String -Pattern "func "
```

برای جست‌وجو در تمام زیرپوشه‌ها:

```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-String -Pattern "func "
```

این روش در پروژه‌های Go بسیار کاربردی است؛ مثلاً می‌توانیم تمام توابع یک پروژه را پیدا کنیم.
۳.۲. جست‌وجوی چند عبارت به‌صورت هم‌زمان
فرض کنیم می‌خواهیم تمام محل‌هایی را پیدا کنیم که در آن‌ها از توابع مربوط به مدیریت اتصال یا پردازش صوت استفاده شده است.

```powershell
Get-ChildItem .\core -Recurse -File -Filter "*.go" |
    Select-String -Pattern "StartReceiveLoop|StopGraceful|Push"
```

علامت | در عبارت جست‌وجو به معنی OR است؛ یعنی وجود هرکدام از عبارت‌ها کافی است.

مثال دیگر برای پیدا کردن رویدادهای مرتبط با پردازش صوت:
```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-String -Pattern "EventAudioSegment|EventTranscript|EventLLMResponse"
```

این تکنیک به‌خصوص زمانی مفید است که نام دقیق یک تابع را می‌دانیم، اما نمی‌دانیم در کدام فایل قرار دارد.
۳.۳. نمایش مسیر و شماره خط
یکی از مزیت‌های Select-String این است که علاوه بر متن پیدا شده، مسیر فایل و شماره خط را نیز نمایش می‌دهد.
```powershell
Get-ChildItem . -Recurse -File -Filter "*.go" |
    Select-String -Pattern "func NewSTTModel" |
    Select-Object Path, LineNumber, Line
```

خروجی شامل سه اطلاعات مهم است:
- Path: مسیر فایل
- LineNumber: شماره خط
- Line: متن خط پیدا شده
برای مثال، هنگام بررسی پروژه‌ای که چندین بسته Go دارد، این دستور کمک می‌کند محل تعریف یک تابع را سریع پیدا کنیم.
۳.۴. محدود کردن جست‌وجو به نام فایل‌های مشخص
گاهی فقط می‌خواهیم فایل‌های یک نوع مشخص را بررسی کنیم.

برای مثال، جست‌وجو در فایل‌های Go و Markdown:
```powershell
Get-ChildItem -Recurse -File |
    Where-Object {
        $_.Extension -in ".go", ".md"
    } |
    Select-String -Pattern "StorageUpload"
```

برای جست‌وجو در فایل‌های تنظیمات:
```powershell
Get-ChildItem -Recurse -File |
    Where-Object {
        $_.Extension -in ".json", ".yaml", ".yml", ".toml"
    } |
    Select-String -Pattern "database"
```

می‌توانیم پوشه‌های غیرضروری را هم از جست‌وجو خارج کنیم:
```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Where-Object {
        $_.FullName -notmatch '[\\/](vendor|\.git|node_modules)[\\/]'
    } |
    Select-String -Pattern "TODO|FIXME"
```

این دستور تمام موارد TODO و FIXME را در فایل‌های Go پیدا می‌کند، بدون اینکه وارد پوشه‌های وابستگی شود.
۳.۵. جست‌وجوی حساس به حروف بزرگ و کوچک
به‌صورت پیش‌فرض، جست‌وجوی Select-String در PowerShell معمولاً نسبت به بزرگی و کوچکی حروف حساس نیست.

مثلاً:
```powershell
"Storage" | Select-String -Pattern "storage"
```

برای حساس کردن جست‌وجو از -CaseSensitive استفاده می‌کنیم:
```powershell
Select-String `
    -Path ".\config.go" `
    -Pattern "Storage" `
    -CaseSensitive
```

این ویژگی در زبان‌هایی مانند Go اهمیت دارد؛ زیرا نام شناسه‌ها و اعضای ساختارها به حروف بزرگ و کوچک حساس است.
۳.۶. استفاده از Regular Expression
پارامتر -Pattern از Regular Expression پشتیبانی می‌کند.

مثلاً برای پیدا کردن تعریف توابع Go:
```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-String -Pattern '^\s*func\s+'
```

برای پیدا کردن تعریف متدها:
```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-String -Pattern '^\s*func\s+\([^)]*\)'
```

برای پیدا کردن توابعی که نام آن‌ها با Test شروع می‌شود:
```powershell
Get-ChildItem -Recurse -File -Filter "*_test.go" |
    Select-String -Pattern '^\s*func\s+Test'
```

برای پیدا کردن موارد احتمالی TODO و FIXME:
```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-String -Pattern '\b(TODO|FIXME|BUG)\b'
```

چند نماد پرکاربرد Regex:
|الگو	 | مفهوم|
|---|---|
|`^`|	ابتدای خط|
|`$`|	انتهای خط|
|`.`|	یک کاراکتر|
|`\d`|	رقم|
|`\w` |	کاراکتر کلمه|
| `\s`	|فاصله یا whitespace|
| `*` |	صفر یا چند بار |
| `+` |	یک یا چند بار|
| `?` |	اختیاری|
| `\` |	OR|
نکته: Regex در این مثال‌ها برای جست‌وجوی متن است، نه تجزیه کامل ساختار زبان Go. برای تحلیل دقیق ساختار کد باید از ابزارهای مخصوص زبان یا AST استفاده کرد.
۳.۷. نمایش خطوط قبل و بعد از نتیجه
گاهی فقط پیدا کردن یک خط کافی نیست. باید بدانیم کدهای اطراف آن چه هستند.

پارامتر -Context این امکان را فراهم می‌کند.
```powershell
Select-String `
    -Path ".\core\SIPCall.go" `
    -Pattern "StartReceiveLoop" `
    -Context 3,8
```

در این مثال:
- عدد ۳ یعنی سه خط قبل از نتیجه.
- عدد ۸ یعنی هشت خط بعد از نتیجه.
این قابلیت برای بررسی کدهای مربوط به یک تابع بسیار مفید است.

مثلاً برای پیدا کردن محل ثبت یک رویداد در پروژه NeuroCallAi:
```powershell
Select-String `
    -Path ".\core\*.go" `
    -Pattern "EventTranscript" `
    -Context 5,10
```

۳.۸. استخراج یک محدوده مشخص از فایل
اگر شماره خطوط موردنظر را بدانیم، می‌توانیم همان محدوده را بخوانیم.
```powershell
Get-Content ".\core\SIPCall.go" |
    Select-Object -Skip 110 -First 125
```

در این دستور:
- -Skip 110 تعداد ۱۱۰ خط ابتدایی را رد می‌کند.
- -First 125 تعداد ۱۲۵ خط بعدی را نمایش می‌دهد.
برای استخراج محدوده‌های متعدد از یک فایل:
```powershell
$path = ".\core\SIPCall.go"
$lines = Get-Content $path -Encoding UTF8

foreach ($range in @(
    @(110, 180),
    @(265, 330)
)) {
    "`n--- Lines $($range[0]) to $($range[1]) ---"

    for ($i = $range[0] - 1; $i -lt [Math]::Min($range[1], $lines.Length); $i++) {
        "{0}: {1}" -f ($i + 1), $lines[$i]
    }
}

```

این روش شماره خط واقعی را نیز کنار هر خط نمایش می‌دهد.

نکته مهم: آرایه‌های PowerShell از اندیس صفر شروع می‌شوند، اما شماره خطوط فایل از یک شروع می‌شود. به همین دلیل در کد بالا از $range[0] - 1 استفاده کرده‌ایم.
۳.۹. جست‌وجوی توابع و ساختارهای Go
حالا چند دستور کاربردی را برای پروژه‌های Go بررسی کنیم.

پیدا کردن تمام ساختارها:
```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-String -Pattern '^\s*type\s+\w+\s+struct'
```

پیدا کردن Interfaceها:
```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-String -Pattern '^\s*type\s+\w+\s+interface'
```

پیدا کردن تعریف توابع:
```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-String -Pattern '^\s*func\s+'
```

پیدا کردن توابع مربوط به تست:
```powershell
Get-ChildItem -Recurse -File -Filter "*_test.go" |
    Select-String -Pattern '^\s*func\s+Test'
```

پیدا کردن استفاده از یک تابع مشخص:
```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-String -Pattern 'StorageUpload\('
```

در اینجا `\(` باعث می‌شود پرانتز باز به‌عنوان یک کاراکتر واقعی جست‌وجو شود.
۳.۱۰. تحلیل فایل‌های JSON
PowerShell علاوه بر جست‌وجوی متن، امکان خواندن و پردازش داده‌های JSON را نیز دارد.

برای مثال، فرض کنیم یک فایل تنظیمات مدل هوش مصنوعی داریم:
```powershell
$model = Get-Content ".\models\stt_fa_small.json" -Raw -Encoding UTF8 |
    ConvertFrom-Json
```

برای مشاهده نام ویژگی‌های فایل:
```powershell
$model.PSObject.Properties.Name
```

برای نمایش مشخصات اصلی مدل:
```powershell
[PSCustomObject]@{
    Version         = $model.Version
    InputSize       = $model.InputSize
    HiddenSize      = $model.HiddenSize
    OutputSize      = $model.OutputSize
    VocabularyCount = $model.VocabularyTokens.Count
    BlankID         = $model.VocabularyBlankID
}
```

برای مشاهده نوع داده هر ویژگی:
```powershell
$model.PSObject.Properties |
    Select-Object Name, @{
        Name = "Type"
        Expression = {
            if ($null -eq $_.Value) {
                "null"
            } else {
                $_.Value.GetType().Name
            }
        }
    }
```

این روش هنگام بررسی ساختار مدل‌های STT، فایل‌های تنظیمات و داده‌های ذخیره‌شده بسیار مفید است.
۳.۱۱. مقایسه دو فایل JSON
گاهی می‌خواهیم بررسی کنیم دو نسخه از یک مدل یا تنظیمات چه تفاوتی دارند.
```powershell
$old = Get-Content ".\models\stt_old.json" -Raw -Encoding UTF8 |
    ConvertFrom-Json

$new = Get-Content ".\models\stt_new.json" -Raw -Encoding UTF8 |
    ConvertFrom-Json

Compare-Object `
    -ReferenceObject $old.PSObject.Properties.Name `
    -DifferenceObject $new.PSObject.Properties.Name
```

این دستور تفاوت نام ویژگی‌های دو فایل را نشان می‌دهد.

برای مقایسه مقادیر یک ویژگی آرایه‌ای:
```powershell
Compare-Object `
    -ReferenceObject $old.VocabularyTokens `
    -DifferenceObject $new.VocabularyTokens `
    -SyncWindow 0
```

توجه کنید که مقایسه بالا برای تشخیص تفاوت عناصر مفید است، اما برای بررسی دقیق برابری ترتیب و تعداد تمام عناصر، بهتر است مقایسه اندیس‌به‌اندیس انجام شود:
```powershell
$oldTokens = @($old.VocabularyTokens)
$newTokens = @($new.VocabularyTokens)

$max = [Math]::Max($oldTokens.Count, $newTokens.Count)

$diff = for ($i = 0; $i -lt $max; $i++) {
    $a = if ($i -lt $oldTokens.Count) { [string]$oldTokens[$i] } else { "<missing>" }
    $b = if ($i -lt $newTokens.Count) { [string]$newTokens[$i] } else { "<missing>" }

    if ($a -cne $b) {
        [PSCustomObject]@{
            Index    = $i
            OldToken = $a
            NewToken = $b
        }
    }
}

if ($diff) {
    $diff | Format-Table -AutoSize
} else {
    "MATCH: Both vocabularies are identical."
}

```

این نمونه برای بررسی ترتیب توکن‌های یک Vocabulary بسیار کاربردی است؛ زیرا در مدل‌های مبتنی بر CTC، شناسه هر توکن می‌تواند در خروجی مدل اهمیت اساسی داشته باشد.
۳.۱۲. جست‌وجو و تحلیل فایل‌های لاگ
یکی از مهم‌ترین کاربردهای PowerShell، تحلیل لاگ‌های برنامه است.

فرض کنیم برنامه Go را اجرا کرده‌ایم و خروجی آن در فایل neurocall.log ذخیره شده است.

برای پیدا کردن خطاها:
```powershell
Select-String `
    -Path ".\neurocall.log" `
    -Pattern "ERROR|FATAL|panic|timeout"
```

برای پیدا کردن آخرین ۲۰ خط دارای خطا:
```powershell
Select-String `
    -Path ".\neurocall.log" `
    -Pattern "ERROR|FATAL|panic|timeout" |
    Select-Object -Last 20
```

برای بررسی رویدادهای مرتبط با تماس تلفنی:
```powershell
Select-String `
    -Path ".\neurocall.log" `
    -Pattern "INVITE|ACK|BYE|RTP|SIP"
```

برای بررسی ارتباط میان رویدادها، از Context استفاده می‌کنیم:
```powershell
Select-String `
    -Path ".\neurocall.log" `
    -Pattern "\[BARGE-IN\]" `
    -Context 3,5
```

در این مثال، علاوه بر پیدا کردن رویداد Barge-in، چند خط قبل و بعد آن نیز نمایش داده می‌شود.
۳.۱۳. ذخیره نتایج جست‌وجو
برای ذخیره نتایج در فایل:
```powershell
Select-String `
    -Path ".\neurocall.log" `
    -Pattern "ERROR|FATAL|panic" |
    Set-Content ".\logs\errors.txt" -Encoding UTF8
```

برای افزودن نتایج به انتهای فایل موجود:
```powershell
Select-String `
    -Path ".\neurocall.log" `
    -Pattern "timeout" |
    Add-Content ".\logs\timeouts.txt" -Encoding UTF8
```

برای ذخیره خروجی ساخت‌یافته در CSV:
```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-String -Pattern "TODO|FIXME" |
    Select-Object Path, LineNumber, Line |
    Export-Csv ".\logs\todo-report.csv" -NoTypeInformation -Encoding UTF8
```

اکنون می‌توانیم گزارش موارد TODO و FIXME را در Excel یا ابزارهای دیگر باز کنیم.
۳.۱۴. اجرای برنامه و ذخیره هم‌زمان لاگ
گاهی لازم است خروجی برنامه را هم‌زمان در ترمینال مشاهده و در فایل ذخیره کنیم.

برای برنامه Go:
```powershell
go run . 2>&1 |
    Tee-Object -FilePath ".\neurocall.log"
```

در این دستور:
- 2>&1 جریان خطا را با خروجی عادی ترکیب می‌کند.
- Tee-Object خروجی را هم به ترمینال می‌فرستد و هم در فایل ذخیره می‌کند.
برای اضافه کردن خروجی به فایل قبلی:
```powershell
go run . 2>&1 |
    Tee-Object -FilePath ".\neurocall.log" -Append
```

برای ایجاد فایل لاگ جداگانه با نام زمان‌دار:
```powershell
$logDir = ".\logs"

New-Item -ItemType Directory -Force -Path $logDir |
    Out-Null

$logFile = Join-Path $logDir (
    "run-{0}.log" -f (Get-Date -Format "yyyyMMdd-HHmmss")
)

go run . 2>&1 |
    Tee-Object -FilePath $logFile

```
پس از اجرا، می‌توانیم آخرین فایل لاگ را پیدا کنیم:
```powershell
$log = Get-ChildItem ".\logs\run-*.log" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1

$log | Select-Object FullName, Length, LastWriteTime

```
سپس فقط رویدادهای موردنظر را از آن استخراج کنیم:
```powershell
Select-String `
    -Path $log.FullName `
    -Pattern "\[STT\]\[TRANSCRIPT\]|\[LLM\]\[RESPONSE\]|\[TTS\]\[INPUT\]|\[BARGE-IN\]" `
    -Context 2,2
```

این روش برای تحلیل مسیر کامل یک درخواست صوتی، از دریافت صدا تا تبدیل متن، پاسخ LLM و تولید خروجی صوتی، بسیار مفید است.
جمع‌بندی فصل سوم
در این فصل یاد گرفتیم چگونه با PowerShell:
- در فایل‌ها و پوشه‌های بزرگ جست‌وجو کنیم.
- محل تعریف توابع، متدها و ساختارهای Go را پیدا کنیم.
- از Regular Expression برای جست‌وجوهای پیشرفته استفاده کنیم.
- خطوط اطراف یک نتیجه را استخراج کنیم.
- فایل‌های JSON را بخوانیم و تحلیل کنیم.
- دو نسخه از Vocabulary یا تنظیمات را مقایسه کنیم.
- لاگ‌های برنامه را فیلتر و تحلیل کنیم.
- خروجی اجرای برنامه را هم‌زمان نمایش و ذخیره کنیم.
تمرین عملی: در یکی از پروژه‌های Go خود، تمام فایل‌های تست را بررسی کن، نام توابع تست را استخراج کن و نتیجه را در یک فایل CSV ذخیره کن.


# فصل چهارم: مدیریت پردازش‌ها، سرویس‌ها و پورت‌های شبکه در PowerShell

## ۱. مشاهده پردازش‌های در حال اجرا

در ویندوز هر برنامه‌ای که اجرا می‌شود، معمولاً یک یا چند Process ایجاد می‌کند. هر پردازش شناسه‌ای به نام PID دارد.

برای مشاهده تمام پردازش‌ها:

```powershell
Get-Process
```

برای مشاهده پردازش‌های مشخص:

```powershell
Get-Process go, coordinator, storage-node
```

اگر پردازشی وجود نداشته باشد، ممکن است خطا دریافت کنی. برای جلوگیری از نمایش خطا:

```powershell
Get-Process coordinator, storage-node -ErrorAction SilentlyContinue
```

### انتخاب اطلاعات موردنیاز

خروجی کامل `Get-Process` معمولاً اطلاعات زیادی دارد. با `Select-Object` فقط ستون‌های موردنیاز را نمایش می‌دهیم:

```powershell
Get-Process |
    Select-Object Id, ProcessName, StartTime
```

برای نمایش مسیر فایل اجرایی:

```powershell
Get-Process |
    Select-Object Id, ProcessName, Path
```

برای مشاهده جزئیات یک پردازش مشخص:

```powershell
Get-Process -Name mongod |
    Format-List *
```

نکته: بعضی فیلدها ممکن است به دلیل سطح دسترسی یا نوع پردازش خالی باشند.

## ۲. جست‌وجو و مرتب‌سازی پردازش‌ها

با `Where-Object` می‌توان پردازش‌ها را بر اساس نام فیلتر کرد:

```powershell
Get-Process |
    Where-Object {
        $_.ProcessName -match "go|coordinator|storage"
    } |
    Select-Object Id, ProcessName, StartTime
```

علامت `$_` به شیء فعلی در Pipeline اشاره می‌کند.

برای مرتب‌سازی بر اساس میزان حافظه مصرفی:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Id, ProcessName,
        @{Name="MemoryMB"; Expression={
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

در این مثال:

- `WorkingSet64` میزان حافظه فیزیکی در حال استفاده توسط پردازش را برحسب بایت نشان می‌دهد.
- تقسیم بر `1MB` مقدار را به مگابایت تبدیل می‌کند.
- `Sort-Object` پردازش‌ها را مرتب می‌کند.
- `Select-Object -First 10` فقط ده مورد اول را نگه می‌دارد.

برای مشاهده مقدار CPU:

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Id, ProcessName, CPU
```

**نکته مهم:** مقدار `CPU` در `Get-Process` زمان تجمعی مصرف CPU برحسب ثانیه است، نه درصد لحظه‌ای استفاده از پردازنده.

## ۳. مشاهده Command Line و اطلاعات دقیق پردازش

گاهی فقط دانستن نام پردازش کافی نیست. ممکن است چند نسخه از یک برنامه اجرا شده باشند یا یک برنامه با آرگومان‌های متفاوت شروع شده باشد.

برای مشاهده Command Line، شناسه پردازش و پردازش والد:

```powershell
Get-CimInstance Win32_Process |
    Where-Object {
        $_.Name -match "^(go|coordinator|storage-node)\.exe$"
    } |
    Select-Object ProcessId, ParentProcessId, Name, CommandLine |
    Format-List
```

این دستور برای عیب‌یابی برنامه‌های Go بسیار مفید است.

برای مثال ممکن است خروجی نشان دهد:

- یک پردازش `go.exe` در حال اجرای برنامه است.
- یک پردازش `coordinator.exe` با تنظیمات خاص اجرا شده است.
- یک `storage-node.exe` با آرگومان مسیر داده متفاوت فعال است.

با این اطلاعات می‌توان فهمید دقیقاً کدام نسخه از برنامه اجرا شده است.

## ۴. متوقف کردن پردازش‌ها

برای توقف یک پردازش از `Stop-Process` استفاده می‌کنیم.

ابتدا PID را پیدا کن:

```powershell
Get-Process coordinator, storage-node |
    Select-Object Id, ProcessName
```

سپس پردازش موردنظر را متوقف کن:

```powershell
Stop-Process -Id 1234
```

عدد `1234` فقط نمونه است و باید با PID واقعی جایگزین شود.

### استفاده از WhatIf

قبل از اجرای عملیات می‌توان بررسی کرد چه اتفاقی خواهد افتاد:

```powershell
Stop-Process -Id 1234 -WhatIf
```

این دستور عملیات را اجرا نمی‌کند و فقط نتیجه احتمالی را نمایش می‌دهد.

### توقف اجباری

```powershell
Stop-Process -Id 1234 -Force
```

گزینه `-Force` برای توقف اجباری پردازش است.

**هشدار:** از توقف اجباری پردازش‌های دیتابیس، سرویس‌های ذخیره‌سازی یا برنامه‌هایی که در حال نوشتن اطلاعات هستند خودداری کن، مگر اینکه دلیل و پیامد آن را بررسی کرده باشی. توقف ناگهانی ممکن است باعث از دست رفتن عملیات در حال اجرا یا ناسازگاری داده‌ها شود.

در اسکریپت‌های مدیریتی بهتر است ابتدا پردازش را شناسایی کنی، سپس با تأیید خودت آن را متوقف کنی.

## ۵. مدیریت سرویس‌های ویندوز

برخی برنامه‌ها به‌صورت Windows Service اجرا می‌شوند.

برای مشاهده سرویس‌ها:

```powershell
Get-Service
```

برای جست‌وجوی سرویس‌های PostgreSQL:

```powershell
Get-Service *postgres*
```

برای جست‌وجوی سرویس‌های MongoDB:

```powershell
Get-Service |
    Where-Object {
        $_.Name -match "Mongo" -or
        $_.DisplayName -match "Mongo"
    } |
    Format-Table Name, DisplayName, Status, StartType
```

ستون‌های مهم:

- `Name`: نام داخلی سرویس
- `DisplayName`: نام نمایشی
- `Status`: وضعیت فعلی
- `StartType`: شیوه شروع سرویس

### شروع، توقف و راه‌اندازی مجدد

```powershell
Start-Service -Name "postgresql-x64-19"
```

```powershell
Stop-Service -Name "postgresql-x64-19"
```

```powershell
Restart-Service -Name "postgresql-x64-19"
```

نام سرویس باید با نام واقعی نصب‌شده روی سیستم مطابقت داشته باشد.

برای تنظیم نوع شروع سرویس:

```powershell
Set-Service -Name "postgresql-x64-19" -StartupType Automatic
```

مقادیر رایج `StartupType` عبارت‌اند از:

- `Automatic`
- `Manual`
- `Disabled`

بعضی عملیات مدیریت سرویس به اجرای PowerShell با دسترسی Administrator نیاز دارند.

## ۶. بررسی پورت‌های TCP

یکی از مشکلات رایج هنگام اجرای چند برنامه این است که یک پورت از قبل در اختیار برنامه دیگری قرار دارد.

برای مشاهده پورت‌هایی که در وضعیت Listen هستند:

```powershell
Get-NetTCPConnection -State Listen
```

برای بررسی یک پورت مشخص:

```powershell
Get-NetTCPConnection -LocalPort 19000 -State Listen
```

برای بررسی چند پورت:

```powershell
Get-NetTCPConnection -LocalPort 19000, 19001, 18080 -State Listen
```

اطلاعات مهم خروجی:

- `LocalAddress`: آدرس محلی
- `LocalPort`: شماره پورت
- `State`: وضعیت اتصال
- `OwningProcess`: شناسه پردازشی که پورت را در اختیار دارد

اگر خروجی خالی باشد، در آن لحظه Listener متناظری برای آن پورت پیدا نشده است.

## ۷. پیدا کردن برنامه‌ای که یک پورت را اشغال کرده است

فرض کن می‌خواهی بفهمی چه برنامه‌ای پورت `18080` را در اختیار دارد.

ابتدا Listener را پیدا کن:

```powershell
$listener = Get-NetTCPConnection `
    -LocalPort 18080 `
    -State Listen

$listener |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

سپس PID را به نام پردازش تبدیل کن:

```powershell
$listener |
    Select-Object -ExpandProperty OwningProcess -Unique |
    ForEach-Object {
        Get-Process -Id $_ |
            Select-Object Id, ProcessName, Path
    }
```

در این روش ابتدا مالک پورت پیدا می‌شود و بعد اطلاعات پردازش مربوط به آن بررسی می‌شود.

اگر به اطلاعات بیشتری نیاز داشتی:

```powershell
Get-CimInstance Win32_Process |
    Where-Object {
        $_.ProcessId -eq 1234
    } |
    Select-Object ProcessId, ParentProcessId, Name, CommandLine |
    Format-List
```

عدد `1234` را با PID واقعی جایگزین کن.

**هشدار مهم:** صرفاً به این دلیل که یک پورت اشغال است، پردازش مالک آن را متوقف نکن. ابتدا نام برنامه، مسیر فایل اجرایی و Command Line را بررسی کن.

## ۸. بررسی پورت‌های UDP

`Get-NetTCPConnection` فقط اتصال‌های TCP را نشان می‌دهد.

برای مشاهده Endpointهای UDP:

```powershell
Get-NetUDPEndpoint
```

برای بررسی یک پورت مشخص:

```powershell
Get-NetUDPEndpoint -LocalPort 5060
```

برای مشاهده پردازش مالک Endpoint:

```powershell
Get-NetUDPEndpoint -LocalPort 5060 |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

سپس:

```powershell
Get-Process -Id 1234
```

این روش در بررسی برنامه‌های صوتی و ارتباطات مبتنی بر UDP نیز کاربرد دارد.

## ۹. تست اتصال به یک پورت

گاهی پردازش وجود دارد، اما سرویس از طریق شبکه قابل دسترسی نیست.

برای تست TCP از `Test-NetConnection` استفاده می‌کنیم:

```powershell
Test-NetConnection localhost -Port 18080
```

برای نمایش خلاصه نتیجه:

```powershell
Test-NetConnection localhost -Port 18080 |
    Select-Object ComputerName, RemotePort, TcpTestSucceeded
```

اگر مقدار `TcpTestSucceeded` برابر `True` باشد، اتصال TCP به مقصد برقرار شده است.

اگر `False` باشد، باید مواردی مانند این‌ها را بررسی کنی:

1. آیا برنامه اجرا شده است؟
2. آیا برنامه روی همان پورت Listen می‌کند؟
3. آیا آدرس Bind درست است؟
4. آیا Firewall یا تنظیمات شبکه مانع اتصال شده‌اند؟

توجه کن که `Test-NetConnection` آزمون TCP است و برای آزمایش UDP مناسب نیست.

## ۱۰. استفاده از netstat به‌عنوان ابزار جایگزین

در بعضی شرایط می‌توان از ابزار قدیمی‌تر ویندوز یعنی `netstat` استفاده کرد:

```powershell
netstat -ano
```

برای نمایش پورت‌های در وضعیت Listening:

```powershell
netstat -ano |
    Select-String "LISTENING"
```

برای جست‌وجوی یک پورت:

```powershell
netstat -ano |
    Select-String ":18080"
```

در خروجی `netstat -ano` ستون آخر PID پردازش است.

پس از پیدا کردن PID:

```powershell
Get-Process -Id 1234
```

مزیت `Get-NetTCPConnection` این است که خروجی ساختاریافته و قابل استفاده در Pipeline ارائه می‌کند؛ `netstat` هم برای بررسی سریع و سازگاری با دستورالعمل‌های قدیمی‌تر کاربرد دارد.

## ۱۱. ساخت اسکریپت برای بررسی چند پورت

به‌جای اجرای جداگانه چند دستور، می‌توانیم یک فهرست از پورت‌ها بسازیم و وضعیت همه را بررسی کنیم.

```powershell
$ports = @(19000, 19001, 18080, 8080, 5432, 27017, 6379)

foreach ($port in $ports) {
    $result = Test-NetConnection `
        127.0.0.1 `
        -Port $port `
        -WarningAction SilentlyContinue

    [PSCustomObject]@{
        Port      = $port
        Available = $result.TcpTestSucceeded
    }
}
```

خروجی به شکل یک جدول قابل استفاده خواهد بود:

```text
Port  Available
----  ---------
19000 True
19001 True
18080 True
8080  True
5432  True
27017 True
6379  True
```

اعداد بالا صرفاً نمونه‌ای از شکل خروجی هستند؛ وضعیت واقعی به اجرای سرویس‌ها در زمان تست بستگی دارد.

این الگو را می‌توان برای ساخت اسکریپت Health Check پروژه‌های چندسرویسی توسعه داد.

## ۱۲. یک بررسی کامل برای پورت‌های GoStorage

در فایل دستورات، نمونه‌ای از بررسی پورت‌های Coordinator و Storage Node وجود دارد:

```powershell
Write-Output "`n========== TEST PORTS =========="

$ports = @(19000, 19001, 18080)

foreach ($port in $ports) {
    $listeners = Get-NetTCPConnection `
        -State Listen `
        -LocalPort $port `
        -ErrorAction SilentlyContinue

    if ($listeners) {
        $listeners |
            Select-Object LocalAddress, LocalPort, OwningProcess
    }
    else {
        Write-Output "Port $port is FREE"
    }
}
```

این اسکریپت به‌جای اینکه فقط اتصال را آزمایش کند، مستقیماً وضعیت Listener را بررسی می‌کند.

تفاوت مهم:

- `Test-NetConnection` بررسی می‌کند آیا می‌توان به مقصد TCP متصل شد.
- `Get-NetTCPConnection -State Listen` بررسی می‌کند آیا روی سیستم محلی Listener وجود دارد.

برای عیب‌یابی سرویس‌های محلی، استفاده از هر دو روش در کنار هم اطلاعات کامل‌تری می‌دهد.

## ۱۳. خطاهای رایج و روش تشخیص

### خطای Address already in use

معمولاً یعنی برنامه نمی‌تواند پورت موردنظر را در اختیار بگیرد.

روش بررسی:

```powershell
Get-NetTCPConnection -LocalPort 19000 -State Listen
```

سپس PID را شناسایی کن و بررسی کن که آیا پردازش متعلق به نسخه قبلی برنامه است یا یک سرویس دیگر.

### پورت آزاد است، اما برنامه پاسخ نمی‌دهد

ابتدا بررسی کن که آیا برنامه واقعاً اجرا شده است:

```powershell
Get-Process coordinator, storage-node `
    -ErrorAction SilentlyContinue
```

سپس Listener را بررسی کن:

```powershell
Get-NetTCPConnection -State Listen |
    Where-Object {
        $_.LocalPort -in @(19000, 19001, 18080)
    }
```

در نهایت Endpoint سلامت برنامه را آزمایش کن:

```powershell
Invoke-RestMethod http://localhost:19000/health
```

### خطای Access Denied

ممکن است حساب فعلی مجوز مشاهده یا مدیریت بعضی پردازش‌ها و سرویس‌ها را نداشته باشد.

در این شرایط ابتدا مشخص کن کدام عملیات به دسترسی بالاتر نیاز دارد. فقط در صورت ضرورت PowerShell را با گزینه Run as Administrator اجرا کن.

---

## جمع‌بندی فصل چهارم

در این فصل یاد گرفتیم:

1. پردازش‌ها را با `Get-Process` مشاهده و فیلتر کنیم.
2. مصرف حافظه و زمان CPU را بررسی کنیم.
3. با `Get-CimInstance` اطلاعات دقیق پردازش و Command Line را ببینیم.
4. پردازش‌ها را با احتیاط متوقف کنیم.
5. سرویس‌های ویندوز را مدیریت کنیم.
6. پورت‌های TCP و UDP را بررسی کنیم.
7. PID مالک پورت را پیدا کنیم.
8. اتصال TCP را با `Test-NetConnection` آزمایش کنیم.
9. با یک اسکریپت، وضعیت چند پورت را هم‌زمان بررسی کنیم.

**تمرین عملی:** یک اسکریپت بنویس که پورت‌های Coordinator، Storage Node و Web API را بررسی کند، PID مالک هر Listener را پیدا کند و نام پردازش را نمایش دهد. اگر پورتی Listener نداشت، آن را با وضعیت `Not Listening` گزارش کند.

در فصل پنجم وارد دنیای متغیرها، آرایه‌ها، Hashtableها، آبجکت‌ها و Pipeline می‌شویم؛ یعنی ابزارهایی که کمک می‌کنند اسکریپت‌های PowerShell را از چند دستور ساده به ابزارهای مدیریتی واقعی تبدیل کنیم.


# فصل پنجم: متغیرها، آرایه‌ها، آبجکت‌ها و Pipeline در PowerShell

## ۱. متغیرها در PowerShell

در PowerShell نام متغیر با علامت `$` شروع می‌شود.

```powershell
$name = "NeuroCallAi"
$version = "1.0.0"
$port = 8080
$isRunning = $true
```

برای نمایش مقدار:

```powershell
Write-Output $name
Write-Host $version
```

تفاوت مهم:

- `Write-Output` مقدار را به Pipeline ارسال می‌کند.
- `Write-Host` مستقیماً متن را در محیط کنسول نمایش می‌دهد.

برای بررسی نوع داده:

```powershell
$name.GetType().FullName
$port.GetType().FullName
$isRunning.GetType().FullName
```

PowerShell به‌صورت خودکار نوع بسیاری از مقادیر را تشخیص می‌دهد، اما می‌توان نوع را نیز مشخص کرد:

```powershell
[string]$project = "GoStorage"
[int]$port = 19000
[bool]$enabled = $true
```

## ۲. متغیرهای محیطی

متغیرهای محیطی برای تنظیمات سیستم و برنامه‌ها کاربرد دارند.

برای خواندن متغیر محیطی:

```powershell
$env:PATH
$env:USERPROFILE
$env:TEMP
```

برای مشاهده مسیرهای Go:

```powershell
go env GOPATH
go env GOROOT
```

برای تعریف متغیر محیطی در نشست فعلی PowerShell:

```powershell
$env:APP_MODE = "development"
```

حالا برنامه‌هایی که از همین محیط اجرا می‌شوند می‌توانند این مقدار را دریافت کنند.

برای حذف متغیر از محیط فعلی:

```powershell
Remove-Item Env:APP_MODE
```

توجه: این تغییرات معمولاً دائمی نیستند و با بسته شدن نشست PowerShell از بین می‌روند، مگر اینکه در تنظیمات دائمی سیستم یا کاربر ثبت شوند.

## ۳. آرایه‌ها (Arrays)

وقتی چند مقدار مرتبط داریم، می‌توانیم آن‌ها را داخل آرایه ذخیره کنیم.

```powershell
$ports = @(
    19000,
    19001,
    18080,
    8080
)
```

نمایش همه مقادیر:

```powershell
$ports
```

دسترسی به یک عضو:

```powershell
$ports[0]
$ports[1]
```

اندیس آرایه از صفر شروع می‌شود.

تعداد اعضا:

```powershell
$ports.Count
```

افزودن مقدار:

```powershell
$ports += 5432
```

بررسی وجود مقدار:

```powershell
$ports -contains 8080
```

حلقه روی آرایه:

```powershell
foreach ($port in $ports) {
    Write-Output "Checking port: $port"
}
```

### کاربرد عملی: بررسی چند پورت

```powershell
$ports = @(19000, 19001, 18080)

foreach ($port in $ports) {
    $result = Test-NetConnection `
        127.0.0.1 `
        -Port $port `
        -WarningAction SilentlyContinue

    Write-Output "Port $port : $($result.TcpTestSucceeded)"
}
```

در این مثال آرایه، فهرست پورت‌ها را نگه می‌دارد و حلقه هر پورت را جداگانه بررسی می‌کند.

## ۴. آرایه‌های چندبعدی و مقایسه اندیس‌ها

گاهی دو آرایه باید با هم مقایسه شوند؛ برای مثال Vocabulary دو مدل زبان.

```powershell
$fa = @("سلام", "خوب", "روز")
$en = @("hello", "good", "day")
```

مقایسه اندیس‌به‌اندیس:

```powershell
for ($i = 0; $i -lt $fa.Count; $i++) {
    [PSCustomObject]@{
        Index   = $i
        Persian = $fa[$i]
        English = $en[$i]
    }
}
```

این روش زمانی مفید است که ترتیب عناصر دو مجموعه اهمیت داشته باشد.

قبل از مقایسه باید تعداد اعضای دو آرایه را هم بررسی کنیم:

```powershell
if ($fa.Count -ne $en.Count) {
    throw "Vocabulary sizes are different."
}
```

در غیر این صورت ممکن است یکی از مجموعه‌ها عضو متناظر نداشته باشد.

## ۵. Hashtable چیست؟

Hashtable مجموعه‌ای از کلید و مقدار است.

```powershell
$server = @{
    Name = "GoStorage"
    Host = "localhost"
    Port = 18080
    Enabled = $true
}
```

دسترسی به مقدارها:

```powershell
$server.Name
$server["Port"]
```

تغییر مقدار:

```powershell
$server.Port = 19000
```

افزودن کلید جدید:

```powershell
$server["Environment"] = "Development"
```

بررسی وجود کلید:

```powershell
$server.ContainsKey("Port")
```

Hashtable برای نگهداری تنظیمات و اطلاعاتی که با نام مشخص می‌شوند بسیار کاربردی است.

### تفاوت آرایه و Hashtable

| ویژگی | Array | Hashtable |
|---|---|---|
| دسترسی | با اندیس | با کلید |
| ترتیب منطقی | بر اساس موقعیت | بر اساس کلید |
| کاربرد | فهرست مقادیر | تنظیمات و داده‌های نام‌گذاری‌شده |
| نمونه | `$ports[0]` | `$server["Port"]` |

## ۶. آبجکت‌ها و PSCustomObject

PowerShell برخلاف بسیاری از Shellهای سنتی، با آبجکت‌ها کار می‌کند.

برای ساخت یک آبجکت سفارشی:

```powershell
$service = [PSCustomObject]@{
    Name   = "PostgreSQL"
    Port   = 5432
    Status = "Running"
}
```

نمایش:

```powershell
$service
```

دسترسی به ویژگی:

```powershell
$service.Name
$service.Port
```

ساخت چند آبجکت:

```powershell
$services = @(
    [PSCustomObject]@{
        Name = "PostgreSQL"
        Port = 5432
        Type = "Database"
    },
    [PSCustomObject]@{
        Name = "MongoDB"
        Port = 27017
        Type = "Database"
    },
    [PSCustomObject]@{
        Name = "Minigo API"
        Port = 18080
        Type = "Application"
    }
)
```

نمایش جدولی:

```powershell
$services | Format-Table -AutoSize
```

فیلتر کردن:

```powershell
$services |
    Where-Object {
        $_.Type -eq "Database"
    }
```

## ۷. Pipeline چیست؟

Pipeline یکی از مهم‌ترین قابلیت‌های PowerShell است.

علامت `|` خروجی یک دستور را به ورودی دستور بعدی منتقل می‌کند.

مثال ساده:

```powershell
Get-Process |
    Where-Object {
        $_.ProcessName -match "go"
    } |
    Select-Object Id, ProcessName
```

این دستور سه مرحله دارد:

1. دریافت پردازش‌ها
2. فیلتر کردن پردازش‌هایی که نامشان شامل `go` است
3. انتخاب ستون‌های موردنیاز

در Pipeline هر مرحله می‌تواند آبجکت‌های مرحله قبلی را دریافت و پردازش کند.

### چند دستور مهم Pipeline

**Where-Object**

برای فیلتر کردن:

```powershell
Get-ChildItem -File |
    Where-Object {
        $_.Extension -eq ".go"
    }
```

**Select-Object**

برای انتخاب ویژگی‌ها:

```powershell
Get-Process |
    Select-Object Id, ProcessName
```

برای انتخاب تعداد محدودی نتیجه:

```powershell
Get-ChildItem -File |
    Select-Object -First 10
```

**Sort-Object**

برای مرتب‌سازی:

```powershell
Get-ChildItem -File |
    Sort-Object Length -Descending
```

**Measure-Object**

برای محاسبه تعداد، مجموع یا میانگین:

```powershell
Get-ChildItem -File |
    Measure-Object Length -Sum -Average
```

**Group-Object**

برای گروه‌بندی:

```powershell
Get-ChildItem -File |
    Group-Object Extension |
    Select-Object Name, Count
```

## ۸. استفاده از ForEach-Object

برای اجرای عملیات روی تک‌تک اعضای Pipeline از `ForEach-Object` استفاده می‌کنیم.

```powershell
Get-ChildItem .\models\*.json |
    ForEach-Object {
        Write-Output $_.FullName
    }
```

در اینجا `$_` فایل فعلی است.

### پردازش فایل‌های JSON مدل

نمونه‌ای از فایل دستورات، اطلاعات چند مدل را از JSON استخراج و به آبجکت تبدیل می‌کند:

```powershell
Get-ChildItem .\models\*.json |
    ForEach-Object {
        $m = Get-Content $_.FullName -Raw |
            ConvertFrom-Json

        [PSCustomObject]@{
            File       = $_.Name
            InputSize  = $m.InputSize
            HiddenSize = $m.HiddenSize
            OutputSize = $m.OutputSize
            Version    = $m.Version
        }
    } |
    Format-Table -AutoSize
```

در این مثال:

- `Get-ChildItem` فایل‌های JSON را پیدا می‌کند.
- `Get-Content -Raw` محتوای کامل هر فایل را می‌خواند.
- `ConvertFrom-Json` متن JSON را به آبجکت PowerShell تبدیل می‌کند.
- `PSCustomObject` فقط اطلاعات موردنیاز را نگه می‌دارد.
- `Format-Table` نتیجه را به شکل جدول نمایش می‌دهد.

این الگو برای بررسی تعداد زیادی فایل تنظیمات یا مدل بسیار مفید است.

## ۹. استفاده از foreach برای ساخت خروجی

علاوه بر `ForEach-Object` می‌توان از دستور `foreach` برای ساخت مجموعه‌ای از نتایج استفاده کرد.

```powershell
$names = @(
    "batchToTensor3D",
    "encodePCM16",
    "maxAbs",
    "tensorWeightedSum"
)

$results = foreach ($name in $names) {

    $matches = Get-ChildItem . -Recurse -Filter *.go |
        Select-String -Pattern "\b$name\b"

    [PSCustomObject]@{
        Function   = $name
        References = $matches.Count
    }
}

$results | Format-Table -AutoSize
```

نکته مهم: خروجی داخل بلوک `foreach` به متغیر `$results` جمع‌آوری می‌شود. این روش برای ساخت گزارش از چند عملیات بسیار مناسب است.

## ۱۰. کار با آرایه‌ای از آبجکت‌ها و گزارش‌گیری

فرض کن می‌خواهیم فایل‌های Go را بررسی کنیم و تعداد ارجاع‌های هر تابع را به دست آوریم.

```powershell
$names = @(
    "batchToTensor3D",
    "encodePCM16",
    "maxAbs"
)

$results = foreach ($name in $names) {

    $matches = Get-ChildItem . -Recurse -Filter *.go |
        Where-Object {
            $_.FullName -notmatch '[\\/](vendor|\.git)[\\/]'
        } |
        Select-String -Pattern "\b$name\b"

    [PSCustomObject]@{
        Function   = $name
        References = $matches.Count
        Files      = (
            $matches.Path |
            ForEach-Object {
                Split-Path $_ -Leaf
            } |
            Sort-Object -Unique
        ) -join ", "
    }
}

$results | Format-Table -AutoSize
```

این اسکریپت برای هر نام تابع:

1. فایل‌های Go را پیدا می‌کند.
2. پوشه‌های غیرضروری را کنار می‌گذارد.
3. نام تابع را جست‌وجو می‌کند.
4. تعداد موارد پیدا شده را محاسبه می‌کند.
5. نام فایل‌های دارای نتیجه را استخراج می‌کند.
6. گزارش نهایی می‌سازد.

## ۱۱. مدیریت ویژگی‌های پویا در آبجکت‌ها

گاهی نام ویژگی‌ها از قبل معلوم نیست یا ممکن است در یک فایل JSON وجود نداشته باشند.

می‌توان ویژگی‌های آبجکت را بررسی کرد:

```powershell
$m = Get-Content .\models\stt_fa_small.json -Raw |
    ConvertFrom-Json

$m.PSObject.Properties |
    Select-Object Name
```

برای بررسی وجود یک ویژگی مشخص:

```powershell
$property = $m.PSObject.Properties["VocabularyTokens"]

if ($null -eq $property) {
    Write-Output "VocabularyTokens is missing"
}
else {
    Write-Output "VocabularyTokens exists"
}
```

این روش برای اعتبارسنجی فایل‌های مدل، تنظیمات و ساختارهای JSON مفید است.

## ۱۲. کار با Measure-Object برای آمارگیری

فرض کن می‌خواهیم اندازه فایل‌های یک پوشه را محاسبه کنیم:

```powershell
$files = Get-ChildItem .\models -File -Recurse

$stats = $files |
    Measure-Object Length -Sum -Average -Maximum -Minimum

[PSCustomObject]@{
    FileCount = $stats.Count
    TotalMB   = [math]::Round($stats.Sum / 1MB, 2)
    AverageMB = [math]::Round($stats.Average / 1MB, 2)
    LargestMB = [math]::Round($stats.Maximum / 1MB, 2)
    SmallestMB = [math]::Round($stats.Minimum / 1MB, 2)
}
```

این روش برای بررسی حجم فایل‌های مدل، داده‌های صوتی و خروجی‌های Build کاربرد دارد.

## ۱۳. خروجی ساختاریافته در برابر خروجی نمایشی

یکی از اشتباهات رایج در PowerShell این است که خروجی را زودتر از موعد به جدول یا متن تبدیل کنیم.

برای مثال:

```powershell
Get-Process | Format-Table
```

این دستور برای نمایش مناسب است، اما اگر بخواهیم نتیجه را در مرحله بعد پردازش کنیم، بهتر است آبجکت اصلی را نگه داریم.

الگوی مناسب‌تر:

```powershell
$processes = Get-Process |
    Select-Object Id, ProcessName

$processes |
    Where-Object {
        $_.ProcessName -match "go"
    } |
    Format-Table -AutoSize
```

قاعده کلی:

- تا زمانی که داده قرار است پردازش شود، آن را به شکل آبجکت نگه دار.
- از `Format-Table` و `Format-List` در مرحله نمایش نهایی استفاده کن.

---

## جمع‌بندی فصل پنجم

در این فصل یاد گرفتیم:

1. متغیرها و متغیرهای محیطی را مدیریت کنیم.
2. با آرایه‌ها مجموعه‌ای از مقادیر را نگه داریم.
3. با Hashtable داده‌های کلید-مقدار بسازیم.
4. با `PSCustomObject` گزارش‌های ساختاریافته تولید کنیم.
5. Pipeline را برای اتصال چند دستور به کار ببریم.
6. با `Where-Object`، `Select-Object` و `Sort-Object` داده‌ها را پردازش کنیم.
7. با `ForEach-Object` و `foreach` عملیات تکراری انجام دهیم.
8. با `ConvertFrom-Json` فایل‌های JSON را تحلیل کنیم.
9. با `Measure-Object` آمار و گزارش تولید کنیم.

### تمرین عملی

اسکریپتی بنویس که فایل‌های JSON پوشه `models` را بررسی کند و برای هر فایل این اطلاعات را گزارش دهد:

- نام فایل
- اندازه فایل برحسب KB
- مقدار `InputSize`
- مقدار `HiddenSize`
- مقدار `OutputSize`
- تعداد `VocabularyTokens`، در صورتی که این ویژگی وجود داشته باشد

خروجی باید مجموعه‌ای از `PSCustomObject`ها باشد و در پایان با `Format-Table` نمایش داده شود.

در فصل ششم وارد نوشتن اسکریپت‌های قابل استفاده مجدد می‌شویم؛ با پارامترها، توابع، اعتبارسنجی ورودی، مدیریت خطا و ساخت ابزارهای مدیریتی PowerShell.


# فصل ششم: نوشتن اسکریپت‌های قابل‌استفاده مجدد در PowerShell

تا اینجا بیشتر دستورهای PowerShell را به‌صورت مستقیم در ترمینال اجرا کردیم. این روش برای بررسی سریع سیستم و عیب‌یابی مناسب است؛ اما وقتی قرار باشد یک مجموعه عملیات را مرتب تکرار کنیم، بهتر است آن‌ها را داخل یک فایل اسکریپت ذخیره کنیم.

برای مثال، فرض کنید هر بار که می‌خواهیم پروژه Go را اجرا کنیم باید:

1. به پوشه پروژه برویم.
2. پوشه‌های موردنیاز را بررسی کنیم.
3. وجود فایل‌های اجرایی یا DLLها را کنترل کنیم.
4. سرویس‌ها را اجرا کنیم.
5. منتظر آماده‌شدن سرویس‌ها بمانیم.
6. نتیجه عملیات را گزارش کنیم.

اجرای دستی این مراحل هم زمان‌بر است و هم احتمال خطا را افزایش می‌دهد. با یک اسکریپت PowerShell می‌توانیم این مراحل را استاندارد و تکرارپذیر کنیم.

## 6.1. ساخت و اجرای اولین فایل PS1

اسکریپت‌های PowerShell معمولاً با پسوند `.ps1` ذخیره می‌شوند.

برای مثال:

```powershell
New-Item -ItemType Directory -Force .\scripts
notepad .\scripts\hello.ps1
```

داخل فایل `hello.ps1` بنویسید:

```powershell
Write-Host "Hello from PowerShell!"
Write-Host "Current directory: $PWD"
Write-Host "Current time: $(Get-Date)"
```

حالا آن را اجرا کنید:

```powershell
.\scripts\hello.ps1
```

اگر اجرای اسکریپت با خطای Execution Policy مواجه شد، ابتدا وضعیت سیاست‌های اجرا را بررسی کنید:

```powershell
Get-ExecutionPolicy -List
```

در صورت نیاز، برای همان نشست جاری PowerShell می‌توانید از این دستور استفاده کنید:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

این تنظیم فقط روی همان Process یا نشست فعلی اثر می‌گذارد و با بسته‌شدن آن نشست از بین می‌رود.

**نکته امنیتی:** تغییر دائمی Execution Policy سیستم صرفاً برای اجرای یک اسکریپت توصیه نمی‌شود. ابتدا منبع اسکریپت را بررسی کنید و تا جای ممکن از تنظیم محدود به نشست جاری استفاده کنید.

## 6.2. استفاده از پارامترها در اسکریپت

یک اسکریپت خوب نباید برای هر پروژه یا هر اجرا نیاز به ویرایش کد داشته باشد.

به‌جای ثابت‌نویسی مقادیر، می‌توانیم از پارامتر استفاده کنیم.

برای مثال، اسکریپتی می‌نویسیم که یک پورت را بررسی کند:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [ValidateRange(1, 65535)]
    [int]$Port,

    [string]$ComputerName = "127.0.0.1"
)

Test-NetConnection `
    -ComputerName $ComputerName `
    -Port $Port
```

فرض کنیم این کد در فایل `Test-Port.ps1` ذخیره شده است.

اجرا:

```powershell
.\Test-Port.ps1 -Port 5432
```

یا برای یک سیستم دیگر:

```powershell
.\Test-Port.ps1 `
    -ComputerName "192.168.1.10" `
    -Port 5432
```

در این مثال:

- `Mandatory` یعنی پارامتر باید هنگام اجرا مشخص شود.
- `ValidateRange` محدوده مجاز عدد را کنترل می‌کند.
- `[int]` نوع داده پارامتر را مشخص می‌کند.
- مقدار `127.0.0.1` مقدار پیش‌فرض ComputerName است.

به این ترتیب، یک اسکریپت عمومی داریم که می‌تواند برای بررسی پورت PostgreSQL، MongoDB، Redis یا هر سرویس دیگری استفاده شود.

## 6.3. نوشتن تابع در PowerShell

وقتی یک عملیات در چند قسمت اسکریپت تکرار می‌شود، بهتر است آن را به تابع تبدیل کنیم.

ساختار تابع:

```powershell
function Verb-Noun {
    param(
        [string]$Name
    )

    # Function body
}
```

PowerShell برای نام‌گذاری توابع از الگوی Verb-Noun استفاده می‌کند.

برای مشاهده فعل‌های استاندارد:

```powershell
Get-Verb
```

برای مثال:

```powershell
function Test-Endpoint {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Url
    )

    try {
        $null = Invoke-RestMethod `
            -Uri $Url `
            -TimeoutSec 2

        return $true
    }
    catch {
        return $false
    }
}
```

حالا می‌توانیم تابع را چند بار اجرا کنیم:

```powershell
Test-Endpoint -Url "http://localhost:9000/health"

Test-Endpoint -Url "http://localhost:9001/health"
```

خروجی تابع یک مقدار Boolean است:

- `True`: سرویس پاسخ داده است.
- `False`: درخواست با خطا مواجه شده یا سرویس پاسخ نداده است.

دقت کنید که این تابع فقط موفقیت درخواست HTTP را بررسی می‌کند؛ برای اطمینان از سلامت کامل یک سرویس باید محتوای پاسخ و وضعیت مورد انتظار آن را هم اعتبارسنجی کنیم.

## 6.4. مدیریت خطا با try، catch و finally

در اسکریپت‌های واقعی، احتمال بروز خطا همیشه وجود دارد.

برای مثال:

- فایل موردنیاز وجود ندارد.
- سرویس اجرا نشده است.
- درخواست HTTP با خطا مواجه می‌شود.
- برنامه Go هنگام Build شکست می‌خورد.
- DLL موردنیاز پیدا نمی‌شود.

ساختار مدیریت خطا در PowerShell:

```powershell
try {
    # Operations that may fail
}
catch {
    # Error handling
}
finally {
    # Cleanup operations
}
```

مثال:

```powershell
try {
    $response = Invoke-RestMethod `
        -Uri "http://localhost:9000/health" `
        -TimeoutSec 3 `
        -ErrorAction Stop

    Write-Host "Coordinator is responding."
}
catch {
    Write-Host "Coordinator request failed."
    Write-Host $_.Exception.Message
}
finally {
    Write-Host "Health check completed."
}
```

متغیر خودکار `$_` یا `$PSItem` به خطای جاری یا شیء جاری در Pipeline اشاره می‌کند.

### تفاوت خطاهای Terminating و Non-Terminating

همه خطاهای PowerShell به‌صورت خودکار وارد `catch` نمی‌شوند.

برخی خطاها Non-Terminating هستند؛ یعنی اجرای دستورات بعدی ادامه پیدا می‌کند.

برای تبدیل بسیاری از این خطاها به خطاهای قابل‌گرفتن با `catch` از این گزینه استفاده می‌کنیم:

```powershell
-ErrorAction Stop
```

همچنین می‌توانیم در ابتدای اسکریپت بنویسیم:

```powershell
$ErrorActionPreference = "Stop"
```

در این حالت، رفتار پیش‌فرض بسیاری از دستورات برای خطاها تغییر می‌کند.

برای خطای عمدی و کنترل‌شده نیز از `throw` استفاده می‌کنیم:

```powershell
if (-not (Test-Path -LiteralPath ".\go.mod")) {
    throw "go.mod was not found. Run this script from a Go project."
}
```

## 6.5. استفاده از مسیرهای مستقل از پوشه جاری

یکی از اشتباهات رایج در اسکریپت‌نویسی این است که فرض کنیم کاربر همیشه اسکریپت را از یک پوشه مشخص اجرا می‌کند.

برای مثال:

```powershell
$ProjectRoot = ".."
```

این روش همیشه قابل اعتماد نیست؛ چون مسیر نسبی به پوشه جاری ترمینال وابسته است.

راه بهتر استفاده از متغیر خودکار `$PSScriptRoot` است.

این متغیر مسیر پوشه‌ای را نشان می‌دهد که فایل اسکریپت در آن قرار دارد.

مثال:

```powershell
$ProjectRoot = Split-Path -Parent $PSScriptRoot

$ConfigPath = Join-Path $ProjectRoot "config"

$LogPath = Join-Path $ProjectRoot "logs"
```

فرض کنیم ساختار پروژه چنین باشد:

```text
MyGoProject/
│
├── go.mod
├── main.go
│
├── scripts/
│   └── build.ps1
│
├── config/
└── logs/
```

اگر `build.ps1` اجرا شود، می‌توانیم بدون توجه به پوشه جاری ترمینال، مسیر ریشه پروژه را به دست آوریم.

برای اطمینان از معتبر بودن مسیر نیز از `Resolve-Path` استفاده می‌کنیم:

```powershell
$ProjectRoot = Resolve-Path (
    Join-Path $PSScriptRoot ".."
)

$ProjectRoot.Path
```

تفاوت مهم:

- `Join-Path`: مسیرها را به‌شکل مناسب به هم متصل می‌کند.
- `Resolve-Path`: مسیر موجود را به مسیر معتبر و قابل‌شناسایی تبدیل می‌کند.
- `$PSScriptRoot`: مسیر محل قرارگیری اسکریپت را مشخص می‌کند.

## 6.6. ذخیره و استفاده مجدد از توابع کمکی

اگر چند اسکریپت به توابع یکسان نیاز داشته باشند، بهتر است توابع را در یک فایل جداگانه قرار دهیم.

ساختار:

```text
MyGoProject/
│
├── scripts/
│   ├── Helpers.ps1
│   ├── build.ps1
│   └── test.ps1
```

داخل `Helpers.ps1`:

```powershell
function Test-Endpoint {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Url
    )

    try {
        $null = Invoke-RestMethod `
            -Uri $Url `
            -TimeoutSec 2 `
            -ErrorAction Stop

        return $true
    }
    catch {
        return $false
    }
}

function Wait-Endpoint {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Url,

        [int]$TimeoutSeconds = 30
    )

    $Deadline = (Get-Date).AddSeconds($TimeoutSeconds)

    while ((Get-Date) -lt $Deadline) {
        if (Test-Endpoint -Url $Url) {
            return $true
        }

        Start-Sleep -Seconds 1
    }

    return $false
}
```

حالا در `build.ps1` یا هر اسکریپت دیگری می‌توانیم فایل کمکی را بارگذاری کنیم:

```powershell
. "$PSScriptRoot\Helpers.ps1"
```

به این روش Dot Sourcing گفته می‌شود.

نکته مهم: بین نقطه و مسیر فایل باید فاصله وجود داشته باشد.

با Dot Sourcing، توابع و متغیرهای تعریف‌شده در فایل کمکی در Scope فعلی در دسترس قرار می‌گیرند.

## 6.7. ساخت اسکریپت واقعی برای بررسی سرویس‌های پروژه

حالا می‌خواهیم از مطالب قبلی یک ابزار کاربردی بسازیم.

فرض کنید یک پروژه Go چند سرویس HTTP دارد و قبل از اجرای تست‌ها باید مطمئن شویم سرویس‌ها آماده هستند.

فایل زیر را بسازید:

`Test-ProjectServices.ps1`

```powershell
param(
    [int]$TimeoutSeconds = 30
)

$ErrorActionPreference = "Stop"

$Services = @(
    [PSCustomObject]@{
        Name = "Coordinator"
        Url  = "http://localhost:9000/health"
    },
    [PSCustomObject]@{
        Name = "Storage Node"
        Url  = "http://localhost:9001/health"
    }
)

$Results = foreach ($Service in $Services) {

    Write-Host "Checking $($Service.Name)..."

    $Deadline = (Get-Date).AddSeconds($TimeoutSeconds)
    $Ready = $false

    while ((Get-Date) -lt $Deadline) {
        try {
            $null = Invoke-RestMethod `
                -Uri $Service.Url `
                -TimeoutSec 2 `
                -ErrorAction Stop

            $Ready = $true
            break
        }
        catch {
            Start-Sleep -Seconds 1
        }
    }

    [PSCustomObject]@{
        Service = $Service.Name
        Url     = $Service.Url
        Status  = if ($Ready) { "Ready" } else { "Unavailable" }
    }
}

$Results | Format-Table -AutoSize

if ($Results.Status -contains "Unavailable") {
    throw "One or more services are unavailable."
}
```

اجرا:

```powershell
.\Test-ProjectServices.ps1 -TimeoutSeconds 45
```

این اسکریپت:

1. فهرستی از سرویس‌ها و آدرس Health آن‌ها می‌سازد.
2. هر سرویس را بررسی می‌کند.
3. تا مدت مشخصی برای پاسخ‌گویی آن منتظر می‌ماند.
4. نتیجه را به شکل جدول نمایش می‌دهد.
5. اگر حتی یک سرویس آماده نباشد، اجرای اسکریپت را با خطا متوقف می‌کند.

این الگو در فایل اصلی برای راه‌اندازی GoStorage نیز دیده می‌شود: ابتدا وضعیت Coordinator و Storage Node بررسی می‌شود، در صورت نیاز سرویس راه‌اندازی می‌شود و سپس اسکریپت منتظر پاسخ Health می‌ماند. <FileCite ref_id="turn8file4" />

**توجه:** آدرس‌های این نمونه مربوط به نمونه GoStorage موجود در فایل هستند. برای استفاده در پروژه‌های دیگر باید URLها را با آدرس سرویس‌های همان پروژه جایگزین کنید.

## 6.8. کنترل Exit Code برنامه‌های خارجی

وقتی PowerShell یک برنامه خارجی مانند `go.exe` را اجرا می‌کند، می‌توانیم نتیجه اجرای آن را از طریق `$LASTEXITCODE` بررسی کنیم.

مثال:

```powershell
go test ./...

$ExitCode = $LASTEXITCODE

if ($ExitCode -ne 0) {
    throw "Go tests failed with exit code $ExitCode"
}

Write-Host "All Go tests passed."
```

مقادیر متداول:

- `0`: اجرای موفق.
- مقدار غیرصفر: برنامه با خطا یا وضعیت غیرموفق خاتمه یافته است.

این نکته در اسکریپت‌های Build و Test اهمیت زیادی دارد.

برای مثال، اگر `go build` شکست بخورد ولی اسکریپت نتیجه را بررسی نکند، ممکن است مراحل بعدی با یک فایل اجرایی قدیمی ادامه پیدا کنند.

بنابراین پس از اجرای برنامه‌های خارجی، Exit Code را بررسی کنید.

## 6.9. نمونه واقعی: اجرای تست‌های NeuroCallAi با PowerShell

در فایل اصلی، برای اجرای تست‌های مبتنی بر Sherpa-ONNX یک اسکریپت PowerShell ساخته شده است.

مسئله این است که برنامه‌های تست به DLLهای Native نیاز دارند. قبل از اجرای فایل تست، باید وجود DLLهای موردنیاز بررسی شود و مسیر آن‌ها در `PATH` قرار بگیرد.

نمونه ساده‌شده:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string]$TestExe,

    [Parameter(ValueFromRemainingArguments = $true)]
    [string[]]$TestArgs
)

$ErrorActionPreference = "Stop"

$dllBin = Join-Path $PSScriptRoot "..\NeuroCallAi\bin"
$dllBin = (Resolve-Path $dllBin).Path

$dllNames = @(
    "onnxruntime.dll",
    "sherpa-onnx-c-api.dll",
    "sherpa-onnx-cxx-api.dll"
)

foreach ($dllName in $dllNames) {

    $dllPath = Join-Path $dllBin $dllName

    if (-not (Test-Path -LiteralPath $dllPath -PathType Leaf)) {
        throw "Required DLL not found: $dllPath"
    }
}

if (-not (Test-Path -LiteralPath $TestExe -PathType Leaf)) {
    throw "Test executable not found: $TestExe"
}

$env:PATH = "$dllBin;$env:PATH"

& $TestExe @TestArgs

exit $LASTEXITCODE
```

برای اجرا:

```powershell
.\scripts\run-sherpa-test.ps1 `
    -TestExe ".\stt.test.exe"
```

اگر بخواهیم آرگومان‌های بیشتری به برنامه تست بدهیم:

```powershell
.\scripts\run-sherpa-test.ps1 `
    -TestExe ".\stt.test.exe" `
    -TestArgs "-test.v"
```

در این اسکریپت چند نکته مهم وجود دارد:

- `Join-Path` مسیر پوشه DLLها را می‌سازد.
- `Resolve-Path` مسیر را معتبر می‌کند.
- `Test-Path` وجود فایل‌ها را بررسی می‌کند.
- `$env:PATH` مسیر DLLها را فقط برای Process جاری و فرزندان آن تنظیم می‌کند.
- `&` برای اجرای برنامه‌ای استفاده شده که مسیر آن در یک متغیر قرار دارد.
- `@TestArgs` آرایه آرگومان‌ها را به برنامه ارسال می‌کند.
- `exit $LASTEXITCODE` نتیجه واقعی اجرای برنامه تست را به فراخواننده منتقل می‌کند.

در نمونه اصلی فایل، همین الگو برای اجرای تست‌های Sherpa-ONNX استفاده شده و هدف آن اجرای تست‌ها بدون کپی‌کردن DLLها به پوشه‌های مختلف است. <FileCite ref_id="turn8file1" />

## 6.10. نوشتن راهنمای داخلی برای توابع

PowerShell امکان مستندسازی توابع را از طریق Comment-Based Help فراهم می‌کند.

مثال:

```powershell
function Test-Endpoint {
    <#
    .SYNOPSIS
        Checks whether an HTTP endpoint is responding.

    .DESCRIPTION
        Sends an HTTP request to the specified URL.

    .PARAMETER Url
        The endpoint URL.

    .EXAMPLE
        Test-Endpoint -Url "http://localhost:8080/health"
    #>

    param(
        [Parameter(Mandatory = $true)]
        [string]$Url
    )

    try {
        $null = Invoke-RestMethod `
            -Uri $Url `
            -TimeoutSec 2 `
            -ErrorAction Stop

        return $true
    }
    catch {
        return $false
    }
}
```

حالا می‌توانیم راهنمای تابع را مشاهده کنیم:

```powershell
Get-Help Test-Endpoint
```

و برای مشاهده مثال‌ها:

```powershell
Get-Help Test-Endpoint -Examples
```

این کار به‌خصوص زمانی مفید است که اسکریپت‌های پروژه بزرگ‌تر می‌شوند یا چند توسعه‌دهنده از آن‌ها استفاده می‌کنند.

## 6.11. نکات حرفه‌ای برای اسکریپت‌های قابل‌اعتماد

چند عادت ساده می‌تواند کیفیت اسکریپت‌ها را به‌شدت بهتر کند:

**۱. مسیرها را ثابت و قابل پیش‌بینی بسازید.**

به‌جای اتکا به پوشه جاری، از `$PSScriptRoot` و `Join-Path` استفاده کنید.

**۲. ورودی‌ها را اعتبارسنجی کنید.**

از `Mandatory`، `ValidateRange`، `ValidateSet` و بررسی `Test-Path` استفاده کنید.

**۳. خطاها را پنهان نکنید.**

از `try/catch`، `-ErrorAction Stop` و `throw` متناسب با نیاز استفاده کنید.

**۴. نتیجه برنامه‌های خارجی را بررسی کنید.**

پس از اجرای `go test` یا `go build` مقدار `$LASTEXITCODE` را کنترل کنید.

**۵. اطلاعات را به شکل Object برگردانید.**

برای خروجی قابل پردازش، از `PSCustomObject` استفاده کنید. `Write-Host` را برای پیام‌های نمایشی نگه دارید، نه انتقال داده به مراحل بعدی Pipeline.

**۶. عملیات خطرناک را بدون بررسی اجرا نکنید.**

برای حذف، توقف سرویس یا تغییر فایل‌ها ابتدا مسیر و هدف را کنترل کنید. در اسکریپت‌های تغییردهنده، استفاده از `-WhatIf` و `SupportsShouldProcess` را در نظر بگیرید.

**۷. اسکریپت را از چند مسیر اجرا آزمایش کنید.**

به‌خصوص اگر از `$PSScriptRoot` استفاده می‌کنید، بررسی کنید که اجرای اسکریپت از پوشه‌ای غیر از پوشه پروژه نیز درست عمل کند.

---

## تمرین عملی فصل ششم

یک فایل به نام `Check-GoProject.ps1` بسازید که کارهای زیر را انجام دهد:

1. وجود فایل `go.mod` را بررسی کند.
2. نسخه Go را با `go version` نمایش دهد.
3. دستور `go test ./...` را اجرا کند.
4. Exit Code تست را بررسی کند.
5. نتیجه را به شکل یک `PSCustomObject` نمایش دهد.
6. در صورت شکست تست‌ها، اسکریپت با خطای مناسب خاتمه پیدا کند.

ساختار پیشنهادی:

```powershell
$ErrorActionPreference = "Stop"

# 1. Check go.mod

# 2. Show Go version

# 3. Run Go tests

# 4. Check LASTEXITCODE

# 5. Display structured result
```

**هدف تمرین:** تبدیل چند دستور پراکنده به یک ابزار کوچک و قابل استفاده مجدد برای پروژه‌های Go.

## جمع‌بندی فصل ششم

در این فصل یاد گرفتیم چطور:

- فایل‌های `.ps1` بسازیم و اجرا کنیم.
- پارامترهای قابل اعتبارسنجی تعریف کنیم.
- توابع قابل استفاده مجدد بنویسیم.
- خطاها را مدیریت کنیم.
- مسیرهای مستقل از پوشه جاری بسازیم.
- توابع کمکی را بین اسکریپت‌ها به اشتراک بگذاریم.
- سرویس‌ها را بررسی کنیم و برای آماده‌شدن آن‌ها منتظر بمانیم.
- برنامه‌های Go و تست‌های وابسته به DLL را از PowerShell اجرا کنیم.
- Exit Code را برای تشخیص موفقیت یا شکست بررسی کنیم.

در فصل بعد وارد مدیریت عملی پروژه‌های Go می‌شویم: اجرای `go build`، `go test`، مدیریت خروجی Build، اجرای چند مرحله‌ای تست‌ها و ساخت گردش‌کارهای خودکار برای توسعه و عیب‌یابی.

# فصل هفتم: مدیریت پروژه‌های Go، Build و Test با PowerShell

یکی از مهم‌ترین کاربردهای PowerShell برای توسعه‌دهندگان Go، خودکارسازی عملیات تکراری پروژه است.

در یک پروژه واقعی، معمولاً با مجموعه‌ای از عملیات روبه‌رو هستیم:

- بررسی ساختار پروژه و فایل `go.mod`
- بررسی نسخه Go
- قالب‌بندی کدها
- اجرای تست‌ها
- اجرای تست‌های Race Detector
- بررسی خطاهای احتمالی
- ساخت فایل اجرایی
- ذخیره خروجی Build و Test
- بررسی نتیجه عملیات
- اجرای برنامه با آرگومان‌های موردنیاز

اگر این دستورات را هر بار به‌صورت دستی اجرا کنیم، احتمال فراموش‌شدن یک مرحله یا اشتباه در ترتیب اجرای دستورات وجود دارد.

در این فصل یک گردش‌کار قابل‌استفاده مجدد برای این عملیات می‌سازیم.

## 7.1. ورود به پوشه پروژه Go

ابتدا باید مطمئن شویم دستورات را در مسیر درست اجرا می‌کنیم.

برای مثال:

```powershell
Set-Location C:\Projects\MyGoProject
```

یا:

```powershell
cd C:\Projects\MyGoProject
```

حالا وجود فایل `go.mod` را بررسی می‌کنیم:

```powershell
Test-Path .\go.mod
```

اگر خروجی `True` باشد، فایل در مسیر جاری وجود دارد.

برای مشاهده مشخصات پروژه:

```powershell
Get-Item .\go.mod |
    Format-List FullName, Length, LastWriteTime
```

برای بررسی نسخه Go:

```powershell
go version
```

و برای مشاهده تنظیمات مهم محیط Go:

```powershell
go env
```

برخی متغیرهای کاربردی:

```powershell
go env GOROOT
go env GOPATH
go env GOOS
go env GOARCH
go env CGO_ENABLED
```

این اطلاعات هنگام بررسی مشکلات Build، وابستگی‌های Native و تفاوت محیط‌های توسعه اهمیت دارند.

## 7.2. قالب‌بندی کدها با gofmt

در Go، قالب‌بندی استاندارد کد اهمیت زیادی دارد.

برای قالب‌بندی یک فایل:

```powershell
gofmt -w .\main.go
```

برای قالب‌بندی همه فایل‌های Go در پروژه:

```powershell
Get-ChildItem . -Recurse -File -Filter *.go |
    Where-Object {
        $_.FullName -notmatch '[\\/](vendor|\.git)[\\/]'
    } |
    ForEach-Object {
        gofmt -w $_.FullName

        if ($LASTEXITCODE -ne 0) {
            throw "gofmt failed: $($_.FullName)"
        }
    }
```

در این مثال:

- `Get-ChildItem` فایل‌های Go را پیدا می‌کند.
- `Where-Object` پوشه‌های غیرضروری را کنار می‌گذارد.
- `ForEach-Object` روی هر فایل عملیات انجام می‌دهد.
- `gofmt -w` تغییرات قالب‌بندی را در همان فایل ذخیره می‌کند.

**نکته:** دستور `gofmt -w` فایل‌ها را تغییر می‌دهد. اگر می‌خواهید قبل از تغییر، وضعیت کد را بررسی کنید، ابتدا از کنترل نسخه Git استفاده کنید یا فقط خروجی قالب‌بندی را مشاهده کنید:

```powershell
gofmt .\main.go
```

## 7.3. اجرای go test

ساده‌ترین روش اجرای تست‌های پروژه:

```powershell
go test ./...
```

معنی `./...` این است که پکیج‌های پروژه از مسیر جاری به بعد بررسی شوند.

برای نمایش جزئیات تست‌ها:

```powershell
go test -v ./...
```

برای اجرای تست‌های یک پکیج:

```powershell
go test ./internal/storage
```

برای اجرای یک تست مشخص:

```powershell
go test ./internal/storage -run '^TestUpload$'
```

برای اجرای تست مشخص همراه با جزئیات:

```powershell
go test -v ./internal/storage -run '^TestUpload$'
```

برای اجرای مجدد تست‌ها و جلوگیری از استفاده از نتیجه Cache:

```powershell
go test -count=1 ./...
```

این گزینه هنگام عیب‌یابی مفید است؛ چون نمی‌خواهیم نتیجه قبلی تست جای اجرای واقعی را بگیرد.

## 7.4. کنترل هم‌زمانی و Race Detector

در پروژه‌هایی که از Goroutine و Channel استفاده می‌کنند، پیدا کردن مشکلات هم‌زمانی اهمیت زیادی دارد.

Go ابزار Race Detector را در اختیار ما قرار می‌دهد:

```powershell
go test -race ./...
```

برای اجرای یک تست مشخص:

```powershell
go test -race `
    ./core `
    -run '^TestIntegrationSIPBYECleanup$' `
    -count=1 `
    -timeout=30s `
    -v
```

پارامترها:

- `-race`: بررسی دسترسی‌های هم‌زمان مشکل‌دار به حافظه.
- `-run`: انتخاب تست موردنظر.
- `-count=1`: اجرای واقعی تست بدون استفاده از Cache.
- `-timeout`: حداکثر زمان اجرای تست.
- `-v`: نمایش جزئیات.

در فایل اصلی از همین الگو برای بررسی تست‌های Integration و مشکلات مربوط به چرخه عمر Workerها و تماس‌ها استفاده شده است. <FileCite ref_id="turn9file3" />

نکته مهم: Race Detector جایگزین تست‌های معمولی نیست. همچنین فعال‌بودن آن سربار اجرایی دارد و برای اجرای آن باید محیط و ابزارهای موردنیاز Go از Race Detector پشتیبانی کنند.

## 7.5. اجرای go vet

دستور `go vet` برخی الگوهای مشکوک و خطاهای احتمالی در کد Go را بررسی می‌کند.

```powershell
go vet ./...
```

برای بررسی یک پکیج:

```powershell
go vet ./core
```

این دستور با تست‌ها تفاوت دارد:

- `go test` تست‌های نوشته‌شده را اجرا می‌کند.
- `go vet` تحلیل‌های ایستای مشخصی را روی کد انجام می‌دهد.
- موفقیت `go vet` به معنی اثبات نبود تمام خطاهای برنامه نیست.

برای یک گردش‌کار پایه می‌توانیم هر سه مرحله را اجرا کنیم:

```powershell
gofmt -w .
go vet ./...
go test ./...
```

البته `gofmt -w .` در پروژه‌های بزرگ یا ساختارهای چندبخشی باید با دقت استفاده شود. اگر می‌خواهید فقط فایل‌های مشخصی را تغییر دهید، ابتدا فهرست آن‌ها را استخراج کنید.

## 7.6. ذخیره خروجی Build و Test در فایل لاگ

یکی از مشکلات اجرای تست‌ها در ترمینال این است که با بسته‌شدن ترمینال یا اجرای دستورات بعدی، پیدا کردن خطاهای قبلی دشوار می‌شود.

برای ذخیره خروجی در فایل:

```powershell
New-Item -ItemType Directory -Force .\logs |
    Out-Null

go test -v ./... *> .\logs\test-full.log
```

در PowerShell، عملگر `*>` جریان‌های خروجی مختلف را در مقصد هدایت می‌کند.

حالا می‌توانیم خروجی را بررسی کنیم:

```powershell
Get-Content .\logs\test-full.log
```

یا فقط انتهای فایل را ببینیم:

```powershell
Get-Content .\logs\test-full.log -Tail 40
```

برای پیدا کردن خطاهای مهم:

```powershell
Select-String `
    -Path .\logs\test-full.log `
    -Pattern '--- FAIL:|^FAIL\s|panic:|fatal error:|undefined:|cannot find|build failed'
```

برای استخراج خلاصه شکست‌ها:

```powershell
Select-String `
    -Path .\logs\test-full.log `
    -Pattern '--- FAIL:|--- SKIP:|^FAIL\s|panic:|fatal error:|undefined:|cannot find|build failed' |
    Set-Content .\logs\test-summary.log
```

مشاهده خلاصه:

```powershell
Get-Content .\logs\test-summary.log
```

این روش در فایل اصلی برای بررسی لاگ‌های تست پروژه و جداکردن خطاهای مهم استفاده شده است. <FileCite ref_id="turn9file3" />

## 7.7. اجرای تست و تشخیص نتیجه واقعی

یک نکته بسیار مهم وجود دارد: بعد از اجرای برنامه خارجی مثل `go test` باید مقدار `$LASTEXITCODE` را بلافاصله ذخیره کنیم.

مثال:

```powershell
go test ./... *> .\logs\test.log

$TestExitCode = $LASTEXITCODE

if ($TestExitCode -ne 0) {
    throw "Go tests failed. Check logs\test.log"
}

Write-Host "All tests passed."
```

چرا باید مقدار را بلافاصله ذخیره کنیم؟

چون اجرای یک برنامه خارجی دیگر ممکن است مقدار `$LASTEXITCODE` را تغییر دهد.

همچنین نباید فقط به وجود فایل لاگ یا خالی‌بودن آن اعتماد کنیم. ممکن است برنامه شکست خورده باشد ولی فایل لاگ همچنان ایجاد شده باشد.

**قاعده:** برای تشخیص موفقیت اجرای `go.exe`، Exit Code را بررسی کنید.

## 7.8. ساخت فایل اجرایی با go build

برای ساخت برنامه Go:

```powershell
go build .
```

در این حالت فایل اجرایی معمولاً در پوشه جاری ساخته می‌شود.

برای تعیین نام و محل خروجی:

```powershell
New-Item -ItemType Directory -Force .\build |
    Out-Null

go build -o .\build\server.exe .
```

بررسی نتیجه:

```powershell
if ($LASTEXITCODE -ne 0) {
    throw "Build failed."
}

Get-Item .\build\server.exe |
    Format-List FullName, Length, LastWriteTime
```

در پروژه‌های بزرگ‌تر بهتر است فایل اجرایی را در پوشه‌ای جدا از سورس نگه داریم.

ساختار پیشنهادی:

```text
MyGoProject/
│
├── go.mod
├── go.sum
├── main.go
│
├── build/
│   └── server.exe
│
├── logs/
│
├── scripts/
│
└── internal/
```

## 7.9. ساخت اسکریپت Build قابل‌استفاده مجدد

حالا می‌خواهیم یک اسکریپت واقعی بسازیم که مسیر پروژه را از محل خودش تشخیص دهد و Build را اجرا کند.

فایل:

`build.ps1`

```powershell
param(
    [string]$OutputName = "server.exe"
)

$ErrorActionPreference = "Stop"

$ProjectRoot = Split-Path -Parent $PSScriptRoot

$BuildDir = Join-Path $ProjectRoot "build"
$OutputPath = Join-Path $BuildDir $OutputName

$GoMod = Join-Path $ProjectRoot "go.mod"

if (-not (Test-Path -LiteralPath $GoMod -PathType Leaf)) {
    throw "go.mod not found: $ProjectRoot"
}

if (-not (Get-Command go -ErrorAction SilentlyContinue)) {
    throw "Go executable was not found in PATH."
}

New-Item `
    -ItemType Directory `
    -Force `
    -Path $BuildDir |
    Out-Null

Push-Location $ProjectRoot

try {
    Write-Host "Building project..."

    go build -o $OutputPath .

    $BuildExitCode = $LASTEXITCODE

    if ($BuildExitCode -ne 0) {
        throw "Go build failed with exit code $BuildExitCode"
    }

    if (-not (Test-Path -LiteralPath $OutputPath -PathType Leaf)) {
        throw "Build output was not created: $OutputPath"
    }

    Write-Host "Build successful."
    Write-Host "Output: $OutputPath"
}
finally {
    Pop-Location
}
```

اجرا:

```powershell
.\scripts\build.ps1
```

یا با نام خروجی دلخواه:

```powershell
.\scripts\build.ps1 -OutputName "my-service.exe"
```

در این اسکریپت چند نکته مهم داریم:

- `$PSScriptRoot` محل اسکریپت را مشخص می‌کند.
- `Split-Path` مسیر ریشه پروژه را استخراج می‌کند.
- `Join-Path` مسیر خروجی را می‌سازد.
- `Push-Location` وارد پوشه پروژه می‌شود.
- `Pop-Location` پس از پایان کار، مسیر قبلی را بازمی‌گرداند.
- `try/finally` تضمین می‌کند که مسیر جاری حتی در صورت بروز خطا بازیابی شود.
- `$LASTEXITCODE` نتیجه اجرای `go build` را بررسی می‌کند.

## 7.10. اجرای تست‌های چند پکیج به‌صورت مرحله‌ای

گاهی نمی‌خواهیم همه تست‌ها را یکجا اجرا کنیم.

برای مثال در یک پروژه چندبخشی ممکن است بخواهیم ابتدا TTS، سپس STT و بعد Core را بررسی کنیم.

نمونه:

```powershell
$ErrorActionPreference = "Stop"

$Packages = @(
    "./NeuroCallAi/pkg/tts",
    "./NeuroCallAi/pkg/stt",
    "./NeuroCallAi/pkg/neurocall",
    "./NeuroCallAi/core"
)

foreach ($Package in $Packages) {

    Write-Host "`n===== TESTING $Package =====" `
        -ForegroundColor Cyan

    go test -v $Package

    $TestExitCode = $LASTEXITCODE

    if ($TestExitCode -ne 0) {
        throw "Tests failed in package: $Package"
    }

    Write-Host "PASS: $Package" `
        -ForegroundColor Green
}
```

مزیت اجرای مرحله‌ای:

- مشخص می‌شود کدام پکیج شکست خورده است.
- بررسی خطاها آسان‌تر می‌شود.
- لازم نیست برای پیدا کردن مشکل، کل خروجی تست‌ها را جست‌وجو کنیم.
- می‌توانیم برای هر پکیج گزارش مستقل تولید کنیم.

در فایل اصلی نیز اجرای تست‌های TTS، STT، NeuroCall و Core به‌صورت مرحله‌ای انجام شده است. <FileCite ref_id="turn9file5" />

## 7.11. اجرای تست‌ها با Runner سفارشی در ویندوز

گاهی اجرای مستقیم فایل تست کافی نیست.

برای مثال، بعضی تست‌ها به DLLهای Native نیاز دارند. در چنین شرایطی می‌توانیم از گزینه `-exec` در `go test` استفاده کنیم.

این گزینه به Go اجازه می‌دهد برنامه تست ساخته‌شده را از طریق یک برنامه واسط اجرا کند.

نمونه:

```powershell
$Runner = (Resolve-Path .\scripts\run-sherpa-test.cmd).Path

go test -v `
    -exec $Runner `
    ./NeuroCallAi/pkg/tts
```

در این روش، Runner می‌تواند قبل از اجرای فایل تست:

1. وجود فایل اجرایی تست را بررسی کند.
2. DLLهای لازم را پیدا کند.
3. مسیر DLLها را به `PATH` اضافه کند.
4. فایل تست را اجرا کند.
5. Exit Code واقعی را به Go برگرداند.

نمونه PowerShell Runner در فایل اصلی:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string]$TestExe,

    [Parameter(ValueFromRemainingArguments = $true)]
    [string[]]$TestArgs
)

$ErrorActionPreference = "Stop"

$dllBin = Join-Path $PSScriptRoot "..\NeuroCallAi\bin"
$dllBin = (Resolve-Path $dllBin).Path

$dllNames = @(
    "onnxruntime.dll",
    "sherpa-onnx-c-api.dll",
    "sherpa-onnx-cxx-api.dll"
)

foreach ($dllName in $dllNames) {

    $dllPath = Join-Path $dllBin $dllName

    if (-not (Test-Path -LiteralPath $dllPath -PathType Leaf)) {
        throw "Required DLL not found: $dllPath"
    }
}

if (-not (Test-Path -LiteralPath $TestExe -PathType Leaf)) {
    throw "Test executable not found: $TestExe"
}

$env:PATH = "$dllBin;$env:PATH"

& $TestExe @TestArgs

exit $LASTEXITCODE
```

این الگو زمانی مفید است که اجرای برنامه به DLLهای Native وابسته باشد و بخواهیم بدون کپی‌کردن مکرر DLLها، مسیر مرکزی آن‌ها را در اختیار برنامه قرار دهیم. <FileCite ref_id="turn9file1" />

**نکته مهم درباره `-exec`:** برنامه واسط باید قرارداد آرگومان‌های اجرای تست Go را درست رعایت کند و Exit Code را بدون تغییر منتقل کند. اگر آرگومان‌ها اشتباه منتقل شوند، ممکن است تست‌ها اجرا نشوند یا گزینه‌هایی مثل `-test.run` و `-test.timeout` به برنامه نرسند.

## 7.12. ذخیره لاگ مستقل برای هر مرحله

برای پروژه‌های بزرگ، بهتر است خروجی هر مرحله را در فایل جداگانه ذخیره کنیم.

مثال:

```powershell
$LogDir = ".\logs"

New-Item -ItemType Directory -Force $LogDir |
    Out-Null

$Timestamp = Get-Date -Format "yyyyMMdd-HHmmss"

$TestLog = Join-Path $LogDir "test-$Timestamp.log"
$VetLog = Join-Path $LogDir "vet-$Timestamp.log"
$BuildLog = Join-Path $LogDir "build-$Timestamp.log"
```

اجرای Vet:

```powershell
go vet ./... *> $VetLog

$VetExitCode = $LASTEXITCODE
```

اجرای Test:

```powershell
go test -count=1 ./... *> $TestLog

$TestExitCode = $LASTEXITCODE
```

اجرای Build:

```powershell
go build -o .\build\server.exe . *> $BuildLog

$BuildExitCode = $LASTEXITCODE
```

حالا می‌توانیم وضعیت هر مرحله را در یک Object جمع‌آوری کنیم:

```powershell
$Report = [PSCustomObject]@{
    VetExitCode   = $VetExitCode
    TestExitCode  = $TestExitCode
    BuildExitCode = $BuildExitCode
    VetLog        = $VetLog
    TestLog       = $TestLog
    BuildLog      = $BuildLog
}

$Report | Format-List
```

به این ترتیب، علاوه بر خروجی متنی، یک گزارش ساختاریافته نیز داریم که می‌توان آن را در مراحل بعدی پردازش کرد.

## 7.13. اسکریپت یکپارچه Build و Test

حالا می‌توانیم یک گردش‌کار کامل بسازیم.

فایل:

`Build-Test.ps1`

```powershell
param(
    [switch]$Race
)

$ErrorActionPreference = "Stop"

$ProjectRoot = Split-Path -Parent $PSScriptRoot

$LogDir = Join-Path $ProjectRoot "logs"
$BuildDir = Join-Path $ProjectRoot "build"

New-Item -ItemType Directory -Force $LogDir, $BuildDir |
    Out-Null

$Timestamp = Get-Date -Format "yyyyMMdd-HHmmss"

$VetLog = Join-Path $LogDir "vet-$Timestamp.log"
$TestLog = Join-Path $LogDir "test-$Timestamp.log"
$BuildLog = Join-Path $LogDir "build-$Timestamp.log"

$OutputPath = Join-Path $BuildDir "server.exe"

$Results = @()

function Invoke-GoStep {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Name,

        [Parameter(Mandatory = $true)]
        [string]$LogPath,

        [Parameter(Mandatory = $true)]
        [scriptblock]$Command
    )

    Write-Host "`n===== $Name =====" -ForegroundColor Cyan

    & $Command *> $LogPath

    $ExitCode = $LASTEXITCODE

    $ResultsRecord = [PSCustomObject]@{
        Step     = $Name
        ExitCode = $ExitCode
        Log      = $LogPath
        Status   = if ($ExitCode -eq 0) { "PASS" } else { "FAIL" }
    }

    $script:Results += $ResultsRecord

    if ($ExitCode -ne 0) {
        throw "$Name failed. See log: $LogPath"
    }

    Write-Host "$Name completed successfully." `
        -ForegroundColor Green
}

$GoMod = Join-Path $ProjectRoot "go.mod"

if (-not (Test-Path -LiteralPath $GoMod -PathType Leaf)) {
    throw "go.mod not found."
}

Push-Location $ProjectRoot

try {
    Invoke-GoStep `
        -Name "GO VET" `
        -LogPath $VetLog `
        -Command { go vet ./... }

    if ($Race) {
        Invoke-GoStep `
            -Name "GO TEST RACE" `
            -LogPath $TestLog `
            -Command { go test -race -count=1 ./... }
    }
    else {
        Invoke-GoStep `
            -Name "GO TEST" `
            -LogPath $TestLog `
            -Command { go test -count=1 ./... }
    }

    Invoke-GoStep `
        -Name "GO BUILD" `
        -LogPath $BuildLog `
        -Command { go build -o $OutputPath . }

    if (-not (Test-Path -LiteralPath $OutputPath -PathType Leaf)) {
        throw "Build output was not created."
    }

    Write-Host "`nBUILD AND TEST PIPELINE COMPLETED." `
        -ForegroundColor Green
}
finally {
    Pop-Location

    if ($Results.Count -gt 0) {
        Write-Host "`n===== PIPELINE REPORT ====="

        $Results | Format-Table -AutoSize
    }
}
```

اجرا در حالت عادی:

```powershell
.\scripts\Build-Test.ps1
```

اجرا همراه با Race Detector:

```powershell
.\scripts\Build-Test.ps1 -Race
```

این اسکریپت سه مرحله اصلی را اجرا می‌کند:

1. `go vet`
2. `go test`
3. `go build`

اگر هر مرحله شکست بخورد، اجرای مراحل بعدی متوقف می‌شود.

خروجی هر مرحله نیز در یک فایل مستقل ذخیره می‌شود.

**نکته پیاده‌سازی:** در این نمونه، `Invoke-GoStep` برای کوتاه نگه‌داشتن کد از `$script:Results` استفاده می‌کند. در اسکریپت‌های پیچیده‌تر بهتر است آرایه گزارش را با Scope مشخص و طراحی دقیق‌تر به تابع منتقل کنیم یا نتیجه هر فراخوانی را مستقیماً از تابع دریافت کنیم.

## 7.14. اجرای برنامه Go با آرگومان‌ها

بعد از Build ممکن است بخواهیم برنامه را با آرگومان‌های مختلف اجرا کنیم.

مثال:

```powershell
& .\build\server.exe
```

با آرگومان:

```powershell
& .\build\server.exe -config .\config\app.json
```

اگر مسیر فایل اجرایی داخل متغیر باشد، استفاده از Call Operator یعنی `&` ضروری است:

```powershell
$AppExe = ".\build\server.exe"

& $AppExe -config ".\config\app.json"
```

برای بررسی Exit Code:

```powershell
& $AppExe -config ".\config\app.json"

$AppExitCode = $LASTEXITCODE

Write-Host "Application exit code: $AppExitCode"
```

## 7.15. نکات مهم هنگام اجرای دستورات Go در ویندوز

**۱. مراقب مسیر جاری باشید.**

بسیاری از دستورات Go به مسیر جاری وابسته‌اند. برای اسکریپت‌های قابل‌استفاده مجدد، `Push-Location` و `Pop-Location` گزینه‌های مناسبی هستند.

**۲. Exit Code را بلافاصله ذخیره کنید.**

پس از اجرای `go test`، `go build` یا برنامه اجرایی، مقدار `$LASTEXITCODE` را ذخیره کنید.

**۳. خروجی تست را فقط به ترمینال محدود نکنید.**

در پروژه‌های بزرگ، نگهداری لاگ برای بررسی شکست‌ها ضروری است.

**۴. تست‌های وابسته به منابع خارجی را از تست‌های سریع جدا کنید.**

برای مثال، تست‌هایی که به فایل‌های صوتی، مدل‌های بزرگ، DLLهای Native یا سرویس‌های محلی نیاز دارند، ممکن است شرایط اجرای متفاوتی داشته باشند.

**۵. Race Detector را متناسب با محیط اجرا کنید.**

اجرای `go test -race` ممکن است به ابزارها و تنظیمات سازگار با محیط ویندوز نیاز داشته باشد.

**۶. خروجی Build قدیمی را با Build جدید اشتباه نگیرید.**

بعد از Build موفق، وجود فایل خروجی و زمان آخرین تغییر آن را بررسی کنید.

**۷. فایل‌های اجرایی تست را با برنامه اصلی اشتباه نگیرید.**

دستور `go test -c` یک فایل اجرایی مخصوص تست تولید می‌کند. این فایل جایگزین خروجی Build برنامه اصلی نیست.

---

## تمرین عملی فصل هفتم

یک اسکریپت با نام `Go-Quality-Check.ps1` بسازید که مراحل زیر را اجرا کند:

1. وجود `go.mod` را بررسی کند.
2. نسخه Go را نمایش دهد.
3. `go vet ./...` را اجرا کند.
4. `go test -count=1 ./...` را اجرا کند.
5. در صورت شکست هر مرحله، لاگ همان مرحله را ذخیره و اجرا را متوقف کند.
6. در صورت موفقیت، با `go build` یک فایل اجرایی در پوشه `build` بسازد.
7. در پایان، نتیجه مراحل را در قالب یک جدول نمایش دهد.

سپس یک قابلیت اختیاری اضافه کنید تا با پارامتر `-Race`، تست‌ها با Race Detector اجرا شوند.

## جمع‌بندی فصل هفتم

در این فصل یاد گرفتیم چطور PowerShell را به ابزار مدیریت چرخه توسعه Go تبدیل کنیم.

موضوعات اصلی:

- ورود به مسیر پروژه و بررسی `go.mod`
- استفاده از `go version` و `go env`
- قالب‌بندی کد با `gofmt`
- اجرای `go test` و `go vet`
- استفاده از Race Detector
- ذخیره خروجی‌ها در فایل‌های لاگ
- تشخیص شکست از طریق `$LASTEXITCODE`
- ساخت فایل اجرایی با `go build`
- اجرای مرحله‌ای تست پکیج‌ها
- استفاده از Runner سفارشی برای تست‌های وابسته به DLL
- ساخت گردش‌کار یکپارچه Build و Test

در فصل بعد به سراغ لاگ‌گیری و عیب‌یابی پروژه‌های واقعی می‌رویم؛ جایی که یاد می‌گیریم با PowerShell از میان هزاران خط لاگ، خطاهای مهم را پیدا کنیم، زمان وقوع آن‌ها را بررسی کنیم و ارتباط بین رویدادهای مختلف را تشخیص دهیم.



# فصل هشتم: لاگ‌گیری و عیب‌یابی پروژه‌های واقعی

## مقدمه

در پروژه‌های نرم‌افزاری، بسیاری از مشکلات هنگام اجرای برنامه اتفاق می‌افتند؛ نه هنگام نوشتن کد یا کامپایل.

برای مثال:

- برنامه اجرا می‌شود، اما بعد از مدتی متوقف می‌شود.
- یک درخواست HTTP با خطای Timeout مواجه می‌شود.
- یک Worker متوقف می‌شود، اما برنامه همچنان تصور می‌کند فعال است.
- ارتباط SIP برقرار می‌شود، اما صدای RTP دریافت نمی‌شود.
- پردازش STT انجام می‌شود، اما متن خالی برمی‌گردد.
- یک درخواست PostgreSQL شکست می‌خورد و چند خطای دیگر به دنبال آن ظاهر می‌شوند.

در چنین شرایطی، لاگ‌ها مهم‌ترین ابزار ما برای فهمیدن اتفاقات داخل برنامه هستند.

PowerShell امکانات بسیار خوبی برای جمع‌آوری، فیلترکردن، دسته‌بندی، مقایسه و تحلیل لاگ‌ها دارد.

در این فصل یاد می‌گیریم چطور از PowerShell به‌عنوان یک ابزار عیب‌یابی واقعی برای پروژه‌های Go استفاده کنیم.

---

## ۱. تفاوت خروجی عادی، خطا و فایل لاگ

برنامه‌ها معمولاً اطلاعات خود را از دو جریان اصلی خروجی ارسال می‌کنند:

| جریان | کاربرد |
|---|---|
| `stdout` | خروجی عادی برنامه |
| `stderr` | پیام‌های خطا و هشدار |

در PowerShell می‌توانیم این خروجی‌ها را جداگانه یا با هم ذخیره کنیم.

برای مثال:

```powershell
go run .
```

خروجی برنامه مستقیماً در ترمینال نمایش داده می‌شود.

اگر بخواهیم خروجی عادی و خطا را با هم به یک فایل بفرستیم:

```powershell
go run . *> .\logs\run.log
```

عملگر `*>` جریان‌های خروجی PowerShell را در یک فایل ذخیره می‌کند.

برای مشاهده فایل:

```powershell
Get-Content .\logs\run.log
```

برای دیدن آخرین خطوط:

```powershell
Get-Content .\logs\run.log -Tail 50
```

نکته مهم: خروجی برنامه‌های Native مانند Go با جریان‌های PowerShell تفاوت‌هایی دارد. در PowerShell 7، رفتار هدایت خروجی برنامه‌های Native بهبود یافته است؛ اما در Windows PowerShell 5.1 ممکن است در بعضی سناریوها، خصوصاً هنگام استفاده از Pipeline، رفتار متفاوتی ببینید.

برای همین بهتر است هنگام اجرای برنامه‌های Go، روش ذخیره خروجی را متناسب با نسخه PowerShell آزمایش کنید.

---

## ۲. ذخیره خروجی با Out-File، Set-Content و Add-Content

### Out-File

برای ذخیره خروجی یک دستور:

```powershell
Get-Process |
    Out-File .\logs\processes.log
```

می‌توانیم Encoding را نیز مشخص کنیم:

```powershell
Get-Process |
    Out-File .\logs\processes.log -Encoding utf8
```

### Set-Content

برای ایجاد فایل یا جایگزین‌کردن محتوای قبلی:

```powershell
Set-Content .\logs\status.log "Application started"
```

اگر فایل از قبل وجود داشته باشد، محتوای قبلی جایگزین می‌شود.

### Add-Content

برای اضافه‌کردن اطلاعات به انتهای فایل:

```powershell
Add-Content .\logs\status.log "Database connected"
```

### Tee-Object

گاهی می‌خواهیم خروجی هم‌زمان در ترمینال نمایش داده شود و در فایل ذخیره شود.

```powershell
go run . 2>&1 |
    Tee-Object -FilePath .\logs\run.log
```

این روش برای مشاهده اجرای زنده برنامه و ذخیره خروجی بسیار کاربردی است.

توجه کنید که استفاده از `2>&1` و Pipeline برای Native Commandها ممکن است رفتار متفاوتی در نسخه‌های مختلف PowerShell داشته باشد. اگر خروجی خطا در فایل ذخیره نمی‌شود، ابتدا نسخه PowerShell و رفتار هدایت خروجی را بررسی کنید.

---

## ۳. ساخت فایل لاگ با نام و زمان اجرای برنامه

بهتر است هر بار اجرای برنامه، فایل لاگ جداگانه‌ای داشته باشد.

این کار باعث می‌شود لاگ اجرای قبلی با اجرای جدید ترکیب نشود.

```powershell
$logDir = ".\logs"

New-Item -ItemType Directory -Force -Path $logDir |
    Out-Null

$timestamp = Get-Date -Format "yyyyMMdd-HHmmss"

$logFile = Join-Path $logDir "run-$timestamp.log"

Write-Host "Log file: $logFile"

go run . 2>&1 |
    Tee-Object -FilePath $logFile
```

نام فایل ممکن است به این شکل باشد:

```text
run-20261228-103015.log
```

برای بررسی فایل ایجادشده:

```powershell
Get-Item $logFile |
    Select-Object FullName, Length, LastWriteTime
```

### پیدا کردن آخرین فایل لاگ

اگر تعداد زیادی فایل لاگ داشته باشیم:

```powershell
$log = Get-ChildItem .\logs -Filter "run-*.log" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1

$log.FullName
```

سپس:

```powershell
Get-Content $log.FullName -Tail 50
```

این الگو برای پروژه‌هایی که مرتب اجرا و آزمایش می‌شوند بسیار مفید است.

---

## ۴. ذخیره Exit Code برنامه

یکی از اشتباهات رایج هنگام عیب‌یابی این است که فقط خروجی متنی برنامه بررسی می‌شود.

اما ممکن است برنامه پیامی چاپ کند و در نهایت با کد خروج غیرصفر متوقف شود؛ یا برعکس، متن خروجی خطا داشته باشد ولی فرمان با موفقیت تمام شده باشد.

برای فرمان‌های Native مثل `go test` و `go build`، متغیر زیر اهمیت زیادی دارد:

```powershell
$LASTEXITCODE
```

مثال:

```powershell
go test ./...

$exitCode = $LASTEXITCODE

"Exit Code: $exitCode"
```

تفسیر معمول:

- `0`: موفقیت
- عدد غیرصفر: شکست یا وضعیت غیرموفق

**نکته بسیار مهم:** مقدار `$LASTEXITCODE` را بلافاصله بعد از اجرای فرمان Native ذخیره کنید؛ چون اجرای یک فرمان Native دیگر می‌تواند مقدار آن را تغییر دهد.

مثال اشتباه:

```powershell
go test ./...

Get-Process

$exitCode = $LASTEXITCODE
```

در این مثال ممکن است دیگر کد خروج مربوط به `go test` را در اختیار نداشته باشیم.

روش بهتر:

```powershell
go test ./...

$testExitCode = $LASTEXITCODE

Get-Process

"Test Exit Code: $testExitCode"
```

---

## ۵. مشاهده زنده تغییرات فایل لاگ

گاهی برنامه در حال اجراست و می‌خواهیم بدون توقف آن، خروجی جدید را مشاهده کنیم.

از `Get-Content` با پارامتر `-Wait` استفاده می‌کنیم:

```powershell
Get-Content .\logs\run.log -Wait
```

این دستور منتظر اضافه‌شدن خطوط جدید می‌ماند.

برای مشاهده فقط آخرین خطوط و ادامه دنبال‌کردن فایل:

```powershell
Get-Content .\logs\run.log -Tail 50 -Wait
```

این دستور مشابه رفتار `tail -f` در سیستم‌های Unix است.

برای توقف مشاهده زنده:

```text
Ctrl + C
```

این دستور فقط مشاهده را متوقف می‌کند؛ لزوماً برنامه‌ای که فایل لاگ را تولید می‌کند متوقف نخواهد شد.

---

## ۶. جست‌وجوی خطاها در فایل لاگ

یکی از مهم‌ترین دستورات این فصل `Select-String` است.

برای پیدا کردن خطاها:

```powershell
Select-String -Path .\logs\run.log `
    -Pattern "ERROR"
```

برای جست‌وجوی چند عبارت:

```powershell
Select-String -Path .\logs\run.log `
    -Pattern "ERROR|WARN|panic|fatal|timeout|failed|refused"
```

این دستور خطوطی را که با یکی از عبارت‌های مشخص‌شده مطابقت دارند پیدا می‌کند.

برای نمایش شماره خط و متن:

```powershell
Select-String -Path .\logs\run.log `
    -Pattern "ERROR|panic|fatal" |
    Select-Object LineNumber, Line
```

### جست‌وجوی بدون حساسیت به حروف بزرگ و کوچک

به‌صورت پیش‌فرض جست‌وجوی `Select-String` نسبت به بزرگی و کوچکی حروف حساس نیست.

برای حساس‌کردن آن:

```powershell
Select-String -Path .\logs\run.log `
    -Pattern "ERROR" `
    -CaseSensitive
```

### جست‌وجوی عبارت دقیق

اگر نمی‌خواهیم عبارت جست‌وجو به‌عنوان Regex تفسیر شود:

```powershell
Select-String -Path .\logs\run.log `
    -SimpleMatch `
    -Pattern "[STT][ERROR]"
```

این روش برای عبارت‌هایی که شامل براکت، پرانتز یا کاراکترهای خاص هستند مفید است.

---

## ۷. مشاهده خطوط قبل و بعد از خطا

گاهی خود خطا اطلاعات کافی ندارد و باید چند خط قبل و بعد آن را بررسی کنیم.

از پارامتر `-Context` استفاده می‌کنیم:

```powershell
Select-String -Path .\logs\run.log `
    -Pattern "ERROR" `
    -Context 3,5
```

در این مثال:

- سه خط قبل از خطا نمایش داده می‌شود.
- پنج خط بعد از خطا نمایش داده می‌شود.

برای مثال ممکن است خروجی چنین مفهومی داشته باشد:

```text
[STT] Audio segment received
[STT] Processing started
[STT] Model loaded
[STT][ERROR] inference failed
[CALL] Transcript processing skipped
[LLM] No user input
```

خطای اصلی احتمالاً در مرحله STT رخ داده است و پیام‌های بعدی پیامد آن هستند.

این تفاوت بسیار مهم است: اولین خطای واقعی را پیدا کنید، نه صرفاً آخرین خطای ثبت‌شده را.

---

## ۸. بررسی چند فایل لاگ به‌صورت هم‌زمان

در پروژه‌های بزرگ، لاگ‌ها ممکن است در چند فایل ذخیره شوند:

```text
logs/
    application.log
    database.log
    worker.log
    network.log
    test.log
```

برای جست‌وجو در همه فایل‌های `.log`:

```powershell
Get-ChildItem .\logs -Filter "*.log" -File |
    Select-String -Pattern "ERROR|panic|timeout|failed"
```

برای محدودکردن جست‌وجو به فایل‌های مشخص:

```powershell
$files = @(
    ".\logs\application.log",
    ".\logs\worker.log",
    ".\logs\database.log"
)

Select-String -Path $files `
    -Pattern "ERROR|WARN|timeout"
```

برای نمایش نام فایل، شماره خط و متن:

```powershell
Get-ChildItem .\logs -Filter "*.log" -File |
    Select-String -Pattern "ERROR|panic" |
    Select-Object Path, LineNumber, Line
```

---

## ۹. شمارش و دسته‌بندی خطاها

گاهی فقط پیدا کردن خطاها کافی نیست. می‌خواهیم بدانیم چه نوع خطایی بیشتر اتفاق افتاده است.

مثال:

```powershell
$errors = Select-String -Path .\logs\run.log `
    -Pattern "ERROR|WARN|timeout|panic"

"Total matches: $($errors.Count)"
```

برای دسته‌بندی خطوط بر اساس نوع پیام:

```powershell
$errors |
    Group-Object {
        if ($_.Line -match "ERROR") {
            "ERROR"
        }
        elseif ($_.Line -match "WARN") {
            "WARN"
        }
        elseif ($_.Line -match "timeout") {
            "TIMEOUT"
        }
        elseif ($_.Line -match "panic") {
            "PANIC"
        }
        else {
            "OTHER"
        }
    } |
    Select-Object Name, Count
```

این خروجی به ما کمک می‌کند بفهمیم چه دسته‌ای از مشکلات بیشتر تکرار شده است.

توجه: این دسته‌بندی یک قانون ساده و نمونه آموزشی است. اگر یک خط هم‌زمان چند عبارت داشته باشد، فقط اولین شرطی که برقرار شود برای آن انتخاب خواهد شد.

---

## ۱۰. استخراج اطلاعات ساختاریافته از لاگ‌ها

اگر قالب لاگ‌ها منظم باشد، می‌توانیم اطلاعاتی مانند زمان، سطح لاگ و نام بخش تولیدکننده پیام را استخراج کنیم.

فرض کنید خطوطی شبیه این داریم:

```text
2026-12-28 10:30:15 [ERROR] [STT] inference failed
2026-12-28 10:30:18 [WARN] [RTP] packet delay detected
2026-12-28 10:30:20 [INFO] [LLM] response generated
```

با Regex:

```powershell
$logLines = Get-Content .\logs\run.log

$records = foreach ($line in $logLines) {
    if ($line -match '^(?<Time>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) \[(?<Level>\w+)\] \[(?<Component>[^\]]+)\] (?<Message>.*)$') {

        [PSCustomObject]@{
            Time      = $matches.Time
            Level     = $matches.Level
            Component = $matches.Component
            Message   = $matches.Message
        }
    }
}

$records |
    Format-Table -AutoSize -Wrap
```

در این مثال:

- `Time`: زمان رویداد
- `Level`: سطح پیام
- `Component`: نام بخش برنامه
- `Message`: متن پیام

حالا می‌توانیم فقط خطاهای STT را پیدا کنیم:

```powershell
$records |
    Where-Object {
        $_.Level -eq "ERROR" -and
        $_.Component -eq "STT"
    }
```

یا تعداد پیام‌های هر بخش را بشماریم:

```powershell
$records |
    Group-Object Component |
    Select-Object Name, Count
```

**نکته:** Regex بالا فقط برای قالب نمونه نوشته شده است. اگر فرمت واقعی لاگ متفاوت باشد، باید الگو را مطابق همان فرمت تغییر دهیم.

---

## ۱۱. مرتب‌سازی رویدادها بر اساس زمان

اگر زمان لاگ‌ها به شکل استاندارد و یکسان ثبت شده باشد، مرتب‌سازی رشته‌ها در بسیاری از موارد نتیجه درستی می‌دهد.

اما برای تحلیل دقیق‌تر، بهتر است زمان را به DateTime تبدیل کنیم.

```powershell
$records = foreach ($line in Get-Content .\logs\run.log) {
    if ($line -match '^(?<Time>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}) \[(?<Level>\w+)\] (?<Message>.*)$') {

        [PSCustomObject]@{
            Time = [datetime]::ParseExact(
                $matches.Time,
                "yyyy-MM-dd HH:mm:ss",
                [Globalization.CultureInfo]::InvariantCulture
            )
            Level   = $matches.Level
            Message = $matches.Message
        }
    }
}

$records |
    Sort-Object Time |
    Format-Table -AutoSize -Wrap
```

اگر لاگ‌ها از چند منطقه زمانی یا چند سیستم مختلف جمع‌آوری شده باشند، باید منطقه زمانی را نیز در نظر بگیریم. صرفاً مرتب‌سازی زمان محلی چند ماشین ممکن است ترتیب واقعی رویدادها را نشان ندهد.

---

## ۱۲. مقایسه دو فایل لاگ

گاهی می‌خواهیم بدانیم بعد از تغییر کد، چه چیزی در لاگ‌ها تغییر کرده است.

برای مقایسه دو فایل:

```powershell
Compare-Object `
    (Get-Content .\logs\before.log) `
    (Get-Content .\logs\after.log)
```

در خروجی، `SideIndicator` مشخص می‌کند هر خط متعلق به کدام فایل است:

- `<=`: فقط در ورودی اول
- `=>`: فقط در ورودی دوم

برای مقایسه هش فایل‌ها:

```powershell
Get-FileHash .\logs\before.log -Algorithm SHA256

Get-FileHash .\logs\after.log -Algorithm SHA256
```

اگر هش دو فایل یکسان باشد، محتوای باینری آن‌ها یکسان است.

اگر هش متفاوت باشد، فایل‌ها متفاوت‌اند؛ اما این موضوع به‌تنهایی نشان نمی‌دهد چه خطوطی تغییر کرده‌اند.

برای مقایسه محتوایی از `Compare-Object` استفاده کنید.

---

## ۱۳. ذخیره کل نشست ترمینال با Start-Transcript

گاهی هنگام عیب‌یابی، چندین دستور اجرا می‌کنیم و می‌خواهیم تمام دستورات و خروجی‌های قابل ثبت در نشست ذخیره شوند.

از Transcript استفاده می‌کنیم:

```powershell
Start-Transcript -Path .\logs\debug-session.log
```

حالا دستورات خود را اجرا می‌کنیم:

```powershell
go version

go env

go test ./...

Get-Process
```

در پایان:

```powershell
Stop-Transcript
```

Transcript برای ثبت روند کار مفید است؛ اما جایگزین لاگ داخلی برنامه نیست.

تفاوت این دو:

| ابزار | کاربرد |
|---|---|
| فایل لاگ برنامه | ثبت رویدادهای داخلی برنامه |
| `Tee-Object` | نمایش و ذخیره خروجی یک فرمان |
| `Start-Transcript` | ثبت فعالیت قابل ضبط نشست PowerShell |

قبل از اشتراک‌گذاری Transcript، آن را بررسی کنید؛ ممکن است دستورات، مسیرها، نام کاربری یا اطلاعات حساس در آن ثبت شده باشند.

---

## ۱۴. روش مرحله‌ای عیب‌یابی

یک روش مناسب برای عیب‌یابی این است که به‌جای جست‌وجوی تصادفی در تمام فایل‌ها، مراحل مشخصی داشته باشیم.

### مرحله اول: بازتولید مشکل

مشکل را دوباره ایجاد کنید و زمان شروع آن را یادداشت کنید.

### مرحله دوم: انتخاب لاگ مرتبط

مشخص کنید کدام بخش مسئول ثبت اطلاعات است:

- Application
- Worker
- Database
- Network
- Native Library

### مرحله سوم: محدودکردن بازه زمانی

به‌جای بررسی میلیون‌ها خط، فقط بازه نزدیک به زمان وقوع مشکل را بررسی کنید.

### مرحله چهارم: پیدا کردن اولین خطای واقعی

به دنبال اولین خطای مؤثر باشید، نه آخرین پیام خطا.

### مرحله پنجم: دنبال‌کردن ارتباط رویدادها

در سیستم‌های چندبخشی، شناسه‌های مشترک بسیار ارزشمند هستند:

- RequestID
- CallID
- WorkerID
- SessionID
- TraceID

برای مثال اگر یک درخواست با RequestID مشخص وارد API شده، همان شناسه را در لاگ Worker و Database جست‌وجو کنید.

### مرحله ششم: بررسی وضعیت سیستم

اگر مشکل مربوط به ارتباط است، وضعیت پردازش‌ها، سرویس‌ها و پورت‌ها را نیز بررسی کنید.

برای مثال:

```powershell
Get-NetTCPConnection -State Listen
```

یا:

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, Id, CPU
```

این مرحله کمک می‌کند تشخیص دهیم مشکل فقط در کد است یا به منابع و وضعیت سیستم نیز ارتباط دارد.

---

## ۱۵. مطالعه موردی: عیب‌یابی NeuroCallAi

در پروژه‌های صوتی مانند NeuroCallAi، یک درخواست یا تماس ممکن است از چندین مرحله عبور کند:

```text
SIP
 ↓
RTP Receive
 ↓
Audio Processing
 ↓
VAD
 ↓
Audio Segmenter
 ↓
STT
 ↓
Transcript
 ↓
LLM
 ↓
TTS
 ↓
RTP Send
```

اگر کاربر صحبت کند اما پاسخی دریافت نکند، نباید فوراً فرض کنیم مشکل از TTS است.

باید مرحله‌به‌مرحله بررسی کنیم.

### پیدا کردن آخرین اجرای برنامه

```powershell
$log = Get-ChildItem .\logs\run-*.log |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1

$log.FullName
```

### مشاهده رویدادهای صوتی

```powershell
Select-String -Path $log.FullName `
    -Pattern '\[RTP\]|\[VAD\]|\[STT\]|\[LLM\]|\[TTS\]' |
    Select-Object -Last 100
```

### بررسی رویدادهای مهم مکالمه

```powershell
Select-String -Path $log.FullName `
    -Pattern 'INVITE|ACK|BYE|TRANSCRIPT|BARGE-IN|INTERRUPTED|timeout' `
    -Context 2,2
```

### بررسی خطاهای SIP

```powershell
Select-String -Path $log.FullName `
    -Pattern '\[SIP\].*ERROR|READLOOP.*ERROR|HANDLE.*ERROR' `
    -Context 3,3
```

### بررسی Transcriptهای STT

```powershell
$transcripts = Select-String `
    -Path $log.FullName `
    -Pattern '\[STT\]\[TRANSCRIPT\]'

"Total transcripts: $($transcripts.Count)"

$transcripts |
    Select-Object -Last 20
```

اگر تعداد Transcriptها صفر باشد، باید مراحل قبل از STT بررسی شوند.

اگر Transcript وجود دارد اما پاسخ LLM ثبت نشده است، باید ارتباط بین Transcript و Conversation/LLM بررسی شود.

اگر TTS تولید شده اما RTP ارسال نشده است، باید مرحله انتقال صوت را بررسی کنیم.

این روش باعث می‌شود به‌جای تغییر تصادفی چند بخش، محدوده مشکل را دقیق‌تر مشخص کنیم.

---

## ۱۶. مطالعه موردی: عیب‌یابی GoStorage

در یک سیستم ذخیره‌سازی توزیع‌شده، ممکن است چند سرویس با یکدیگر ارتباط داشته باشند:

```text
Client
  ↓
Web API
  ↓
Coordinator
  ↓
Storage Node
```

اگر آپلود شکست بخورد، باید بررسی کنیم درخواست تا کدام مرحله پیش رفته است.

### بررسی لاگ‌های اخیر

```powershell
Get-ChildItem .\logs -Filter "*.log" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 10 Name, Length, LastWriteTime
```

### جست‌وجوی خطاهای مرتبط با آپلود

```powershell
Get-ChildItem .\logs -Filter "*.log" -File |
    Select-String -Pattern 'upload|commit|reservation|checksum|timeout|ERROR|failed'
```

### بررسی Health API

```powershell
Invoke-RestMethod `
    -Uri "http://127.0.0.1:18080/health" `
    -Method Get
```

### بررسی پورت‌های سرویس‌ها

```powershell
$ports = @(18080, 19000, 19001)

foreach ($port in $ports) {
    Write-Host "`n===== PORT $port ====="

    Get-NetTCPConnection `
        -LocalPort $port `
        -State Listen `
        -ErrorAction SilentlyContinue |
        Select-Object LocalAddress, LocalPort, OwningProcess
}
```

اگر Web API فعال باشد، اما Coordinator یا Storage Node پاسخ ندهد، مشکل باید در ارتباط بین سرویس‌ها بررسی شود.

همچنین اگر درخواست به Storage Node رسیده باشد ولی Commit شکست بخورد، باید ترتیب عملیات و وضعیت Reservation را در لاگ‌ها دنبال کنیم.

---

## ۱۷. مطالعه موردی: عیب‌یابی PostgreSQL

در پروژه‌هایی که از PostgreSQL استفاده می‌کنند، ممکن است مشکل در اتصال، اجرای Migration، تراکنش یا Provisioning باشد.

ابتدا لاگ‌ها را جست‌وجو می‌کنیم:

```powershell
Select-String -Path .\logs\*.log `
    -Pattern 'postgres|database|connection|migration|transaction|rollback|ERROR|timeout'
```

برای مشاهده آخرین پیام‌های مرتبط:

```powershell
Select-String -Path .\logs\*.log `
    -Pattern 'postgres|migration|rollback|ERROR' |
    Select-Object -Last 80
```

اگر تست Integration شکست خورده باشد، فقط به خط `FAIL` اکتفا نکنید.

باید پیام خطای اولیه و Context اطراف آن را پیدا کنید.

برای تست‌های Go:

```powershell
go test ./... -count=1 -v *> .\logs\postgres-test.log

$testExitCode = $LASTEXITCODE

"Test Exit Code: $testExitCode"
```

سپس:

```powershell
Select-String -Path .\logs\postgres-test.log `
    -Pattern 'FAIL|ERROR|panic|timeout|rollback|connection refused' `
    -Context 3,5
```

در تست‌های بازیابی یا Recovery، ترتیب رویدادها اهمیت زیادی دارد. باید بررسی کنیم که سیستم بعد از شکست عملیات، منابع و وضعیت داده‌ها را درست بازیابی کرده است یا نه.

---

## ۱۸. ساخت گزارش خلاصه از لاگ‌ها

می‌توانیم یک اسکریپت ساده بنویسیم که فایل لاگ را بخواند و تعداد رخدادهای مهم را گزارش کند.

```powershell
param(
    [string]$LogPath = ".\logs\run.log"
)

if (-not (Test-Path $LogPath)) {
    throw "Log file not found: $LogPath"
}

$lines = Get-Content $LogPath

$summary = [PSCustomObject]@{
    TotalLines = $lines.Count

    Errors = @(
        $lines | Where-Object {
            $_ -match '\bERROR\b'
        }
    ).Count

    Warnings = @(
        $lines | Where-Object {
            $_ -match '\bWARN(ING)?\b'
        }
    ).Count

    Panics = @(
        $lines | Where-Object {
            $_ -match 'panic:'
        }
    ).Count

    Timeouts = @(
        $lines | Where-Object {
            $_ -match 'timeout'
        }
    ).Count

    Failed = @(
        $lines | Where-Object {
            $_ -match 'failed|failure'
        }
    ).Count
}

$summary | Format-List
```

اجرا:

```powershell
.\Analyze-Log.ps1 -LogPath .\logs\run.log
```

این اسکریپت یک گزارش اولیه تولید می‌کند و برای شروع بررسی مناسب است.

در فایل‌های بسیار بزرگ، `Get-Content` ممکن است حافظه زیادی مصرف کند. در آن شرایط بهتر است فایل را به‌صورت جریانی و خط‌به‌خط پردازش کنیم.

---

## ۱۹. نکات مهم در لاگ‌گیری حرفه‌ای

### ۱۹.۱. فقط دنبال ERROR نگردید

گاهی برنامه خطای واضحی ثبت نمی‌کند، اما یک رویداد غیرعادی مانند قطع Worker یا خالی‌بودن Transcript مسیر مشکل را مشخص می‌کند.

### ۱۹.۲. اولین خطای واقعی را پیدا کنید

خطاهای بعدی ممکن است فقط نتیجه خطای اولیه باشند.

### ۱۹.۳. Encoding را بررسی کنید

اگر متن فارسی در فایل لاگ به‌درستی نمایش داده نمی‌شود:

```powershell
chcp 65001

[Console]::InputEncoding =
    [System.Text.UTF8Encoding]::new($false)

[Console]::OutputEncoding =
    [System.Text.UTF8Encoding]::new($false)

$OutputEncoding =
    [System.Text.UTF8Encoding]::new($false)
```

برای خواندن فایل UTF-8:

```powershell
Get-Content .\logs\run.log -Encoding UTF8
```

### ۱۹.۴. مراقب فایل‌های لاگ بسیار بزرگ باشید

قبل از خواندن یک فایل حجیم، اندازه آن را بررسی کنید:

```powershell
Get-Item .\logs\run.log |
    Select-Object Name, Length, LastWriteTime
```

برای بررسی اولیه از `-Tail` استفاده کنید:

```powershell
Get-Content .\logs\run.log -Tail 100
```

### ۱۹.۵. به Log Rotation توجه کنید

در برنامه‌های طولانی‌مدت، نباید اجازه دهیم فایل لاگ بدون محدودیت رشد کند.

بهتر است لاگ‌ها بر اساس حجم یا زمان تقسیم شوند و فایل‌های قدیمی طبق سیاست نگهداری مشخص آرشیو یا حذف شوند.

### ۱۹.۶. اطلاعات حساس را در لاگ قرار ندهید

موارد زیر نباید بدون محافظت در لاگ ثبت شوند:

- Password
- JWT و Refresh Token
- API Key
- اطلاعات احراز هویت
- داده‌های شخصی و محرمانه کاربران
- محتوای حساس تماس‌ها یا فایل‌های صوتی

لاگ باید برای عیب‌یابی مفید باشد، نه اینکه به منبع افشای اطلاعات تبدیل شود.

---

## ۲۰. تمرین عملی فصل هشتم

فرض کنید فایل زیر را داریم:

```text
logs/
    application.log
```

هدف این است که:

1. تعداد کل خطوط را پیدا کنیم.
2. تمام خطاهای ERROR را استخراج کنیم.
3. سه خط قبل و پنج خط بعد هر خطا را ببینیم.
4. تعداد WARNها را محاسبه کنیم.
5. تمام پیام‌های مربوط به STT را پیدا کنیم.
6. فایل لاگ را هنگام اجرای برنامه به‌صورت زنده دنبال کنیم.
7. کد خروج آخرین تست Go را ذخیره کنیم.

دستورهای موردنیاز:

```powershell
$log = ".\logs\application.log"

$lines = Get-Content $log

"Total Lines: $($lines.Count)"

$errors = Select-String -Path $log `
    -Pattern '\bERROR\b'

"Total Errors: $($errors.Count)"

Select-String -Path $log `
    -Pattern '\bERROR\b' `
    -Context 3,5

$warnings = Select-String -Path $log `
    -Pattern '\bWARN(ING)?\b'

"Total Warnings: $($warnings.Count)"

Select-String -Path $log `
    -Pattern '\[STT\]'

Get-Content $log -Tail 50 -Wait
```

برای تست Go:

```powershell
go test ./... -count=1

$testExitCode = $LASTEXITCODE

"Test Exit Code: $testExitCode"
```

---

## جمع‌بندی فصل هشتم

در این فصل یاد گرفتیم چطور با PowerShell:

- خروجی برنامه‌ها را ذخیره کنیم.
- فایل لاگ مستقل برای هر اجرا بسازیم.
- Exit Code را بررسی کنیم.
- تغییرات فایل لاگ را به‌صورت زنده مشاهده کنیم.
- خطاها را با `Select-String` پیدا کنیم.
- Context اطراف خطا را بررسی کنیم.
- چند فایل لاگ را هم‌زمان جست‌وجو کنیم.
- رخدادها را دسته‌بندی و شمارش کنیم.
- اطلاعات ساختاریافته از لاگ استخراج کنیم.
- دو فایل لاگ را مقایسه کنیم.
- نشست PowerShell را با Transcript ثبت کنیم.
- برای عیب‌یابی پروژه‌های Go، صوتی، ذخیره‌سازی و پایگاه داده رویکرد مرحله‌ای داشته باشیم.

**اصل مهم:** در عیب‌یابی حرفه‌ای، هدف فقط پیدا کردن پیام خطا نیست؛ هدف بازسازی مسیر وقوع مشکل و شناسایی علت اصلی آن است.

در فصل بعد سراغ مدیریت PostgreSQL و سرویس‌های محلی ویندوز می‌رویم و یاد می‌گیریم چطور با PowerShell وضعیت سرویس‌های پایگاه داده، اتصال‌ها و عملیات مدیریتی را بررسی کنیم.




### هشدار مهم: تفاوت اجرای Native Commandها با دستورات PowerShell

دستورهایی مانند `Get-Process` و `Get-Content` دستورات داخلی PowerShell هستند؛ اما برنامه‌هایی مانند `go.exe`، `git.exe`، `python.exe` و فایل‌های اجرایی ساخته‌شده با Go، برنامه‌های Native محسوب می‌شوند.

نحوه انتقال خروجی این دو گروه به Pipeline و فایل ممکن است متفاوت باشد. این تفاوت به‌خصوص بین Windows PowerShell 5.1 و PowerShell 7 اهمیت دارد.

**قبل از استفاده از یک روش لاگ‌گیری، آن را با نسخه PowerShell و برنامه Native موردنظر آزمایش کنید.**

برای نمونه:

```powershell
go test ./... *> .\logs\test.log

$exitCode = $LASTEXITCODE

"Exit Code: $exitCode"
```

در این مثال، بلافاصله پس از اجرای برنامه، کد خروج ذخیره می‌شود تا با اجرای فرمان‌های بعدی از بین نرود.

اگر از Pipeline استفاده می‌کنید:

```powershell
go run . 2>&1 |
    Tee-Object -FilePath .\logs\run.log
```

به این نکات توجه کنید:

1. `2>&1` جریان خطا را به جریان خروجی متصل می‌کند؛ اما نحوه نمایش و انتقال خروجی Native در نسخه‌های مختلف PowerShell می‌تواند متفاوت باشد.
2. `Tee-Object` خروجی را هم نمایش می‌دهد و هم در فایل ذخیره می‌کند؛ بااین‌حال نباید فرض کنید تمام برنامه‌های Native در همه نسخه‌ها دقیقاً یک رفتار دارند.
3. اگر کد خروج برنامه مهم است، آن را بلافاصله پس از اجرای فرمان ذخیره کنید.
4. هدایت خروجی به فایل ممکن است نحوه نمایش زنده پیام‌ها را تغییر دهد؛ بنابراین برای بررسی رفتار برنامه در زمان اجرا، این موضوع را نیز آزمایش کنید.

برای بررسی نسخه PowerShell:

```powershell
$PSVersionTable.PSVersion
```

**قاعده حرفه‌ای:** کد خروج، خروجی استاندارد و خروجی خطای برنامه را سه موضوع جداگانه در نظر بگیرید. ثبت‌شدن پیام خطا لزوماً به معنی غیرصفر بودن Exit Code نیست و برعکس.




# فصل نهم: مدیریت PostgreSQL و سرویس‌های محلی ویندوز

## مقدمه

در پروژه‌های Go معمولاً به سرویس‌های جانبی نیاز داریم؛ برای مثال:

- PostgreSQL برای ذخیره اطلاعات رابطه‌ای
- MongoDB برای داده‌های سندمحور
- Redis برای Cache و مدیریت Session
- Minigo یا سرویس ذخیره‌سازی برای فایل‌ها

در محیط توسعه ویندوز، ممکن است این سرویس‌ها مستقیماً روی سیستم نصب شده باشند و به‌صورت Windows Service اجرا شوند.

PowerShell به ما کمک می‌کند:

- سرویس‌های نصب‌شده را پیدا کنیم.
- وضعیت اجرای آن‌ها را بررسی کنیم.
- سرویس را شروع یا متوقف کنیم.
- پورت‌های مورد استفاده را بررسی کنیم.
- اتصال TCP به پایگاه داده را آزمایش کنیم.
- ابزارهای مدیریتی مانند `psql` را اجرا کنیم.
- تست‌های Integration را اجرا و نتیجه آن‌ها را تحلیل کنیم.

---

## ۱. پیدا کردن سرویس‌های نصب‌شده

برای مشاهده سرویس‌های ویندوز:

```powershell
Get-Service
```

به‌دلیل تعداد زیاد سرویس‌ها، بهتر است جست‌وجو را محدود کنیم.

برای PostgreSQL:

```powershell
Get-Service *postgres*
```

برای MongoDB:

```powershell
Get-Service *mongo*
```

برای Redis یا Memurai:

```powershell
Get-Service *redis*
Get-Service *memurai*
```

برای مشاهده نام و وضعیت سرویس‌ها:

```powershell
Get-Service *postgres* |
    Select-Object Name, DisplayName, Status
```

نمونه خروجی:

```text
Name               DisplayName                 Status
----               -----------                 ------
postgresql-x64-19  postgresql-x64-19            Running
```

توجه کنید که نام واقعی سرویس ممکن است با نسخه PostgreSQL یا روش نصب متفاوت باشد.

---

## ۲. بررسی وضعیت سرویس

برای بررسی وضعیت یک سرویس مشخص:

```powershell
Get-Service -Name "postgresql-x64-19"
```

برای دریافت فقط وضعیت:

```powershell
(Get-Service -Name "postgresql-x64-19").Status
```

وضعیت‌های رایج:

| وضعیت | مفهوم |
|---|---|
| Running | سرویس در حال اجرا است |
| Stopped | سرویس متوقف است |
| StartPending | در حال شروع است |
| StopPending | در حال توقف است |
| Paused | متوقف موقت شده است |

اگر نام دقیق سرویس را نمی‌دانیم:

```powershell
Get-Service |
    Where-Object {
        $_.DisplayName -match "PostgreSQL"
    }
```

---

## ۳. شروع، توقف و راه‌اندازی مجدد سرویس

برای شروع PostgreSQL:

```powershell
Start-Service -Name "postgresql-x64-19"
```

برای توقف:

```powershell
Stop-Service -Name "postgresql-x64-19"
```

برای راه‌اندازی مجدد:

```powershell
Restart-Service -Name "postgresql-x64-19"
```

برای بررسی وضعیت پس از اجرا:

```powershell
Get-Service -Name "postgresql-x64-19"
```

**هشدار:** توقف یا Restart سرویس پایگاه داده می‌تواند اتصال برنامه‌ها را قطع کند و تراکنش‌های در حال اجرا را تحت تأثیر قرار دهد. قبل از این عملیات مطمئن شوید که برنامه یا تست مهمی در حال استفاده از پایگاه داده نیست.

همچنین ممکن است برای مدیریت سرویس به PowerShell با دسترسی Administrator نیاز داشته باشید.

### بررسی قبل از شروع یا توقف

```powershell
$serviceName = "postgresql-x64-19"

$service = Get-Service -Name $serviceName -ErrorAction Stop

$service |
    Select-Object Name, Status

if ($service.Status -eq "Stopped") {
    Start-Service -Name $serviceName
}

Get-Service -Name $serviceName
```

این اسکریپت فقط در صورت متوقف‌بودن سرویس، آن را شروع می‌کند.

---

## ۴. پیدا کردن سرویس و پردازش مرتبط با یک پورت

گاهی نمی‌دانیم کدام برنامه از پورت PostgreSQL استفاده می‌کند.

برای مشاهده اتصال‌های در حال Listen:

```powershell
Get-NetTCPConnection -State Listen
```

برای بررسی پورت 5432:

```powershell
Get-NetTCPConnection -LocalPort 5432 -State Listen
```

برای نمایش PID پردازش:

```powershell
Get-NetTCPConnection -LocalPort 5432 -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

حالا PID را به نام پردازش تبدیل می‌کنیم:

```powershell
$connection = Get-NetTCPConnection `
    -LocalPort 5432 `
    -State Listen

$connection |
    ForEach-Object {
        Get-Process -Id $_.OwningProcess |
            Select-Object ProcessName, Id, Path
    }
```

اگر پردازش PostgreSQL باشد، معمولاً نام آن `postgres` است.

### بررسی ارتباط پورت با سرویس ویندوز

```powershell
$process = Get-Process postgres -ErrorAction SilentlyContinue

$process |
    Select-Object ProcessName, Id, Path
```

در صورت وجود چند پردازش PostgreSQL، باید PIDها و اطلاعات سرویس را دقیق‌تر بررسی کنید.

---

## ۵. آزمایش اتصال به پورت PostgreSQL

فعال‌بودن سرویس الزاماً به معنی قابل‌دسترسی‌بودن پایگاه داده نیست.

برای آزمایش اتصال TCP:

```powershell
Test-NetConnection 127.0.0.1 -Port 5432
```

خروجی مهم:

```text
ComputerName     : 127.0.0.1
RemotePort       : 5432
TcpTestSucceeded : True
```

اگر مقدار `TcpTestSucceeded` برابر `True` باشد، اتصال TCP برقرار شده است.

اما این آزمایش موارد زیر را تأیید نمی‌کند:

- صحت نام کاربری
- صحت رمز عبور
- وجود دیتابیس
- دسترسی کاربر به دیتابیس
- آماده‌بودن PostgreSQL برای اجرای Query

برای همین باید از ابزارهای خود PostgreSQL نیز استفاده کنیم.

---

## ۶. پیدا کردن ابزارهای PostgreSQL

مهم‌ترین ابزارهای خط فرمان PostgreSQL عبارت‌اند از:

| ابزار | کاربرد |
|---|---|
| `psql` | اتصال و اجرای SQL |
| `pg_isready` | بررسی آماده‌بودن سرور |
| `pg_dump` | تهیه نسخه پشتیبان |
| `pg_restore` | بازیابی نسخه پشتیبان |
| `createdb` | ساخت دیتابیس |
| `dropdb` | حذف دیتابیس |

برای بررسی در دسترس بودن `psql`:

```powershell
Get-Command psql -ErrorAction SilentlyContinue
```

یا:

```powershell
where.exe psql
```

برای بررسی نسخه:

```powershell
psql --version
```

اگر دستور پیدا نشد، احتمالاً مسیر پوشه `bin` مربوط به PostgreSQL در PATH ویندوز قرار ندارد.

برای بررسی مسیرهای نصب:

```powershell
Get-ChildItem "C:\Program Files\PostgreSQL" `
    -Directory `
    -ErrorAction SilentlyContinue
```

فرض کنیم PostgreSQL در مسیر زیر نصب شده باشد:

```text
C:\Program Files\PostgreSQL\19\bin
```

می‌توانیم ابزار را با مسیر کامل اجرا کنیم:

```powershell
& "C:\Program Files\PostgreSQL\19\bin\psql.exe" --version
```

علامت `&` در PowerShell برای اجرای مسیر یک برنامه یا Command به‌صورت مستقیم استفاده می‌شود.

---

## ۷. بررسی آماده‌بودن PostgreSQL با pg_isready

ابزار `pg_isready` برای بررسی وضعیت پاسخ‌گویی PostgreSQL طراحی شده است.

مثال:

```powershell
pg_isready -h 127.0.0.1 -p 5432
```

نمونه خروجی:

```text
127.0.0.1:5432 - accepting connections
```

این پیام نشان می‌دهد سرور آماده پذیرش اتصال است.

برای بررسی نتیجه برنامه‌ای:

```powershell
pg_isready -h 127.0.0.1 -p 5432

$exitCode = $LASTEXITCODE

"Exit Code: $exitCode"
```

کد خروج معمولاً به این صورت تفسیر می‌شود:

| کد | مفهوم |
|---|---|
| 0 | سرور اتصال را می‌پذیرد |
| 1 | سرور پاسخ می‌دهد، اما اتصال را نمی‌پذیرد |
| 2 | پاسخی از سرور دریافت نشده است |
| 3 | تلاش برای بررسی معتبر نبوده است |

`pg_isready` جایگزین احراز هویت نیست؛ ممکن است سرور آماده باشد اما اطلاعات اتصال برنامه اشتباه باشد.

---

## ۸. اتصال به PostgreSQL با psql

برای اتصال به دیتابیس:

```powershell
psql -h 127.0.0.1 -p 5432 -U postgres -d postgres
```

پارامترها:

- `-h`: آدرس سرور
- `-p`: شماره پورت
- `-U`: نام کاربر
- `-d`: نام دیتابیس

برای اتصال به دیتابیس پروژه:

```powershell
psql -h 127.0.0.1 -p 5432 `
    -U go_mongo_vue_app `
    -d go_mongo_vue
```

پس از اتصال، محیط تعاملی PostgreSQL باز می‌شود.

برای خروج:

```text
\q
```

### مشاهده دیتابیس‌ها

داخل محیط `psql`:

```sql
\l
```

### مشاهده جدول‌ها

```sql
\dt
```

### مشاهده Schemaها

```sql
\dn
```

### مشاهده ساختار یک جدول

```sql
\d categories
```

### مشاهده کاربران

```sql
\du
```

این دستورات با بک‌اسلش، دستورات داخلی محیط `psql` هستند و SQL استاندارد محسوب نمی‌شوند.

---

## ۹. اجرای Query از داخل PowerShell

برای اجرای یک Query بدون ورود به محیط تعاملی:

```powershell
psql -h 127.0.0.1 `
    -p 5432 `
    -U postgres `
    -d postgres `
    -c "SELECT version();"
```

برای مشاهده دیتابیس‌های موجود:

```powershell
psql -h 127.0.0.1 `
    -p 5432 `
    -U postgres `
    -d postgres `
    -c "\l"
```

برای بررسی تعداد جدول‌های یک Schema:

```powershell
psql -h 127.0.0.1 `
    -p 5432 `
    -U postgres `
    -d go_mongo_vue `
    -c "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = 'app';"
```

این روش برای ساخت اسکریپت‌های بررسی وضعیت دیتابیس بسیار مفید است.

---

## ۱۰. مدیریت متغیرهای محیطی اتصال

در پروژه‌های Go، اطلاعات اتصال معمولاً در متغیرهای محیطی نگهداری می‌شوند.

برای مثال:

```text
DATABASE_URL=postgres://user:password@127.0.0.1:5432/database
```

برای مشاهده وجود متغیر:

```powershell
Test-Path Env:DATABASE_URL
```

برای بررسی مقدار آن:

```powershell
$env:DATABASE_URL
```

**هشدار امنیتی:** مقدار کامل Connection String ممکن است شامل رمز عبور باشد. آن را در خروجی عمومی، Screenshot، Transcript یا فایل لاگ ثبت نکنید.

برای تنظیم موقت متغیر در نشست جاری:

```powershell
$env:DATABASE_URL = "postgres://user:password@127.0.0.1:5432/database"
```

این متغیر فقط در نشست فعلی PowerShell و فرایندهایی که از آن اجرا می‌شوند در دسترس است.

برای حذف آن از نشست:

```powershell
Remove-Item Env:DATABASE_URL
```

برای اجرای یک فرمان با متغیر محیطی تنظیم‌شده:

```powershell
$env:DATABASE_URL = "postgres://user:password@127.0.0.1:5432/database"

go test ./tests/integration -count=1

$testExitCode = $LASTEXITCODE

Remove-Item Env:DATABASE_URL

"Test Exit Code: $testExitCode"
```

در اسکریپت‌های حساس بهتر است از مدیریت امن‌تر Secretها استفاده شود و رمز عبور به‌صورت متن آشکار در کد ذخیره نشود.

---

## ۱۱. بررسی تنظیمات اتصال در فایل .env

بسیاری از پروژه‌های Go از فایل `.env` استفاده می‌کنند.

برای مشاهده نام متغیرها بدون نمایش مقادیر:

```powershell
Get-Content .\.env |
    Where-Object {
        $_ -match '^\s*[A-Za-z_][A-Za-z0-9_]*\s*='
    } |
    ForEach-Object {
        ($_ -split '=', 2)[0].Trim()
    }
```

برای بررسی وجود یک متغیر مشخص:

```powershell
Select-String -Path .\.env `
    -Pattern '^\s*DATABASE_URL\s*='
```

این دستور مقدار متغیر را هم نمایش می‌دهد؛ بنابراین برای محیط‌های دارای اطلاعات محرمانه بهتر است فقط وجود آن را بررسی کنیم:

```powershell
$envFile = ".\.env"

$hasDatabaseUrl = Select-String `
    -Path $envFile `
    -Pattern '^\s*DATABASE_URL\s*=' `
    -Quiet

if ($hasDatabaseUrl) {
    Write-Host "DATABASE_URL is configured."
}
else {
    Write-Warning "DATABASE_URL is missing."
}
```

نکته مهم: وجود متغیر در فایل `.env` به معنی بارگذاری آن در محیط PowerShell نیست. برنامه Go ممکن است با استفاده از کتابخانه‌ای مانند `godotenv` فایل را بخواند، اما خود PowerShell به‌صورت خودکار این کار را انجام نمی‌دهد.

---

## ۱۲. بررسی سرویس‌های محلی با یک اسکریپت

می‌توانیم یک اسکریپت بسازیم که وضعیت سرویس‌ها و پورت‌های موردنیاز را یک‌جا گزارش کند.

```powershell
$services = @(
    "postgresql-x64-19"
)

$ports = @(
    5432,
    27017,
    6379
)

Write-Host "`n========== SERVICES =========="

foreach ($name in $services) {
    $service = Get-Service `
        -Name $name `
        -ErrorAction SilentlyContinue

    if ($null -eq $service) {
        [PSCustomObject]@{
            Name   = $name
            Status = "Not Found"
        }

        continue
    }

    [PSCustomObject]@{
        Name   = $service.Name
        Status = $service.Status
    }
}

Write-Host "`n========== TCP PORTS =========="

foreach ($port in $ports) {
    $result = Test-NetConnection `
        -ComputerName 127.0.0.1 `
        -Port $port `
        -WarningAction SilentlyContinue

    [PSCustomObject]@{
        Port      = $port
        Available = $result.TcpTestSucceeded
    }
}
```

این اسکریپت دو موضوع را جداگانه بررسی می‌کند:

1. وضعیت سرویس ویندوز
2. قابل‌دسترسی‌بودن پورت TCP

برای مثال ممکن است یک سرویس Running باشد، اما پورت مورد انتظار در دسترس نباشد؛ در این صورت باید تنظیمات Listen و شبکه را نیز بررسی کنیم.

---

## ۱۳. مدیریت Migrationهای PostgreSQL

در پروژه‌های Go، تغییرات ساختار دیتابیس معمولاً از طریق Migration انجام می‌شود.

ابزارهای مختلفی برای این کار وجود دارند؛ مانند:

- Goose
- golang-migrate
- Atlas

در این فصل از Goose به‌عنوان نمونه استفاده می‌کنیم.

برای بررسی نسخه:

```powershell
goose -version
```

برای مشاهده وضعیت Migrationها:

```powershell
goose -dir .\database\migrations postgres "$env:POSTGRES_DSN" status
```

برای اجرای Migrationهای باقی‌مانده:

```powershell
goose -dir .\database\migrations postgres "$env:POSTGRES_DSN" up
```

برای مشاهده وضعیت مجدد:

```powershell
goose -dir .\database\migrations postgres "$env:POSTGRES_DSN" status
```

**هشدار:** اجرای Migration می‌تواند ساختار یا داده‌های دیتابیس را تغییر دهد. قبل از اجرای Migration روی دیتابیس مهم، نسخه پشتیبان تهیه کنید و فایل‌های Migration را بررسی کنید.

همچنین Connection String ممکن است حاوی اطلاعات محرمانه باشد؛ از چاپ آن در ترمینال یا ذخیره آن در لاگ خودداری کنید.

---

## ۱۴. اجرای تست‌های Integration متصل به PostgreSQL

تست‌های Unit معمولاً به سرویس واقعی نیاز ندارند؛ اما تست‌های Integration ممکن است به دیتابیس واقعی متصل شوند.

نمونه:

```powershell
go test ./tests/integration -count=1 -v
```

برای اجرای یک تست مشخص:

```powershell
go test ./tests/integration `
    -run TestProvisioningLeaseRecovery `
    -count=1 `
    -v
```

ذخیره خروجی در فایل:

```powershell
go test ./tests/integration `
    -count=1 `
    -v *> .\logs\integration-test.log

$testExitCode = $LASTEXITCODE

"Integration Test Exit Code: $testExitCode"
```

برای بررسی خطاها:

```powershell
Select-String `
    -Path .\logs\integration-test.log `
    -Pattern 'FAIL|ERROR|panic|connection refused|timeout' `
    -Context 3,5
```

### بررسی تست‌های وابسته به DATABASE_URL

برخی تست‌ها در صورت نبودن متغیر اتصال، به‌جای شکست، Skip می‌شوند.

برای مثال در کد Go:

```go
dsn := os.Getenv("DATABASE_URL")

if dsn == "" {
    t.Skip("DATABASE_URL is not configured")
}
```

بنابراین موفق‌بودن اجرای `go test` لزوماً به معنی اجرای واقعی تست Integration نیست.

خروجی تست را بررسی کنید و مطمئن شوید تست موردنظر واقعاً اجرا شده است، نه اینکه Skip شده باشد.

در تست‌های Integration مربوط به Provisioning، مواردی مانند بازیابی Lease منقضی‌شده، جلوگیری از استفاده از Lease قدیمی و تکمیل موفق Job با Lease معتبر باید به‌صورت مستقل بررسی شوند. <FileCite ref_id="turn0file0" />

---

## ۱۵. بررسی خطاهای رایج PostgreSQL

### خطای Connection Refused

نمونه:

```text
dial tcp 127.0.0.1:5432: connectex:
No connection could be made because the target machine actively refused it.
```

موارد قابل بررسی:

1. آیا سرویس PostgreSQL اجرا شده است؟
2. آیا PostgreSQL روی پورت مورد انتظار Listen می‌کند؟
3. آیا آدرس اتصال صحیح است؟
4. آیا تنظیمات شبکه یا Firewall مانع اتصال شده‌اند؟

دستورهای بررسی:

```powershell
Get-Service *postgres*
```

```powershell
Get-NetTCPConnection -LocalPort 5432 -State Listen
```

```powershell
Test-NetConnection 127.0.0.1 -Port 5432
```

### خطای Authentication Failed

نمونه:

```text
password authentication failed for user
```

موارد قابل بررسی:

- نام کاربری
- رمز عبور
- اطلاعات Connection String
- تنظیمات احراز هویت PostgreSQL

در این وضعیت، باز بودن پورت کافی نیست؛ باید احراز هویت نیز موفق باشد.

### خطای Database Does Not Exist

نمونه:

```text
database "example_db" does not exist
```

نام دیتابیس در Connection String را بررسی کنید و مطمئن شوید دیتابیس موردنظر واقعاً ساخته شده است.

### خطای Relation Does Not Exist

نمونه:

```text
relation "categories" does not exist
```

ممکن است:

- Migration اجرا نشده باشد.
- جدول در Schema دیگری قرار داشته باشد.
- نام جدول اشتباه باشد.
- برنامه به دیتابیس دیگری متصل شده باشد.

برای بررسی جدول‌ها:

```powershell
psql -h 127.0.0.1 -p 5432 `
    -U postgres `
    -d go_mongo_vue `
    -c "\dt *.*"
```

---

## ۱۶. ساخت اسکریپت انتظار برای آماده‌شدن PostgreSQL

گاهی برنامه Go قبل از آماده‌شدن PostgreSQL اجرا می‌شود.

می‌توانیم اسکریپتی بنویسیم که تا آماده‌شدن دیتابیس منتظر بماند.

```powershell
param(
    [string]$HostName = "127.0.0.1",
    [int]$Port = 5432,
    [int]$TimeoutSeconds = 30
)

$deadline = (Get-Date).AddSeconds($TimeoutSeconds)

do {
    $result = Test-NetConnection `
        -ComputerName $HostName `
        -Port $Port `
        -WarningAction SilentlyContinue

    if ($result.TcpTestSucceeded) {
        Write-Host "TCP port is available."
        exit 0
    }

    Start-Sleep -Seconds 1

} while ((Get-Date) -lt $deadline)

Write-Error "PostgreSQL port did not become available."
exit 1
```

اجرا:

```powershell
.\Wait-ForPostgres.ps1 `
    -HostName "127.0.0.1" `
    -Port 5432 `
    -TimeoutSeconds 30
```

توجه کنید این اسکریپت فقط اتصال TCP را بررسی می‌کند. اگر نیاز داریم مطمئن شویم PostgreSQL واقعاً آماده پذیرش اتصال است، بهتر است از `pg_isready` استفاده کنیم.

---

## ۱۷. نکات امنیتی و عملیاتی

هنگام مدیریت سرویس‌های پایگاه داده به نکات زیر توجه کنید:

1. قبل از Stop یا Restart کردن سرویس، برنامه‌های متصل به آن را بررسی کنید.
2. رمز عبور را مستقیماً داخل اسکریپت ذخیره نکنید.
3. فایل `.env` را در Git Commit نکنید.
4. قبل از اجرای Migration روی دیتابیس مهم، Backup بگیرید.
5. برای تست‌های Integration از دیتابیس آزمایشی جداگانه استفاده کنید.
6. تست‌های پاک‌سازی داده را فقط روی دیتابیس تست اجرا کنید.
7. هنگام اجرای دستورات حذف دیتابیس یا جدول، نام مقصد را چند بار بررسی کنید.
8. برای مدیریت سرویس‌ها از دسترسی Administrator فقط در مواقع ضروری استفاده کنید.

دستورات زیر مخرب هستند و نباید بدون بررسی اجرا شوند:

```powershell
dropdb example_db
```

```sql
DROP DATABASE example_db;
```

```sql
DROP TABLE categories;
```

حذف دیتابیس یا جدول می‌تواند داده‌ها را به‌طور کامل از بین ببرد. برای آموزش و آزمایش، همیشه از دیتابیس آزمایشی استفاده کنید.

---

## ۱۸. تمرین عملی فصل نهم

فرض کنید PostgreSQL روی ویندوز نصب شده و می‌خواهیم قبل از اجرای پروژه Go، وضعیت آن را بررسی کنیم.

### تمرین اول: بررسی سرویس

```powershell
Get-Service *postgres* |
    Select-Object Name, Status
```

### تمرین دوم: بررسی پورت

```powershell
Test-NetConnection 127.0.0.1 -Port 5432
```

### تمرین سوم: بررسی آمادگی PostgreSQL

```powershell
pg_isready -h 127.0.0.1 -p 5432
```

### تمرین چهارم: اتصال با psql

```powershell
psql -h 127.0.0.1 `
    -p 5432 `
    -U postgres `
    -d postgres
```

### تمرین پنجم: بررسی دیتابیس پروژه

```powershell
psql -h 127.0.0.1 `
    -p 5432 `
    -U go_mongo_vue_app `
    -d go_mongo_vue `
    -c "SELECT current_database(), current_user;"
```

### تمرین ششم: اجرای تست Integration

```powershell
go test ./tests/integration -count=1 -v

$exitCode = $LASTEXITCODE

"Exit Code: $exitCode"
```

---

## جمع‌بندی فصل نهم

در این فصل یاد گرفتیم چطور:

- سرویس‌های ویندوز را پیدا و مدیریت کنیم.
- وضعیت PostgreSQL را بررسی کنیم.
- پردازش مالک یک پورت را پیدا کنیم.
- اتصال TCP را آزمایش کنیم.
- ابزارهای PostgreSQL را پیدا و اجرا کنیم.
- با `psql` به دیتابیس متصل شویم.
- Queryهای SQL را از PowerShell اجرا کنیم.
- متغیرهای محیطی اتصال را مدیریت کنیم.
- وضعیت Migrationها را بررسی کنیم.
- تست‌های Integration را اجرا و تحلیل کنیم.
- مشکلات رایج اتصال به PostgreSQL را عیب‌یابی کنیم.

**اصل مهم:** Running بودن سرویس، باز بودن پورت، آماده‌بودن PostgreSQL و موفقیت احراز هویت چهار موضوع متفاوت هستند. برای تشخیص دقیق مشکل باید هرکدام را جداگانه بررسی کنیم.

در فصل بعد به سراغ مطالعات موردی می‌رویم و یاد می‌گیریم چطور ابزارهای PowerShell را در پروژه‌های واقعی مانند GoStorage و NeuroCallAi کنار هم به کار ببریم.





# فصل دهم: مطالعات موردی؛ مدیریت GoStorage و NeuroCallAi با PowerShell

## مقدمه

تا اینجا با دستورات پایه PowerShell، مدیریت فایل‌ها، پردازش‌ها، Pipeline، اسکریپت‌نویسی، تست Go، لاگ‌گیری و مدیریت PostgreSQL آشنا شدیم.

حالا می‌خواهیم ببینیم این ابزارها در پروژه‌های واقعی چگونه کنار هم قرار می‌گیرند.

در این فصل دو پروژه را بررسی می‌کنیم:

1. GoStorage؛ یک سیستم ذخیره‌سازی اشیای توزیع‌شده با چند سرویس مستقل.
2. NeuroCallAi؛ یک سامانه پردازش تماس و صوت با وابستگی به کتابخانه‌های Native.

هدف این فصل نوشتن اسکریپت‌هایی است که بتوانند بخشی از کارهای تکراری توسعه‌دهنده را خودکار کنند.

---

# بخش اول: GoStorage

## ۱. معماری و ساختار پروژه

در یک سیستم ذخیره‌سازی توزیع‌شده، معمولاً چند بخش اصلی داریم:

```text
Client
  |
  v
Web API
  |
  v
Coordinator
  |
  v
Storage Node
  |
  v
Local Disk
```

وظایف اصلی:

| بخش | مسئولیت |
|---|---|
| Web API | دریافت درخواست‌های کاربران |
| Coordinator | مدیریت اشیا، انتخاب Node و هماهنگی عملیات |
| Storage Node | ذخیره و بازیابی داده‌ها |
| Local Disk | نگهداری فیزیکی فایل‌ها |

در پروژه GoStorage از PowerShell برای اجرای سرویس‌ها، بررسی Health، کنترل Nodeها، تست API و بررسی فایل‌های ذخیره‌شده استفاده می‌کنیم. <FileCite ref_id="turn1file0" />

در نمونه‌های این فصل، فرض می‌کنیم پروژه در مسیر زیر قرار دارد:

```text
C:\xampp\htdocs\minigo
```

و تنظیمات اجرای فعلی به این صورت است:

| سرویس | آدرس |
|---|---|
| Coordinator | `http://127.0.0.1:19000` |
| Storage Node | `http://127.0.0.1:19001` |
| Web API | `http://127.0.0.1:18080` |

این پورت‌ها مربوط به تنظیمات اجرای فعلی پروژه هستند؛ اگر فایل‌های تنظیمات یا اسکریپت‌ها تغییر کنند، باید مقادیر را نیز هماهنگ کنید.

## ۲. بررسی ساختار پروژه

ابتدا وارد پوشه پروژه می‌شویم:

```powershell
Set-Location C:\xampp\htdocs\minigo
```

برای مشاهده ساختار پوشه‌ها:

```powershell
Get-ChildItem -Directory |
    Select-Object Name
```

برای مشاهده فایل‌های Go:

```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-Object FullName
```

برای مشاهده فایل‌های اسکریپت بدون نمایش فایل‌های `.ps1`:

```powershell
Get-ChildItem -Recurse -File |
    Where-Object {
        $_.Extension -ne ".ps1"
    } |
    Select-Object FullName
```

اگر فقط می‌خواهیم فایل‌های Go و تنظیمات مهم را ببینیم:

```powershell
Get-ChildItem -Recurse -File |
    Where-Object {
        $_.Extension -in @(".go", ".json", ".yaml", ".yml", ".toml")
    } |
    Select-Object FullName
```

## ۳. بررسی وضعیت سرویس‌ها قبل از اجرا

قبل از اجرای پروژه بهتر است بررسی کنیم پورت‌های موردنیاز آزاد هستند یا سرویس‌ها از قبل اجرا شده‌اند.

```powershell
$ports = @(19000, 19001, 18080)

foreach ($port in $ports) {
    $listeners = Get-NetTCPConnection `
        -LocalPort $port `
        -State Listen `
        -ErrorAction SilentlyContinue

    if ($listeners) {
        Write-Host "`nPort $port is occupied:" -ForegroundColor Yellow

        foreach ($listener in $listeners) {
            Get-Process -Id $listener.OwningProcess |
                Select-Object ProcessName, Id, Path
        }
    }
    else {
        Write-Host "Port $port is free." -ForegroundColor Green
    }
}
```

این اسکریپت مشخص می‌کند:

- کدام پورت‌ها در حال استفاده هستند.
- کدام پردازش مالک هر پورت است.
- آیا احتمال تداخل با اجرای جدید وجود دارد.

**نکته:** اشغال بودن پورت الزاماً به معنی وجود مشکل نیست. ممکن است سرویس موردنظر از قبل به‌درستی اجرا شده باشد.

## ۴. ساخت تابع بررسی Health

برای جلوگیری از تکرار کد، یک تابع عمومی می‌سازیم:

```powershell
function Test-HttpEndpoint {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Url,

        [int]$TimeoutSeconds = 3
    )

    try {
        $response = Invoke-RestMethod `
            -Uri $Url `
            -Method Get `
            -TimeoutSec $TimeoutSeconds `
            -ErrorAction Stop

        [PSCustomObject]@{
            URL    = $Url
            Status = "OK"
            Result = $response.status
        }
    }
    catch {
        [PSCustomObject]@{
            URL    = $Url
            Status = "FAILED"
            Result = $_.Exception.Message
        }
    }
}
```

حالا وضعیت Coordinator را بررسی می‌کنیم:

```powershell
Test-HttpEndpoint `
    -Url "http://127.0.0.1:19000/health"
```

و برای Storage Node:

```powershell
Test-HttpEndpoint `
    -Url "http://127.0.0.1:19001/health"
```

برای Web API:

```powershell
Test-HttpEndpoint `
    -Url "http://127.0.0.1:18080/health"
```

مزیت تابع این است که منطق بررسی خطا و Timeout فقط یک‌بار نوشته می‌شود.

## ۵. انتظار برای آماده‌شدن سرویس

ممکن است یک سرویس شروع شده باشد، اما هنوز آماده پاسخ‌گویی نباشد.

تابع زیر تا زمان مشخصی منتظر پاسخ Health می‌ماند:

```powershell
function Wait-HttpEndpoint {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Url,

        [int]$TimeoutSeconds = 30
    )

    $deadline = (Get-Date).AddSeconds($TimeoutSeconds)

    while ((Get-Date) -lt $deadline) {
        try {
            $null = Invoke-RestMethod `
                -Uri $Url `
                -TimeoutSec 2 `
                -ErrorAction Stop

            return $true
        }
        catch {
            Start-Sleep -Seconds 1
        }
    }

    return $false
}
```

استفاده:

```powershell
if (Wait-HttpEndpoint `
    -Url "http://127.0.0.1:19000/health" `
    -TimeoutSeconds 30) {

    Write-Host "Coordinator is ready." -ForegroundColor Green
}
else {
    throw "Coordinator did not become ready."
}
```

این روش برای مدیریت ترتیب اجرای سرویس‌های وابسته بسیار مفید است.

## ۶. اجرای Coordinator و Storage Node

اگر بخواهیم سرویس‌ها را در پنجره‌های جداگانه PowerShell اجرا کنیم:

```powershell
$projectRoot = "C:\xampp\htdocs\minigo"

Start-Process `
    -FilePath "powershell.exe" `
    -WorkingDirectory $projectRoot `
    -ArgumentList @(
        "-NoExit",
        "-Command",
        "Set-Location -LiteralPath '$projectRoot'; go run ./cmd/coordinator -listen :19000"
    )
```

برای Storage Node:

```powershell
Start-Process `
    -FilePath "powershell.exe" `
    -WorkingDirectory $projectRoot `
    -ArgumentList @(
        "-NoExit",
        "-Command",
        "Set-Location -LiteralPath '$projectRoot'; go run ./cmd/storage-node -id node-1 -listen :19001 -address http://127.0.0.1:19001 -data .\data\nodes\node-1 -coordinator http://127.0.0.1:19000"
    )
```

**هشدار:** این دستورات نمونه‌اند و باید با Flagهای واقعی تعریف‌شده در برنامه Go هماهنگ شوند. قبل از اجرا، دستور زیر را بررسی کنید:

```powershell
go run ./cmd/coordinator -h
go run ./cmd/storage-node -h
```

همچنین اگر سرویس از قبل اجرا شده است، اجرای مجدد آن ممکن است باعث تداخل پورت یا استفاده هم‌زمان چند پردازش از یک مسیر داده شود.

## ۷. بررسی ثبت‌شدن Storage Node در Coordinator

فعال‌بودن Storage Node به معنی ثبت موفق آن در Coordinator نیست.

اگر API فهرست Nodeها را ارائه کند، می‌توانیم آن را بررسی کنیم:

```powershell
$nodes = Invoke-RestMethod `
    -Uri "http://127.0.0.1:19000/nodes" `
    -TimeoutSec 3

$nodes.nodes |
    Format-Table id, address, status, free_bytes, reserved_bytes, committed_bytes -AutoSize
```

برای بررسی Node مشخص:

```powershell
$node = $nodes.nodes |
    Where-Object {
        $_.id -eq "node-1"
    }

if ($node.status -eq "online") {
    Write-Host "Storage Node is online." -ForegroundColor Green
}
else {
    Write-Warning "Storage Node is not online."
}
```

این مثال فرض می‌کند پاسخ API دارای ساختار `nodes` است. در صورت تغییر JSON باید نام فیلدها مطابق پاسخ واقعی اصلاح شود.

## ۸. آزمایش Upload و Download

فرض کنیم یک فایل آزمایشی داریم:

```powershell
$sourceFile = ".\sample-upload.txt"

if (-not (Test-Path $sourceFile -PathType Leaf)) {
    throw "Test file does not exist."
}
```

آپلود با `Invoke-WebRequest`:

```powershell
$upload = Invoke-WebRequest `
    -Method Put `
    -Uri "http://127.0.0.1:18080/objects/powershell-test/sample.txt" `
    -InFile $sourceFile `
    -ContentType "text/plain"

$upload.StatusCode
$upload.Content
```

برای دریافت فایل:

```powershell
Invoke-WebRequest `
    -Uri "http://127.0.0.1:18080/objects/powershell-test/sample.txt" `
    -OutFile ".\downloaded-sample.txt"
```

مقایسه فایل اصلی و دریافت‌شده:

```powershell
$originalHash = Get-FileHash $sourceFile -Algorithm SHA256
$downloadHash = Get-FileHash ".\downloaded-sample.txt" -Algorithm SHA256

$originalHash
$downloadHash

if ($originalHash.Hash -eq $downloadHash.Hash) {
    Write-Host "File integrity verified." -ForegroundColor Green
}
else {
    Write-Error "File integrity check failed."
}
```

در این آزمایش، فقط موفقیت HTTP کافی نیست؛ باید مطمئن شویم محتوای فایل نیز بدون تغییر منتقل شده است.

## ۹. بررسی اطلاعات ذخیره‌سازی

برای مشاهده فایل‌های داده:

```powershell
Get-ChildItem .\data\nodes\node-1 -Recurse -File |
    Select-Object FullName, Length, LastWriteTime
```

برای مشاهده فایل Index:

```powershell
$index = ".\data\coordinator\objects.json"

if (Test-Path $index) {
    Get-Content $index -Raw |
        ConvertFrom-Json |
        Format-List
}
```

برای مشاهده آخرین فایل Metadata:

```powershell
$meta = Get-ChildItem .\data\nodes\node-1 `
    -Recurse `
    -Filter "*.meta" `
    -File |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1

if ($meta) {
    Get-Content $meta.FullName
}
```

این روش برای بررسی ارتباط میان Object Index و Metadata ذخیره‌شده روی Node مفید است.

## ۱۰. بررسی سناریوی خطای Storage Node

یکی از سناریوهای مهم در سیستم توزیع‌شده، قطع‌شدن Storage Node هنگام عملیات Upload است.

در چنین شرایطی باید چند موضوع را بررسی کنیم:

1. آیا درخواست به Web API رسیده است؟
2. آیا Coordinator درخواست را دریافت کرده است؟
3. آیا برای ذخیره‌سازی Reservation ایجاد شده است؟
4. آیا Node در دسترس بوده است؟
5. آیا عملیات Commit انجام شده است؟
6. وضعیت Object در Index چه چیزی را نشان می‌دهد؟

برای جست‌وجوی پیام‌های مرتبط در لاگ:

```powershell
Get-ChildItem .\logs -Filter "*.log" -File |
    Select-String -Pattern "upload|reservation|commit|cancel|expired|checksum|timeout|ERROR" |
    Select-Object Path, LineNumber, Line
```

برای بررسی وضعیت پورت‌ها:

```powershell
Get-NetTCPConnection -State Listen |
    Where-Object {
        $_.LocalPort -in @(19000, 19001, 18080)
    } |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

**نکته مهم:** برای آزمایش قطع Node، از محیط آزمایشی و داده‌های آزمایشی استفاده کنید. توقف اجباری پردازش در حین عملیات نوشتن می‌تواند نتیجه تست را تحت تأثیر قرار دهد.

## ۱۱. ساخت اسکریپت Health Check یکپارچه GoStorage

حالا می‌توانیم بخش‌های قبلی را در یک اسکریپت جمع کنیم:

```powershell
$ErrorActionPreference = "Stop"

$services = @(
    [PSCustomObject]@{
        Name = "Coordinator"
        URL  = "http://127.0.0.1:19000/health"
    },
    [PSCustomObject]@{
        Name = "Storage Node"
        URL  = "http://127.0.0.1:19001/health"
    },
    [PSCustomObject]@{
        Name = "Web API"
        URL  = "http://127.0.0.1:18080/health"
    }
)

$results = foreach ($service in $services) {
    try {
        $response = Invoke-RestMethod `
            -Uri $service.URL `
            -TimeoutSec 3 `
            -ErrorAction Stop

        [PSCustomObject]@{
            Service = $service.Name
            Status  = "OK"
            Details = $response.status
        }
    }
    catch {
        [PSCustomObject]@{
            Service = $service.Name
            Status  = "FAILED"
            Details = $_.Exception.Message
        }
    }
}

$results | Format-Table -AutoSize

if ($results.Status -contains "FAILED") {
    exit 1
}

exit 0
```

این اسکریپت می‌تواند در ابتدای اجرای تست‌های Integration استفاده شود.

---

# بخش دوم: NeuroCallAi

## ۱۲. معماری پردازش صوت

در یک سامانه مکالمه صوتی، مسیر پردازش می‌تواند به شکل زیر باشد:

```text
SIP
 |
 v
RTP
 |
 v
Audio Processing
 |
 v
VAD
 |
 v
Audio Segmenter
 |
 v
STT
 |
 v
LLM
 |
 v
TTS
 |
 v
RTP Output
```

هر مرحله می‌تواند خطای مستقل داشته باشد.

برای مثال:

- SIP ممکن است در برقراری تماس شکست بخورد.
- RTP ممکن است بسته صوتی دریافت نکند.
- VAD ممکن است شروع گفتار را تشخیص ندهد.
- STT ممکن است متن خالی تولید کند.
- LLM ممکن است پاسخ تولید نکند.
- TTS ممکن است در بارگذاری مدل یا تولید صوت شکست بخورد.
- RTP Output ممکن است صدای تولیدشده را ارسال نکند.

PowerShell کمک می‌کند لاگ هر مرحله را جداگانه بررسی کنیم. <FileCite ref_id="turn1file4" />

## ۱۳. بررسی ساختار پروژه

فرض می‌کنیم پروژه در این مسیر قرار دارد:

```text
C:\xampp\htdocs\NeuroCallAi
```

وارد پروژه می‌شویم:

```powershell
Set-Location C:\xampp\htdocs\NeuroCallAi
```

برای مشاهده ساختار:

```powershell
Get-ChildItem -Directory |
    Select-Object Name
```

برای مشاهده فایل‌های Go:

```powershell
Get-ChildItem -Recurse -File -Filter "*.go" |
    Select-Object FullName
```

برای پیدا کردن فایل‌های مرتبط با VAD، STT و TTS:

```powershell
Get-ChildItem .\core, .\pkg -Recurse -File -Filter "*.go" |
    Select-String -Pattern "VAD|STT|TTS|Segmenter|Barge"
```

## ۱۴. بررسی فایل‌های منبع یک بخش

فرض کنیم می‌خواهیم منطق VAD را بررسی کنیم:

```powershell
Get-Content .\core\EnergyVAD.go
```

برای پیدا کردن تابع‌های مهم:

```powershell
Select-String `
    -Path .\core\EnergyVAD.go `
    -Pattern '^func ' `
    -Context 0,3
```

برای پیدا کردن نقاط مرتبط با STT:

```powershell
Get-ChildItem .\core -Filter "*.go" -File |
    Select-String -Pattern "STTWorker|Transcript|PushAudio|StopGraceful"
```

این روش هنگام بررسی یک خطای مشخص بسیار بهتر از بازکردن تصادفی تعداد زیادی فایل است.

## ۱۵. بررسی لاگ مکالمه

فرض کنیم فایل لاگ اصلی این است:

```text
logs\neurocall.log
```

ابتدا آخرین خطوط را مشاهده می‌کنیم:

```powershell
Get-Content .\logs\neurocall.log -Tail 100
```

برای دنبال‌کردن زنده:

```powershell
Get-Content .\logs\neurocall.log -Tail 50 -Wait
```

برای جست‌وجوی تمام مراحل پردازش:

```powershell
Select-String `
    -Path .\logs\neurocall.log `
    -Pattern '\[VAD\]|\[STT\]|\[LLM\]|\[TTS\]|RTP|SIP|BARGE-IN|TRANSCRIPT' |
    Select-Object -Last 150
```

برای نمایش اطلاعات بیشتر اطراف خطاها:

```powershell
Select-String `
    -Path .\logs\neurocall.log `
    -Pattern 'ERROR|panic|timeout|failed|closed channel' `
    -Context 3,5
```

## ۱۶. بررسی مرحله VAD

یکی از مشکلات رایج در پردازش صوت، تشخیص ندادن شروع یا پایان گفتار است.

برای بررسی پیام‌های Energy VAD:

```powershell
Select-String `
    -Path .\logs\neurocall.log `
    -Pattern '\[VAD\]\[ENERGY\]' |
    Select-Object -Last 30
```

برای بررسی Segmenter:

```powershell
Get-Content .\logs\neurocall.log -Tail 500 |
    Select-String -Pattern 'SEGMENTER|VAD\]\[SEGMENT|STT\]\[PUSH'
```

در این بررسی باید مشخص کنیم:

- آیا صوت دریافت شده است؟
- آیا VAD انرژی صوت را تشخیص داده است؟
- آیا Segment ایجاد شده است؟
- آیا Segment به STT تحویل داده شده است؟

اگر RTP صوت دریافت می‌کند، اما Segment ساخته نمی‌شود، احتمالاً باید منطق VAD یا Segmenter بررسی شود.

## ۱۷. بررسی STT و Transcript

برای مشاهده پیام‌های STT:

```powershell
Select-String `
    -Path .\logs\neurocall.log `
    -Pattern '\[STT\]' |
    Select-Object -Last 80
```

برای جست‌وجوی Transcript:

```powershell
Select-String `
    -Path .\logs\neurocall.log `
    -Pattern 'TRANSCRIPT|Transcript' |
    Select-Object -Last 30
```

اگر هیچ Transcriptی وجود ندارد، باید بررسی کنیم:

1. آیا Segment صوتی به STT تحویل داده شده است؟
2. آیا مدل STT بارگذاری شده است؟
3. آیا Worker فعال بوده است؟
4. آیا خطای Native یا خطای پردازش صوت رخ داده است؟

برای پیدا کردن تست‌های STT:

```powershell
Select-String `
    -Path .\pkg\stt\*_test.go `
    -Pattern '^func Test'
```

برای اجرای تست‌های STT:

```powershell
go test -v ./pkg/stt -count=1
```

مسیر پکیج باید با ساختار واقعی ماژول Go هماهنگ باشد.

## ۱۸. بررسی LLM و TTS

برای بررسی پیام‌های LLM:

```powershell
Select-String `
    -Path .\logs\neurocall.log `
    -Pattern '\[LLM\]|Conversation|response generated' |
    Select-Object -Last 50
```

برای بررسی TTS:

```powershell
Select-String `
    -Path .\logs\neurocall.log `
    -Pattern '\[TTS\]|Speak|AudioPlayer' |
    Select-Object -Last 50
```

اگر STT متن تولید کرده اما LLM پاسخی نداده است، باید ارتباط بین Transcript و Conversation بررسی شود.

اگر LLM پاسخ تولید کرده ولی TTS خروجی صوتی ندارد، باید مرحله تبدیل متن به صوت بررسی شود.

## ۱۹. بررسی Barge-in و قطع پخش صوت

در سیستم‌های مکالمه صوتی، Barge-in به حالتی گفته می‌شود که کاربر هنگام پخش صدای سیستم دوباره صحبت می‌کند و سیستم باید پخش را متوقف یا مدیریت کند.

برای پیدا کردن پیام‌های مرتبط:

```powershell
Select-String `
    -Path .\logs\neurocall.log `
    -Pattern 'BARGE-IN|INTERRUPTED|StopSpeaking|AudioPlayer|RTP' `
    -Context 2,3
```

در این بررسی باید مسیر زیر را دنبال کنیم:

```text
User Speech
    |
    v
VAD Detection
    |
    v
Barge-in Event
    |
    v
Stop TTS Playback
    |
    v
Resume Listening
```

اگر VAD تشخیص داده شده ولی پخش متوقف نشده است، باید مسیر انتقال Event و مدیریت وضعیت پخش را بررسی کنیم.

## ۲۰. بررسی Workerها

در معماری‌های مبتنی بر Worker، ممکن است برنامه اصلی همچنان فعال باشد، اما یک Worker متوقف شده باشد.

برای جست‌وجوی پیام‌های مربوط به Worker:

```powershell
Select-String `
    -Path .\logs\neurocall.log `
    -Pattern 'Worker|Starting|Stopped|Exited|panic|graceful' `
    -Context 2,3
```

برای بررسی پردازش‌های برنامه:

```powershell
Get-Process |
    Where-Object {
        $_.ProcessName -match "neurocall|server"
    } |
    Select-Object ProcessName, Id, CPU, WorkingSet64
```

برای مشاهده اطلاعات دقیق‌تر پردازش:

```powershell
Get-CimInstance Win32_Process |
    Where-Object {
        $_.Name -match "neurocall|server"
    } |
    Select-Object ProcessId, ParentProcessId, Name, CommandLine |
    Format-List
```

این دستور کمک می‌کند بفهمیم برنامه با چه آرگومان‌هایی اجرا شده است.

## ۲۱. Build و اجرای برنامه

برای ساخت فایل اجرایی:

```powershell
go build -o .\neurocall-debug.exe .
```

بلافاصله کد خروج را ذخیره می‌کنیم:

```powershell
$buildExitCode = $LASTEXITCODE

if ($buildExitCode -ne 0) {
    throw "Build failed with exit code $buildExitCode"
}

Write-Host "Build completed successfully."
```

برای اجرای برنامه و ذخیره خروجی:

```powershell
.\neurocall-debug.exe 2>&1 |
    Tee-Object -FilePath .\logs\neurocall-debug.log
```

این روش خروجی را هم در ترمینال نمایش می‌دهد و هم در فایل ذخیره می‌کند.

در صورت استفاده از Native Commandها، تفاوت رفتار PowerShell 5.1 و 7 و نحوه انتقال خروجی را در نظر بگیرید.

## ۲۲. بررسی DLLهای Native

یکی از تفاوت‌های مهم NeuroCallAi با یک برنامه ساده Go، وابستگی آن به کتابخانه‌های Native است.

برای مثال ممکن است برنامه به فایل‌هایی مانند این‌ها نیاز داشته باشد:

```text
onnxruntime.dll
sherpa-onnx-c-api.dll
sherpa-onnx-cxx-api.dll
```

برای بررسی وجود فایل‌ها:

```powershell
$dllDirectory = ".\bin"

$dllNames = @(
    "onnxruntime.dll",
    "sherpa-onnx-c-api.dll",
    "sherpa-onnx-cxx-api.dll"
)

foreach ($dll in $dllNames) {
    $path = Join-Path $dllDirectory $dll

    [PSCustomObject]@{
        Name   = $dll
        Exists = Test-Path $path
        Path   = $path
    }
}
```

برای مشاهده اطلاعات نسخه DLL:

```powershell
Get-ChildItem .\bin -Filter "*.dll" -File |
    ForEach-Object {
        [PSCustomObject]@{
            Name        = $_.Name
            Size        = $_.Length
            Version     = $_.VersionInfo.FileVersion
            Description = $_.VersionInfo.FileDescription
        }
    }
```

برای محاسبه Hash:

```powershell
Get-FileHash .\bin\onnxruntime.dll -Algorithm SHA256
```

### بررسی وابستگی DLLها

اگر ابزار `objdump` در محیط نصب شده باشد:

```powershell
objdump -p .\neurocall-debug.exe |
    Select-String "DLL Name"
```

این دستور فهرست DLLهای واردشده در فایل اجرایی را نشان می‌دهد.

اما دقت کنید که وابستگی‌های Dynamic که در زمان اجرا بارگذاری می‌شوند ممکن است از این روش به‌طور کامل مشخص نشوند.

## ۲۳. اجرای تست Go با DLLهای Native

گاهی فایل تست Go کامپایل می‌شود، اما هنگام اجرا نمی‌تواند DLL موردنیاز را پیدا کند.

در این شرایط می‌توانیم یک Runner برای تست بسازیم.

نمونه:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string]$TestExe,

    [Parameter(ValueFromRemainingArguments = $true)]
    [string[]]$TestArgs
)

$ErrorActionPreference = "Stop"

$dllDirectory = Join-Path $PSScriptRoot "..\bin"

if (-not (Test-Path $dllDirectory -PathType Container)) {
    throw "DLL directory not found: $dllDirectory"
}

$dllDirectory = (Resolve-Path $dllDirectory).Path

$dllNames = @(
    "onnxruntime.dll",
    "sherpa-onnx-c-api.dll",
    "sherpa-onnx-cxx-api.dll"
)

foreach ($dll in $dllNames) {
    $path = Join-Path $dllDirectory $dll

    if (-not (Test-Path $path -PathType Leaf)) {
        throw "Required DLL not found: $path"
    }
}

$env:PATH = "$dllDirectory;$env:PATH"

$testPath = (Resolve-Path $TestExe).Path

& $testPath @TestArgs

exit $LASTEXITCODE
```

فایل را مثلاً با نام زیر ذخیره می‌کنیم:

```text
scripts\run-native-test.ps1
```

برای اجرای تست:

```powershell
.\scripts\run-native-test.ps1 `
    -TestExe ".\stt.test.exe" `
    -TestArgs "-test.v"
```

### استفاده از go test -exec

گزینه `-exec` به Go اجازه می‌دهد برنامه تست ساخته‌شده را از طریق یک Runner اجرا کند.

برای نمونه:

```powershell
go test -v `
    -exec ".\scripts\run-sherpa-test.cmd" `
    ./pkg/tts
```

در این معماری، Runner وظیفه تنظیم محیط DLL و سپس اجرای فایل تست را بر عهده دارد.

نکته: اگر Runner با `cmd.exe` نوشته شده باشد، باید آرگومان‌ها و Exit Code را به‌درستی به برنامه اصلی منتقل کند. همچنین مسیر فایل تست و DLLها باید با ساختار واقعی پروژه هماهنگ باشند. <FileCite ref_id="turn1file7" />

## ۲۴. ساخت اسکریپت بررسی محیط Native

می‌توانیم پیش از اجرای برنامه، محیط را بررسی کنیم:

```powershell
Write-Host "========== GO ENVIRONMENT =========="

go version
go env GOOS GOARCH CGO_ENABLED

Write-Host "`n========== C COMPILER =========="

gcc --version

Write-Host "`n========== DLL FILES =========="

Get-ChildItem .\bin -Filter "*.dll" -File |
    Select-Object Name, Length, LastWriteTime

Write-Host "`n========== APPLICATION =========="

if (Test-Path .\neurocall-debug.exe) {
    Get-Item .\neurocall-debug.exe |
        Select-Object Name, Length, LastWriteTime
}
else {
    Write-Warning "Application executable not found."
}
```

این بررسی به تشخیص مشکلات زیر کمک می‌کند:

- تنظیم نبودن CGO
- نبودن Compiler
- نبودن DLL
- ساخته‌نشدن فایل اجرایی
- ناسازگاری معماری 32 و 64 بیتی

برای بررسی معماری Python:

```powershell
python -c "import struct; print('Python bits:', struct.calcsize('P') * 8)"
```

برای بررسی معماری Go:

```powershell
go env GOARCH
```

اگر یکی از کتابخانه‌های Native به معماری مشخصی وابسته باشد، باید معماری تمام اجزای مرتبط با یکدیگر سازگار باشد.

## ۲۵. ساخت گزارش عیب‌یابی NeuroCallAi

در نهایت می‌توانیم یک گزارش اولیه از وضعیت برنامه ایجاد کنیم:

```powershell
$log = ".\logs\neurocall.log"

if (-not (Test-Path $log -PathType Leaf)) {
    throw "Log file not found: $log"
}

$patterns = [ordered]@{
    SIP      = '\[SIP\]|INVITE|ACK|BYE'
    RTP      = '\[RTP\]'
    VAD      = '\[VAD\]|SEGMENTER'
    STT      = '\[STT\]|TRANSCRIPT'
    LLM      = '\[LLM\]|Conversation'
    TTS      = '\[TTS\]|Speak'
    BargeIn  = 'BARGE-IN|INTERRUPTED'
    Errors   = 'ERROR|panic|fatal|timeout|failed'
}

$report = foreach ($item in $patterns.GetEnumerator()) {
    $matches = Select-String `
        -Path $log `
        -Pattern $item.Value

    [PSCustomObject]@{
        Component = $item.Key
        Count     = $matches.Count
        LastEvent = if ($matches.Count -gt 0) {
            $matches[-1].Line
        }
        else {
            "No matching event"
        }
    }
}

$report | Format-Table -Wrap -AutoSize
```

این گزارش فقط یک دید کلی می‌دهد. تعداد پیام‌ها به‌تنهایی معیار سلامت سیستم نیست؛ برای مثال تعداد زیاد پیام‌های VAD ممکن است کاملاً طبیعی باشد.

---

# بخش سوم: مقایسه دو پروژه

## ۲۶. تفاوت نیازهای PowerShell در GoStorage و NeuroCallAi

| موضوع | GoStorage | NeuroCallAi |
|---|---|---|
| معماری | چند سرویس HTTP | پردازش چندمرحله‌ای صوت |
| بررسی سلامت | Health Endpoint | وضعیت Pipeline و Worker |
| تست مهم | Upload/Download | SIP/STT/TTS |
| وابستگی Native | معمولاً کمتر | DLL و CGO |
| بررسی داده | Object Index و Metadata | Audio Segment و Transcript |
| خطاهای مهم | Timeout، Commit، Storage | RTP، VAD، STT، TTS |
| بررسی یکپارچگی | SHA256 فایل | صحت زنجیره پردازش صوت |

در GoStorage بیشتر با وضعیت سرویس‌ها، ارتباط بین Nodeها و صحت ذخیره‌سازی سروکار داریم.

در NeuroCallAi علاوه بر وضعیت سرویس‌ها، باید جریان پردازش صوت را مرحله‌به‌مرحله دنبال کنیم.

## ۲۷. ساختار پیشنهادی پوشه اسکریپت‌ها

برای پروژه‌های بزرگ بهتر است اسکریپت‌ها ساختار مشخصی داشته باشند.

نمونه:

```text
scripts/
    common/
        helpers.ps1
        logging.ps1
        health.ps1

    build/
        build.ps1
        test.ps1

    diagnostics/
        check-processes.ps1
        check-ports.ps1
        analyze-logs.ps1
        check-native-dlls.ps1

    run/
        start.ps1
        stop.ps1

    tests/
        integration.ps1
        native-tests.ps1
```

مزیت این ساختار:

- اسکریپت‌ها مسئولیت مشخص دارند.
- کدهای مشترک دوباره نوشته نمی‌شوند.
- توسعه و نگهداری ساده‌تر می‌شود.
- اجرای تست‌ها و عیب‌یابی قابل تکرار خواهد بود.

## ۲۸. ساخت تابع مشترک ثبت لاگ

می‌توانیم در فایل `scripts/common/logging.ps1` یک تابع ساده ایجاد کنیم:

```powershell
function Write-Log {
    param(
        [Parameter(Mandatory = $true)]
        [string]$Message,

        [ValidateSet("INFO", "WARN", "ERROR")]
        [string]$Level = "INFO",

        [string]$LogPath = ".\logs\script.log"
    )

    $directory = Split-Path $LogPath -Parent

    if ($directory) {
        New-Item `
            -ItemType Directory `
            -Force `
            -Path $directory |
            Out-Null
    }

    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    $line = "[$timestamp] [$Level] $Message"

    Add-Content -Path $LogPath -Value $line -Encoding UTF8

    switch ($Level) {
        "INFO" {
            Write-Host $line
        }

        "WARN" {
            Write-Host $line -ForegroundColor Yellow
        }

        "ERROR" {
            Write-Host $line -ForegroundColor Red
        }
    }
}
```

استفاده:

```powershell
. "$PSScriptRoot\common\logging.ps1"

Write-Log "Starting application."

Write-Log `
    -Message "Storage node is unavailable." `
    -Level WARN

Write-Log `
    -Message "Database connection failed." `
    -Level ERROR
```

به این ترتیب تمام اسکریپت‌ها می‌توانند از یک قالب مشترک برای ثبت رویداد استفاده کنند.

## ۲۹. نکات مهم هنگام ساخت اسکریپت‌های عملیاتی

### اجرای دوباره اسکریپت باید قابل پیش‌بینی باشد

اگر اسکریپت دوبار اجرا شد، نباید بدون بررسی پردازش یا سرویس جدیدی ایجاد کند.

### مسیرها را از PSScriptRoot بسازید

به‌جای وابستگی به پوشه فعلی:

```powershell
$root = Split-Path -Parent $PSScriptRoot
```

### خروجی را از کد خروج جدا کنید

برای فرمان‌های Native:

```powershell
go test ./...

$testExitCode = $LASTEXITCODE
```

### قبل از عملیات مخرب تأیید بگیرید

به‌خصوص برای حذف فایل‌ها، توقف پردازش‌ها و پاک‌سازی داده‌های تست.

### لاگ‌ها را بدون اطلاعات محرمانه ذخیره کنید

توکن‌ها، رمزهای عبور و داده‌های حساس نباید وارد گزارش‌های عیب‌یابی شوند.

---

## ۳۰. تمرین عملی فصل دهم

### تمرین اول: GoStorage

یک اسکریپت بسازید که:

1. سه Endpoint اصلی را بررسی کند.
2. وضعیت پورت‌های 19000، 19001 و 18080 را نمایش دهد.
3. وضعیت Nodeها را از Coordinator دریافت کند.
4. یک فایل کوچک آزمایشی آپلود کند.
5. فایل را دریافت کند.
6. SHA256 فایل اصلی و دریافتی را مقایسه کند.
7. نتیجه را در فایل گزارش ذخیره کند.

### تمرین دوم: NeuroCallAi

یک اسکریپت بسازید که:

1. نسخه Go و وضعیت CGO را بررسی کند.
2. وجود DLLهای موردنیاز را بررسی کند.
3. فایل اجرایی را Build کند.
4. آخرین پیام‌های VAD و STT را نمایش دهد.
5. پیام‌های LLM و TTS را استخراج کند.
6. خطاهای مربوط به Barge-in و Worker را پیدا کند.
7. نتیجه تست‌ها را همراه Exit Code ثبت کند.

### تمرین سوم: گزارش مشترک

یک اسکریپت بنویسید که بتواند برای هر پروژه:

- تاریخ و زمان اجرا را ثبت کند.
- مسیر پروژه را گزارش دهد.
- نسخه Go را نمایش دهد.
- وضعیت Build را مشخص کند.
- وضعیت Test را ثبت کند.
- خطاهای مهم را استخراج کند.
- یک گزارش نهایی قابل بررسی تولید کند.

---

## جمع‌بندی فصل دهم

در این فصل یاد گرفتیم چطور PowerShell را در دو پروژه واقعی به کار بگیریم.

در GoStorage:

- سرویس‌ها را اجرا و Health آن‌ها را بررسی کردیم.
- ثبت Node در Coordinator را بررسی کردیم.
- عملیات Upload و Download را آزمایش کردیم.
- صحت فایل را با SHA256 بررسی کردیم.
- اطلاعات Index و Metadata را تحلیل کردیم.

در NeuroCallAi:

- مراحل پردازش صوت را دنبال کردیم.
- لاگ‌های SIP، RTP، VAD، STT، LLM و TTS را بررسی کردیم.
- وضعیت Workerها را تحلیل کردیم.
- DLLهای Native را بررسی کردیم.
- Runner برای تست‌های وابسته به DLL ساختیم.

**اصل مهم:** PowerShell فقط ابزاری برای اجرای چند دستور نیست؛ می‌تواند به یک لایه عملیاتی برای مدیریت، تست، عیب‌یابی و خودکارسازی پروژه‌های Go تبدیل شود.

در فصل بعد به سراغ کار با مدل‌های صوتی، فایل‌های داده و کتابخانه‌های Native می‌رویم و بررسی می‌کنیم چطور PowerShell می‌تواند مدیریت مدل‌ها و وابستگی‌های پیچیده را ساده‌تر کند.




# فصل یازدهم: کار با مدل‌های صوتی، فایل‌های داده و DLLهای Native

## ۱. مقدمه: چرا مدیریت فایل‌های مدل اهمیت دارد؟

در پروژه‌های ساده Go معمولاً وابستگی‌ها از طریق ماژول‌های Go مدیریت می‌شوند. اما وقتی پروژه به کتابخانه‌های Native، مدل‌های یادگیری ماشین و موتورهای پردازش صوت متکی است، شرایط پیچیده‌تر می‌شود.

برای مثال، در یک سامانه پردازش صوت ممکن است اجزای زیر کنار هم استفاده شوند:

- مدل STT برای تبدیل گفتار به متن
- مدل TTS برای تبدیل متن به گفتار
- مدل VAD برای تشخیص فعالیت صوتی
- مدل‌های ONNX برای اجرای استنتاج
- فایل‌های Vocabulary و Token برای نگاشت شناسه‌ها به متن
- فایل‌های JSON برای تنظیمات مدل
- DLLهای مربوط به موتور پردازش و Runtime
- کتابخانه‌های Native موردنیاز برای اجرای برنامه Go

در چنین شرایطی ممکن است برنامه بدون مشکل Build شود، اما هنگام اجرا با خطاهایی مانند موارد زیر مواجه شویم:

- پیدا نشدن DLL
- ناسازگاری معماری DLL با برنامه
- پیدا نشدن فایل مدل
- ناسازگاری Vocabulary با مدل
- ناسازگاری نسخه Runtime
- خطا در بارگذاری مدل ONNX
- خطای مربوط به Compiler یا CGO

PowerShell ابزار مناسبی برای بررسی این وابستگی‌ها، مقایسه فایل‌ها، کنترل نسخه‌ها و اجرای تست‌های محیطی است.

---

## ۲. شناسایی فایل‌های مدل و وابستگی‌ها

اولین مرحله، شناخت ساختار پوشه‌ای است که مدل‌ها و کتابخانه‌های موردنیاز در آن قرار دارند.

برخی پسوندهای رایج عبارت‌اند از:

| پسوند | کاربرد معمول |
|---|---|
| `.onnx` | مدل یادگیری ماشین با قالب ONNX |
| `.bin` | فایل داده یا وزن مدل |
| `.json` | تنظیمات و Metadata |
| `.txt` | Vocabulary، Token یا تنظیمات متنی |
| `.tokens` | نگاشت Tokenها |
| `.vocab` | واژگان مدل |
| `.model` | فایل مدل یا Tokenizer |
| `.dll` | کتابخانه Native در ویندوز |
| `.lib` | کتابخانه مورد استفاده در مرحله Link |
| `.a` | کتابخانه Static در محیط‌های سازگار با GNU |

نکته مهم: پسوند به‌تنهایی نوع دقیق محتوا یا نقش فایل را مشخص نمی‌کند. همیشه باید فایل‌های تنظیمات و مستندات همان مدل را بررسی کنیم.

### مشاهده فایل‌های یک پوشه

```powershell
Get-ChildItem .\data\models -Recurse -File |
    Select-Object FullName, Extension, Length
```

با این دستور می‌توانیم نام، پسوند و اندازه فایل‌های موجود در پوشه مدل را مشاهده کنیم.

### فیلتر کردن فایل‌های مهم

```powershell
Get-ChildItem .\data\models -Recurse -File |
    Where-Object {
        $_.Extension -in @(
            ".onnx",
            ".bin",
            ".json",
            ".txt",
            ".tokens",
            ".vocab",
            ".model",
            ".dll"
        )
    } |
    Select-Object FullName, Length
```

این روش زمانی مفید است که یک پوشه شامل فایل‌های متنوع و غیرمرتبط باشد.

### محاسبه تعداد و حجم فایل‌ها

```powershell
$files = Get-ChildItem .\data\models -Recurse -File

$files |
    Measure-Object Length -Sum -Average -Maximum
```

برای گزارش خواناتر:

```powershell
$total = ($files | Measure-Object Length -Sum).Sum

[PSCustomObject]@{
    FileCount  = $files.Count
    TotalBytes = $total
    TotalMB    = [math]::Round($total / 1MB, 2)
}
```

این اطلاعات برای بررسی فضای موردنیاز مدل‌ها و مقایسه نسخه‌های مختلف مفید است.

---

## ۳. بررسی صحت فایل‌ها با SHA256

یکی از مشکلات رایج هنگام انتقال مدل‌های حجیم، ناقص بودن فایل یا تغییر ناخواسته محتوای آن است.

برای بررسی صحت فایل می‌توان از `Get-FileHash` استفاده کرد.

```powershell
Get-FileHash .\data\models\model.onnx -Algorithm SHA256
```

خروجی شامل مسیر فایل و Hash محاسبه‌شده است.

### مقایسه دو نسخه از یک مدل

فرض کنیم یک نسخه از مدل در پوشه اصلی و نسخه دیگر در پوشه Backup قرار دارد:

```powershell
$source = ".\data\models\model.onnx"
$backup = ".\backup\models\model.onnx"

$hash1 = (Get-FileHash $source -Algorithm SHA256).Hash
$hash2 = (Get-FileHash $backup -Algorithm SHA256).Hash

if ($hash1 -eq $hash2) {
    Write-Host "Files are identical."
}
else {
    Write-Warning "File contents are different."
}
```

برابر بودن Hash نشان می‌دهد محتوای دو فایل با احتمال بسیار بالا یکسان است.

### مقایسه Hash چند DLL

```powershell
$official = ".\native\official"
$project  = ".\NeuroCallAi\bin"

$names = @(
    "onnxruntime.dll",
    "sherpa-onnx-c-api.dll",
    "sherpa-onnx-cxx-api.dll"
)

foreach ($name in $names) {
    $source = Join-Path $official $name
    $target = Join-Path $project $name

    Write-Host "`n--- $name ---"

    if ((Test-Path $source) -and (Test-Path $target)) {
        $h1 = (Get-FileHash $source -Algorithm SHA256).Hash
        $h2 = (Get-FileHash $target -Algorithm SHA256).Hash

        [PSCustomObject]@{
            File      = $name
            SameHash  = ($h1 -eq $h2)
            SourceHash = $h1
            TargetHash = $h2
        }
    }
    else {
        Write-Warning "One or both files are missing."
    }
}
```

این روش برای بررسی اینکه DLLهای قرارگرفته در پوشه برنامه با نسخه مرجع مطابقت دارند بسیار مفید است.

توجه کنید که یکسان بودن Hash فقط یکسان بودن محتوای دو فایل را نشان می‌دهد؛ به‌تنهایی سازگاری آن‌ها با برنامه را تضمین نمی‌کند.

---

## ۴. بررسی فایل‌های JSON و تنظیمات مدل

بسیاری از مدل‌ها برای تعریف پارامترهای اجرایی از JSON استفاده می‌کنند.

برای مثال ممکن است فایل تنظیمات شامل موارد زیر باشد:

- مسیر مدل
- مسیر Vocabulary
- تعداد Threadها
- Sample Rate
- تنظیمات Decoder
- تنظیمات مربوط به زبان
- نوع مدل و نسخه آن

### خواندن JSON

```powershell
$config = Get-Content .\data\models\config.json -Raw |
    ConvertFrom-Json

$config
```

استفاده از `-Raw` باعث می‌شود کل فایل به‌صورت یک رشته خوانده شود و سپس به JSON تبدیل شود.

### مشاهده Propertyهای یک JSON

```powershell
$config.PSObject.Properties |
    Select-Object Name, TypeNameOfValue, Value
```

این روش برای زمانی مناسب است که ساختار فایل تنظیمات را نمی‌دانیم.

### بررسی وجود یک Property

```powershell
if ($config.PSObject.Properties.Name -contains "model") {
    Write-Host "Model configuration exists."
}
else {
    Write-Warning "Model property is missing."
}
```

### مقایسه دو فایل تنظیمات

```powershell
$config1 = Get-Content .\models\v1\config.json -Raw |
    ConvertFrom-Json

$config2 = Get-Content .\models\v2\config.json -Raw |
    ConvertFrom-Json

Compare-Object `
    -ReferenceObject $config1.PSObject.Properties.Name `
    -DifferenceObject $config2.PSObject.Properties.Name
```

این دستور Propertyهایی را نشان می‌دهد که در یکی از فایل‌ها وجود دارند اما در دیگری نیستند.

نکته: این مقایسه فقط نام Propertyها را بررسی می‌کند. برای مقایسه مقادیر نیز باید هر Property را جداگانه بررسی کنیم.

```powershell
$names = @(
    $config1.PSObject.Properties.Name
    $config2.PSObject.Properties.Name
) | Sort-Object -Unique

foreach ($name in $names) {
    $p1 = $config1.PSObject.Properties[$name]
    $p2 = $config2.PSObject.Properties[$name]

    [PSCustomObject]@{
        Property = $name
        V1       = if ($null -ne $p1) { $p1.Value } else { "<missing>" }
        V2       = if ($null -ne $p2) { $p2.Value } else { "<missing>" }
    }
}
```

در این مثال، علاوه بر وجود یا عدم وجود Property، مقدار آن نیز قابل مشاهده است.

---

## ۵. بررسی Vocabulary و Tokenها

در مدل‌های گفتار و زبان، فایل Vocabulary اهمیت زیادی دارد.

فرض کنیم مدل دارای فایل `tokens.txt` باشد. هر خط ممکن است نماینده یک Token یا شناسه مشخص باشد.

اگر ترتیب Tokenها تغییر کند، ممکن است مدل خروجی اشتباه تولید کند؛ حتی اگر تعداد خطوط دو فایل برابر باشد.

### شمارش خطوط

```powershell
$tokens = Get-Content .\data\models\tokens.txt

$tokens.Count
```

برای فایل‌های بزرگ می‌توان از StreamReader استفاده کرد تا مجبور نباشیم تمام خطوط را در حافظه نگه داریم:

```powershell
$reader = [System.IO.File]::OpenText(
    (Resolve-Path .\data\models\tokens.txt).Path
)

$count = 0

try {
    while ($null -ne $reader.ReadLine()) {
        $count++
    }
}
finally {
    $reader.Dispose()
}

Write-Host "Token count: $count"
```

### مقایسه دو Vocabulary بر اساس Index

این کار بسیار مهم‌تر از مقایسه تعداد خطوط است.

```powershell
$a = Get-Content .\models\v1\tokens.txt
$b = Get-Content .\models\v2\tokens.txt

$max = [Math]::Max($a.Count, $b.Count)

for ($i = 0; $i -lt $max; $i++) {
    $v1 = if ($i -lt $a.Count) { $a[$i] } else { "<missing>" }
    $v2 = if ($i -lt $b.Count) { $b[$i] } else { "<missing>" }

    if ($v1 -cne $v2) {
        [PSCustomObject]@{
            Index = $i
            V1    = $v1
            V2    = $v2
        }
    }
}
```

در اینجا از `-cne` استفاده شده تا مقایسه به حروف بزرگ و کوچک حساس باشد.

اگر حتی یک Token در Index متفاوتی قرار گرفته باشد، باید علت آن بررسی شود.

### بررسی Encoding فایل

برای فایل‌های فارسی باید به Encoding توجه ویژه داشته باشیم.

```powershell
$path = ".\data\models\tokens.txt"

$bytes = [System.IO.File]::ReadAllBytes($path)

[PSCustomObject]@{
    UTF8BOM = (
        $bytes.Length -ge 3 -and
        $bytes[0] -eq 0xEF -and
        $bytes[1] -eq 0xBB -and
        $bytes[2] -eq 0xBF
    )
    Size = $bytes.Length
}
```

این نمونه وجود BOM در ابتدای فایل UTF-8 را بررسی می‌کند.

برای خواندن صریح با UTF-8:

```powershell
$reader = [System.IO.StreamReader]::new(
    ".\data\models\tokens.txt",
    [System.Text.Encoding]::UTF8,
    $true
)

try {
    $content = $reader.ReadToEnd()
}
finally {
    $reader.Dispose()
}
```

اگر فایل حاوی فارسی باشد، باید مطمئن شویم ابزارهای تولید و مصرف آن از Encoding سازگار استفاده می‌کنند.

همچنین باید تفاوت بین UTF-8 دارای BOM و بدون BOM و تفاوت پایان خطوط Windows (`CRLF`) و Unix (`LF`) را در صورت حساس بودن ابزار مقصد در نظر گرفت.

---

## ۶. مدیریت مسیر فایل‌های مدل

یکی از خطاهای رایج، استفاده از مسیر نسبی وابسته به Current Directory است.

برای مثال:

```powershell
$modelPath = ".\data\models\model.onnx"
```

این مسیر زمانی درست کار می‌کند که دستور از پوشه مورد انتظار اجرا شود.

اگر اسکریپت از پوشه دیگری فراخوانی شود، ممکن است فایل پیدا نشود.

### استفاده از PSScriptRoot

```powershell
$modelPath = Join-Path $PSScriptRoot "data\models\model.onnx"

if (-not (Test-Path $modelPath -PathType Leaf)) {
    throw "Model file not found: $modelPath"
}

$resolved = Resolve-Path $modelPath

Write-Host $resolved.Path
```

`$PSScriptRoot` مسیر پوشه‌ای است که اسکریپت در آن قرار دارد.

### استفاده از Environment Variable

گاهی مسیر مدل باید از تنظیمات محیط دریافت شود:

```powershell
$env:MODEL_DIR = "C:\NeuroCallAi\data\models"

$modelPath = Join-Path $env:MODEL_DIR "model.onnx"

if (-not (Test-Path $modelPath)) {
    throw "Model not found."
}
```

این روش برای جداسازی تنظیمات محیط توسعه، آزمایش و Production مفید است.

---

## ۷. بررسی DLLهای Native

وقتی یک برنامه Go از کتابخانه Native استفاده می‌کند، وجود فایل DLL در پوشه پروژه لزوماً به معنای قابل بارگذاری بودن آن نیست.

باید چند موضوع بررسی شود:

1. آیا DLL وجود دارد؟
2. آیا فایل معتبر است؟
3. معماری DLL با برنامه سازگار است؟
4. آیا DLLهای وابسته به آن موجود هستند؟
5. آیا ویندوز می‌تواند آن‌ها را در مسیر جست‌وجوی DLL پیدا کند؟
6. آیا نسخه DLL با Binding و Runtime برنامه سازگار است؟

### مشاهده فایل‌های DLL

```powershell
Get-ChildItem .\bin -Filter *.dll |
    Select-Object Name, Length, LastWriteTime
```

### بررسی Version Information

```powershell
$dlls = Get-ChildItem .\bin -Filter *.dll

foreach ($dll in $dlls) {
    [PSCustomObject]@{
        File           = $dll.Name
        ProductVersion = $dll.VersionInfo.ProductVersion
        FileVersion    = $dll.VersionInfo.FileVersion
        Length         = $dll.Length
    }
}
```

بعضی DLLها اطلاعات نسخه ندارند؛ خالی بودن Version به معنای خراب بودن فایل نیست.

### بررسی ابزارهای تحلیل DLL

در ویندوز می‌توان از ابزارهای مختلفی استفاده کرد:

- `dumpbin` که معمولاً همراه Visual Studio Build Tools ارائه می‌شود.
- `objdump` که در برخی محیط‌های MinGW و MSYS2 موجود است.
- ابزارهای دیگر تحلیل PE و Dependency.

برای بررسی وجود ابزارها:

```powershell
where.exe dumpbin
where.exe objdump
where.exe gcc
where.exe g++
```

اگر ابزار نصب نباشد، دستور مربوط به آن اجرا نمی‌شود.

### بررسی معماری DLL

با `objdump`:

```powershell
objdump -f .\bin\onnxruntime.dll
```

یا با `dumpbin`:

```powershell
dumpbin /HEADERS .\bin\onnxruntime.dll
```

این ابزارها اطلاعاتی درباره فرمت و معماری فایل ارائه می‌کنند.

برای برنامه‌ای که با `GOARCH=amd64` ساخته شده، DLLهای Native موردنیاز باید از نظر معماری با فرایند ۶۴ بیتی سازگار باشند.

صرفاً نام پوشه یا نام فایل برای تشخیص معماری کافی نیست؛ خروجی ابزار تحلیل PE را بررسی کنید.

---

## ۸. بررسی وابستگی‌های DLL

ممکن است `sherpa-onnx-c-api.dll` وجود داشته باشد، اما یکی از DLLهای موردنیاز آن پیدا نشود.

برای مشاهده Import Table:

```powershell
objdump -p .\bin\sherpa-onnx-c-api.dll |
    Select-String "DLL Name"
```

برای چند DLL:

```powershell
$dlls = Get-ChildItem .\bin -Filter *.dll

foreach ($dll in $dlls) {
    Write-Host "`n--- $($dll.Name) ---"

    objdump -p $dll.FullName |
        Select-String "DLL Name"
}
```

این خروجی نام DLLهایی را نشان می‌دهد که در جدول Import فایل ثبت شده‌اند.

اما یک محدودیت مهم وجود دارد:

**Import Table تمام وابستگی‌های زمان اجرا را نشان نمی‌دهد.**

اگر یک کتابخانه در زمان اجرا به‌صورت Dynamic Load بارگذاری شود، ممکن است در Import Table دیده نشود.

بنابراین، بررسی Import Table فقط یکی از مراحل عیب‌یابی است و باید در کنار اجرای واقعی برنامه و بررسی خطاهای LoadLibrary استفاده شود.

### بررسی محل DLLهای موردنیاز

```powershell
where.exe onnxruntime.dll
where.exe sherpa-onnx-c-api.dll
where.exe sherpa-onnx-cxx-api.dll
where.exe libstdc++-6.dll
where.exe libgcc_s_seh-1.dll
```

این دستورات کمک می‌کنند بفهمیم Windows از کدام مسیرها می‌تواند فایل‌های موردنظر را پیدا کند.

اگر چند نسخه هم‌نام از یک DLL در مسیرهای مختلف وجود داشته باشند، ممکن است برنامه نسخه اشتباهی را بارگذاری کند.

---

## ۹. بررسی CGO و Compiler در Go

بعضی Bindingهای Go برای اتصال به کتابخانه‌های C و C++ از CGO استفاده می‌کنند.

در این شرایط باید وضعیت Compiler و تنظیمات Build را بررسی کنیم.

### مشاهده تنظیمات Go

```powershell
go version

go env GOOS
go env GOARCH
go env CGO_ENABLED
go env CC
go env CXX
```

یا:

```powershell
go env CGO_ENABLED GOOS GOARCH CC CXX
```

### بررسی Compiler

```powershell
gcc --version
g++ --version
```

برای بررسی مسیر واقعی ابزار:

```powershell
where.exe gcc
where.exe g++
```

### بررسی فایل‌های مورد استفاده در Build

```powershell
go list -f '{{.GoFiles}} {{.CgoFiles}}' ./...
```

برای بررسی یک Dependency مشخص:

```powershell
go list -f '{{.Dir}} {{.GoFiles}} {{.CgoFiles}}' `
    github.com/k2-fsa/sherpa-onnx-go/sherpa_onnx
```

خروجی به ما کمک می‌کند بفهمیم کدام فایل‌های Go و CGO در Build انتخاب شده‌اند.

توجه کنید که Build Tags و فایل‌های مخصوص سیستم‌عامل ممکن است باعث شوند فایل‌های متفاوتی برای Windows و Linux انتخاب شوند.

### بررسی تنظیمات CGO

```powershell
go env CGO_CFLAGS
go env CGO_LDFLAGS
go env CC
```

اگر CGO فعال باشد اما Compiler مناسب نصب نشده باشد، Build ممکن است شکست بخورد.

همچنین باید بین این سه موضوع تفاوت قائل شویم:

- فایل‌های `.a` و `.lib` معمولاً در مرحله Link کاربرد دارند.
- فایل‌های `.dll` معمولاً در زمان اجرای برنامه بارگذاری می‌شوند.
- فایل‌های `.h` برای تعریف Interfaceهای C و C++ استفاده می‌شوند.

وجود DLL به‌تنهایی جای کتابخانه موردنیاز مرحله Link را نمی‌گیرد.

---

## ۱۰. بررسی DLL در زمان اجرا

یکی از روش‌های تشخیص مشکلات Native، آزمایش مستقیم بارگذاری DLL است.

در ویندوز می‌توان از `LoadLibrary` استفاده کرد.

نمونه زیر فقط برای آزمایش محیط ویندوز است:

```powershell
Add-Type @'
using System;
using System.Runtime.InteropServices;

public static class NativeDllCheck
{
    [DllImport("kernel32.dll", SetLastError = true, CharSet = CharSet.Unicode)]
    public static extern IntPtr LoadLibrary(string path);

    [DllImport("kernel32.dll", SetLastError = true)]
    public static extern bool FreeLibrary(IntPtr handle);
}
'@
```

سپس:

```powershell
$path = (Resolve-Path ".\bin\onnxruntime.dll").Path

$handle = [NativeDllCheck]::LoadLibrary($path)

if ($handle -ne [IntPtr]::Zero) {
    Write-Host "DLL loaded successfully."

    [NativeDllCheck]::FreeLibrary($handle) | Out-Null
}
else {
    $code = [Runtime.InteropServices.Marshal]::GetLastWin32Error()

    $message = (
        New-Object System.ComponentModel.Win32Exception($code)
    ).Message

    Write-Warning "LoadLibrary failed: $code - $message"
}
```

نکته مهم: این آزمایش فقط بارگذاری کتابخانه را بررسی می‌کند و تضمین نمی‌کند که تمام APIهای موردنیاز برنامه سالم باشند.

همچنین اگر DLL اصلی پیدا شود ولی یکی از وابستگی‌های آن موجود نباشد، بارگذاری همچنان شکست می‌خورد.

چند خطای رایج ویندوز:

| کد خطا | مفهوم معمول |
|---|---|
| 126 | ماژول یا یکی از وابستگی‌های آن پیدا نشده است |
| 193 | فایل اجرایی یا DLL با معماری/فرمت مورد انتظار سازگار نیست |
| 127 | تابع موردنیاز پیدا نشده است |

در نتیجه، خطای 126 الزاماً به معنی نبودن همان DLL اصلی نیست؛ ممکن است یکی از وابستگی‌های آن مفقود باشد.

---

## ۱۱. مدیریت مدل‌های صوتی مانند sherpa-onnx و Piper

در پروژه‌های پردازش صوت، ممکن است چندین فایل برای یک مدل موردنیاز باشند.

برای نمونه، یک مجموعه TTS می‌تواند شامل موارد زیر باشد:

- فایل مدل ONNX
- فایل تنظیمات مدل
- فایل Tokens
- فایل Lexicon
- وابستگی‌های مربوط به پردازش زبان یا Phonemizer

ساختار واقعی به نوع مدل و Backend انتخاب‌شده بستگی دارد.

نمونه یک ساختار فرضی:

```text
data/
└── tts/
    └── persian/
        ├── model.onnx
        ├── tokens.txt
        ├── config.json
        └── lexicon.txt
```

این ساختار صرفاً نمونه آموزشی است؛ نام و تعداد فایل‌های موردنیاز را باید از مستندات و تنظیمات همان مدل استخراج کرد.

### بررسی فایل‌های مدل

```powershell
Get-ChildItem .\data\tts\persian -Recurse -File |
    Select-Object Name, Length, Extension
```

### پیدا کردن فایل‌های مهم

```powershell
Get-ChildItem .\data\tts\persian -Recurse -File |
    Where-Object {
        $_.Name -match '\.onnx$|tokens\.txt|config\.json|lexicon\.txt'
    } |
    Select-Object FullName, Length
```

### بررسی کدهای استفاده‌کننده از TTS

```powershell
Get-ChildItem .\pkg -Recurse -Filter *.go |
    Select-String -Pattern `
        'NewLocalTTS|LocalTTS\{|SpeechSynthesizer|\.Synthesize\(' |
    Select-Object Path, LineNumber, Line
```

این روش کمک می‌کند محل ایجاد و استفاده از موتور TTS را در کد پیدا کنیم.

### بررسی تست‌های TTS

```powershell
Get-Content .\pkg\tts\tts_test.go
```

و اجرای تست:

```powershell
go test -v ./pkg/tts
```

در پروژه واقعی باید مسیر مدل، نام فایل تنظیمات و گزینه‌های موردنیاز با کد و نسخه مدل هماهنگ باشند.

---

## ۱۲. مدیریت PATH برای DLLها

گاهی DLLها در پوشه‌ای قرار دارند که Windows هنگام اجرای برنامه آن را جست‌وجو نمی‌کند.

برای آزمایش می‌توان مسیر پوشه DLL را به PATH نشست جاری اضافه کرد:

```powershell
$dllPath = (Resolve-Path ".\bin").Path

$env:PATH = "$dllPath;$env:PATH"
```

سپس:

```powershell
where.exe onnxruntime.dll
where.exe sherpa-onnx-c-api.dll
```

و اجرای برنامه:

```powershell
go run .
```

برای Build و اجرای فایل اجرایی:

```powershell
go build -o .\bin\server.exe .

if ($LASTEXITCODE -ne 0) {
    throw "Build failed."
}

& .\bin\server.exe

Write-Host "Exit Code: $LASTEXITCODE"
```

تغییر `$env:PATH` در این روش فقط برای نشست جاری PowerShell و فرایندهای فرزند آن اعمال می‌شود.

از تغییر دائمی PATH سیستم بدون نیاز واقعی خودداری کنید؛ به‌خصوص اگر چند نسخه از یک کتابخانه Native روی سیستم وجود دارد.

---

## ۱۳. تست واقعی برنامه با DLLهای Native

تست ساده `go test` ممکن است برای بررسی بعضی وابستگی‌های Native کافی نباشد.

در برخی شرایط، تست‌ها هنگام اجرا نیاز به DLL دارند؛ بنابراین باید مسیر DLLها در زمان اجرای Test Process نیز قابل دسترسی باشد.

یک روش ساده:

```powershell
$dllPath = (Resolve-Path ".\bin").Path

$oldPath = $env:PATH

try {
    $env:PATH = "$dllPath;$oldPath"

    go test -v ./pkg/tts

    if ($LASTEXITCODE -ne 0) {
        throw "TTS tests failed."
    }
}
finally {
    $env:PATH = $oldPath
}
```

این اسکریپت PATH را فقط در طول تست تغییر می‌دهد و در پایان مقدار قبلی را بازمی‌گرداند.

### تست یک تابع مشخص

```powershell
go test -v ./pkg/tts -run TestLocalTTS
```

نام تست باید با نام واقعی تابع تست در پروژه جایگزین شود.

### تست بدون استفاده از Cache

```powershell
go test -count=1 -v ./pkg/tts
```

این روش برای زمانی مفید است که می‌خواهیم مطمئن شویم تست واقعاً دوباره اجرا شده است.

---

## ۱۴. نگهداری نسخه‌های مختلف مدل

بهتر است مدل‌های مختلف را بدون جایگزینی مستقیم یکدیگر نگهداری کنیم.

برای مثال:

```text
data/
└── models/
    ├── stt/
    │   ├── v1/
    │   └── v2/
    └── tts/
        ├── v1/
        └── v2/
```

مزیت این ساختار:

- امکان بازگشت به نسخه قبلی
- مقایسه خروجی مدل‌ها
- آزمایش نسخه جدید بدون آسیب به نسخه فعلی
- امکان ثبت Hash هر نسخه
- جلوگیری از مخلوط شدن فایل‌های ناسازگار

### ساخت Manifest از فایل‌ها و Hashها

```powershell
$root = ".\data\models"

$manifest = Get-ChildItem $root -Recurse -File |
    ForEach-Object {
        $hash = Get-FileHash $_.FullName -Algorithm SHA256

        [PSCustomObject]@{
            RelativePath = $_.FullName.Substring(
                (Resolve-Path $root).Path.Length
            ).TrimStart('\')

            SizeBytes = $_.Length
            SHA256    = $hash.Hash
        }
    }

$manifest |
    ConvertTo-Json -Depth 4 |
    Set-Content .\data\models-manifest.json -Encoding UTF8
```

این فایل می‌تواند برای ثبت وضعیت مدل‌ها و بررسی تغییرات بعدی استفاده شود.

برای مقایسه نسخه جدید با Manifest قبلی، می‌توان فایل JSON را دوباره با `ConvertFrom-Json` خواند و Hashها را مقایسه کرد.

---

## ۱۵. اسکریپت بررسی محیط Native

حالا می‌توانیم چند بررسی مهم را در یک اسکریپت جمع کنیم.

فایل زیر را با نام `Test-NativeEnvironment.ps1` ذخیره می‌کنیم:

```powershell
param(
    [string]$DllDirectory = ".\bin"
)

$ErrorActionPreference = "Stop"

Write-Host "===== GO ENVIRONMENT ====="

go version

go env GOOS GOARCH CGO_ENABLED CC CXX

Write-Host "`n===== COMPILER ====="

$gcc = Get-Command gcc -ErrorAction SilentlyContinue

if ($gcc) {
    gcc --version | Select-Object -First 1
}
else {
    Write-Warning "gcc not found."
}

Write-Host "`n===== DLL DIRECTORY ====="

if (-not (Test-Path $DllDirectory -PathType Container)) {
    throw "DLL directory not found: $DllDirectory"
}

$dlls = Get-ChildItem $DllDirectory -Filter *.dll -File

if ($dlls.Count -eq 0) {
    Write-Warning "No DLL files found."
}

foreach ($dll in $dlls) {
    [PSCustomObject]@{
        Name           = $dll.Name
        Size           = $dll.Length
        ProductVersion = $dll.VersionInfo.ProductVersion
        FileVersion    = $dll.VersionInfo.FileVersion
    }
}

Write-Host "`n===== REQUIRED DLLS ====="

$required = @(
    "onnxruntime.dll",
    "sherpa-onnx-c-api.dll",
    "sherpa-onnx-cxx-api.dll"
)

foreach ($name in $required) {
    $path = Join-Path $DllDirectory $name

    if (Test-Path $path -PathType Leaf) {
        Write-Host "OK: $name"
    }
    else {
        Write-Warning "MISSING: $name"
    }
}

Write-Host "`n===== DLL INSPECTION TOOLS ====="

foreach ($tool in @("objdump", "dumpbin")) {
    $found = Get-Command $tool -ErrorAction SilentlyContinue

    if ($found) {
        Write-Host "$tool : $($found.Source)"
    }
    else {
        Write-Host "$tool : not found"
    }
}
```

اجرا:

```powershell
.\Test-NativeEnvironment.ps1 -DllDirectory ".\bin"
```

این اسکریپت وجود فایل‌ها و وضعیت کلی محیط را بررسی می‌کند؛ بارگذاری موفق تمام DLLها یا سازگاری کامل آن‌ها را تضمین نمی‌کند.

---

## ۱۶. اسکریپت بررسی فایل‌های مدل

فایل زیر را با نام `Test-ModelAssets.ps1` ذخیره می‌کنیم:

```powershell
param(
    [string]$ModelDirectory = ".\data\models"
)

$ErrorActionPreference = "Stop"

if (-not (Test-Path $ModelDirectory -PathType Container)) {
    throw "Model directory not found: $ModelDirectory"
}

$files = Get-ChildItem $ModelDirectory -Recurse -File

Write-Host "===== MODEL FILES ====="

$files |
    Select-Object FullName, Length, Extension |
    Format-Table -AutoSize

Write-Host "`n===== FILE SUMMARY ====="

$summary = $files | Measure-Object Length -Sum

[PSCustomObject]@{
    FileCount  = $files.Count
    TotalBytes = $summary.Sum
    TotalMB    = [math]::Round($summary.Sum / 1MB, 2)
}

Write-Host "`n===== SHA256 MANIFEST ====="

$manifest = foreach ($file in $files) {
    $hash = Get-FileHash $file.FullName -Algorithm SHA256

    [PSCustomObject]@{
        Name   = $file.FullName
        Size   = $file.Length
        SHA256 = $hash.Hash
    }
}

$manifest |
    Format-Table -AutoSize

Write-Host "`n===== IMPORTANT FILES ====="

$important = @(
    "*.onnx",
    "tokens.txt",
    "config.json",
    "*.model",
    "*.vocab"
)

foreach ($pattern in $important) {
    $found = Get-ChildItem $ModelDirectory -Recurse -File -Filter $pattern

    foreach ($file in $found) {
        Write-Host "FOUND: $($file.FullName)"
    }
}
```

اجرا:

```powershell
.\Test-ModelAssets.ps1 -ModelDirectory ".\data\models"
```

این اسکریپت برای تهیه گزارش اولیه مناسب است. برای اعتبارسنجی واقعی یک مدل باید علاوه بر وجود فایل‌ها، ساختار و سازگاری آن‌ها نیز با Runtime بررسی شود.

---

## ۱۷. خطاهای رایج و روش تشخیص

| خطا | علت احتمالی | بررسی پیشنهادی |
|---|---|---|
| DLL not found | DLL یا یکی از وابستگی‌ها پیدا نشده | بررسی PATH و Import Table |
| Error 126 | ماژول وابسته پیدا نشده | بررسی تمام وابستگی‌ها |
| Error 193 | ناسازگاری معماری یا فرمت | بررسی PE و GOARCH |
| Procedure not found | تابع موردنیاز در DLL وجود ندارد | بررسی نسخه و Exportها |
| Invalid ONNX model | فایل مدل یا نسخه آن ناسازگار است | بررسی مدل و Runtime |
| Vocabulary mismatch | ترتیب یا محتوای Tokenها تغییر کرده | مقایسه Indexها |
| CGO build failed | Compiler یا تنظیمات CGO مشکل دارد | `go env` و `gcc` |
| Model file not found | مسیر نسبی اشتباه است | استفاده از `$PSScriptRoot` |
| Unsupported operator | Runtime از Operator مدل پشتیبانی نمی‌کند | بررسی نسخه Runtime و مدل |

یک نکته مهم در عیب‌یابی این است که خطای اولیه را از خطاهای ثانویه جدا کنیم.

برای مثال، اگر DLL بارگذاری نشود، ممکن است در مراحل بعدی خطاهای مربوط به ساخت مدل یا اجرای TTS نیز ظاهر شوند. بهتر است ابتدا مشکل بارگذاری Native را حل کنیم و سپس سراغ منطق مدل برویم.

---

## ۱۸. نکات امنیتی

فایل‌های DLL و مدل‌ها را باید مانند سایر فایل‌های اجرایی و وابستگی‌های حساس مدیریت کنیم.

نکات مهم:

1. DLLها را فقط از منابع معتبر دریافت کنید.
2. در صورت وجود Hash رسمی، آن را با `Get-FileHash` مقایسه کنید.
3. از قرار دادن پوشه‌های ناشناس در ابتدای PATH خودداری کنید.
4. نسخه‌های مختلف DLL را بدون بررسی با یکدیگر جایگزین نکنید.
5. مدل‌ها را از فایل‌های تنظیمات جداگانه و قابل کنترل بارگذاری کنید.
6. فایل‌های دانلودشده را قبل از استفاده بررسی کنید.
7. اسکریپت‌های نصب یا استخراج مدل را بدون بررسی اجرا نکنید.
8. از نگهداری چند نسخه با نام یکسان در مسیرهای مبهم خودداری کنید.

---

## ۱۹. تمرین عملی فصل

فرض کنید یک پروژه Go داریم که از مدل STT و TTS و کتابخانه sherpa-onnx استفاده می‌کند.

هدف این تمرین، بررسی کامل محیط پیش از اجرای برنامه است.

### مرحله اول: بررسی فایل‌های مدل

```powershell
Get-ChildItem .\data -Recurse -File |
    Where-Object {
        $_.Extension -in @(".onnx", ".json", ".txt", ".model")
    } |
    Select-Object FullName, Length
```

### مرحله دوم: بررسی Hash فایل‌ها

```powershell
Get-ChildItem .\data -Recurse -File |
    Where-Object {
        $_.Extension -in @(".onnx", ".dll")
    } |
    Get-FileHash -Algorithm SHA256
```

### مرحله سوم: بررسی Vocabulary

```powershell
$a = Get-Content .\data\models\v1\tokens.txt
$b = Get-Content .\data\models\v2\tokens.txt

Compare-Object $a $b
```

این دستور اختلاف محتوا را نشان می‌دهد، اما برای تشخیص تغییر Index باید از حلقه مقایسه اندیس‌به‌اندیس استفاده کنیم.

### مرحله چهارم: بررسی DLLها

```powershell
Get-ChildItem .\bin -Filter *.dll |
    Select-Object Name, Length, LastWriteTime
```

### مرحله پنجم: بررسی Compiler و CGO

```powershell
go env GOOS GOARCH CGO_ENABLED CC

gcc --version
```

### مرحله ششم: اجرای تست TTS

```powershell
$oldPath = $env:PATH

try {
    $env:PATH = "$((Resolve-Path .\bin).Path);$oldPath"

    go test -count=1 -v ./pkg/tts

    if ($LASTEXITCODE -ne 0) {
        throw "TTS tests failed."
    }
}
finally {
    $env:PATH = $oldPath
}
```

### نتیجه مورد انتظار

در پایان باید بتوانیم به این پرسش‌ها پاسخ دهیم:

- آیا تمام فایل‌های مدل وجود دارند؟
- آیا فایل‌های تنظیمات قابل خواندن هستند؟
- آیا Vocabularyها با نسخه مدل هماهنگ‌اند؟
- آیا Hash فایل‌ها با نسخه مرجع مطابقت دارد؟
- آیا DLLهای اصلی وجود دارند؟
- آیا معماری DLLها با برنامه سازگار است؟
- آیا وابستگی‌های Native قابل دسترسی‌اند؟
- آیا Compiler و CGO تنظیمات مناسبی دارند؟
- آیا تست واقعی موتور صوتی با موفقیت اجرا می‌شود؟

---

## ۲۰. جمع‌بندی فصل

در این فصل یاد گرفتیم چگونه با PowerShell فایل‌های مدل، Vocabulary، JSON، DLL و وابستگی‌های Native را بررسی کنیم.

مهم‌ترین ابزارهایی که در این فصل استفاده کردیم:

| دستور | کاربرد |
|---|---|
| `Get-ChildItem` | شناسایی فایل‌های مدل و DLL |
| `Measure-Object` | محاسبه تعداد و حجم فایل‌ها |
| `Get-FileHash` | بررسی یکسان بودن محتوای فایل‌ها |
| `ConvertFrom-Json` | خواندن تنظیمات مدل |
| `Compare-Object` | مقایسه تنظیمات و داده‌ها |
| `Get-Content` | خواندن Vocabulary و فایل‌های متنی |
| `Resolve-Path` | تبدیل مسیر نسبی به مسیر واقعی |
| `Get-Command` | شناسایی ابزارهای نصب‌شده |
| `where.exe` | پیدا کردن محل فایل‌ها و ابزارها |
| `go env` | بررسی محیط Build در Go |
| `objdump` | بررسی معماری و وابستگی‌های Native |
| `go test` | اجرای تست‌های پروژه |

اصل مهم این فصل:

**Build موفق به معنی اجرای موفق نیست.**

در پروژه‌هایی که از مدل‌های صوتی و DLLهای Native استفاده می‌کنند، باید فایل‌های داده، تنظیمات، معماری، وابستگی‌ها و محیط Runtime را به‌صورت یک مجموعه بررسی کنیم.




# فصل دوازدهم: امنیت، خطاهای رایج و الگوهای حرفه‌ای PowerShell

## ۱. مقدمه

تا اینجا با دستورات پایه PowerShell، مدیریت فایل‌ها، پردازش‌ها، سرویس‌ها، شبکه، Pipeline، اسکریپت‌نویسی، تست پروژه‌های Go، PostgreSQL و وابستگی‌های Native آشنا شدیم.

اما استفاده حرفه‌ای از PowerShell فقط به دانستن دستورات محدود نمی‌شود.

یک اسکریپت حرفه‌ای باید:

- در صورت بروز خطا رفتار قابل پیش‌بینی داشته باشد.
- از اجرای تصادفی عملیات مخرب جلوگیری کند.
- اطلاعات حساس را افشا نکند.
- در مسیرهای مختلف و محیط‌های متفاوت درست کار کند.
- خروجی قابل تحلیل تولید کند.
- وضعیت موفقیت یا شکست را به فرایند فراخواننده اعلام کند.
- قابلیت اجرای مجدد داشته باشد.
- در صورت امکان، عملیات را بدون آسیب به وضعیت قبلی تکرار کند.

در این فصل این اصول را بررسی می‌کنیم.

---

## ۲. شناخت انواع خطا در PowerShell

PowerShell چند نوع خطا دارد که باید تفاوت آن‌ها را بشناسیم.

### خطاهای Terminating

این خطاها اجرای جریان فعلی را متوقف می‌کنند یا امکان مدیریت آن‌ها با `try/catch` وجود دارد.

### خطاهای Non-Terminating

این خطاها ممکن است پیام خطا تولید کنند، اما اجرای دستورات بعدی را متوقف نکنند.

برای مثال:

```powershell
Get-Item .\missing.txt

Write-Host "Script continues."
```

اگر فایل وجود نداشته باشد، ممکن است پیام خطا دریافت کنیم، اما دستور دوم همچنان اجرا شود.

### تبدیل خطای Non-Terminating به Terminating

با استفاده از `-ErrorAction Stop`:

```powershell
try {
    Get-Item .\missing.txt -ErrorAction Stop

    Write-Host "File found."
}
catch {
    Write-Warning $_.Exception.Message
}
```

اکنون خطا وارد `catch` می‌شود.

### تنظیم رفتار پیش‌فرض اسکریپت

```powershell
$ErrorActionPreference = "Stop"
```

این تنظیم باعث می‌شود بسیاری از خطاهای Non-Terminating در محدوده اسکریپت به خطاهای قابل‌گرفتن با `catch` تبدیل شوند.

البته خطاهای Native Commandها و بعضی خطاهای ویژه قواعد جداگانه‌ای دارند؛ بنابراین نباید تصور کنیم این متغیر تمام خطاها را به یک شکل مدیریت می‌کند.

---

## ۳. استفاده حرفه‌ای از try/catch/finally

ساختار اصلی مدیریت خطا:

```powershell
try {
    # عملیات اصلی
}
catch {
    # مدیریت خطا
}
finally {
    # پاک‌سازی منابع
}
```

### مثال: خواندن فایل تنظیمات

```powershell
$configPath = ".\config.json"

try {
    $config = Get-Content $configPath -Raw -ErrorAction Stop |
        ConvertFrom-Json -ErrorAction Stop

    Write-Host "Configuration loaded."
}
catch {
    Write-Error "Configuration loading failed: $($_.Exception.Message)"
}
```

### مثال: بازگرداندن وضعیت محیط پس از تست

```powershell
$oldPath = $env:PATH

try {
    $env:PATH = "C:\msys64\ucrt64\bin;$oldPath"

    go test ./...

    if ($LASTEXITCODE -ne 0) {
        throw "Go tests failed."
    }
}
catch {
    Write-Error $_.Exception.Message
}
finally {
    $env:PATH = $oldPath
}
```

در این مثال حتی اگر تست شکست بخورد، مقدار قبلی PATH بازگردانده می‌شود.

این الگو برای منابع و تنظیمات موقتی بسیار مهم است.

---

## ۴. تفاوت خطاهای PowerShell و Native Commandها

یکی از اشتباهات رایج این است که تصور کنیم تمام دستورات خارجی دقیقاً مانند Cmdletهای PowerShell خطا می‌دهند.

برای مثال:

```powershell
go test ./...
```

اگر تست شکست بخورد، معمولاً Go یک Exit Code غیرصفر برمی‌گرداند.

برای بررسی آن:

```powershell
go test ./...

if ($LASTEXITCODE -ne 0) {
    throw "Tests failed."
}
```

`$LASTEXITCODE` کد خروج آخرین برنامه Native اجراشده را نگه می‌دارد.

نکته: پس از اجرای یک برنامه Native، قبل از اجرای برنامه Native دیگری مقدار آن را بررسی کنید؛ چون ممکن است با اجرای برنامه بعدی تغییر کند.

### تابع استاندارد اجرای Go

```powershell
function Invoke-GoCommand {
    param(
        [Parameter(Mandatory)]
        [string[]]$Arguments
    )

    & go @Arguments

    $exitCode = $LASTEXITCODE

    if ($exitCode -ne 0) {
        throw "Go command failed with exit code $exitCode"
    }
}
```

استفاده:

```powershell
Invoke-GoCommand -Arguments @("test", "./...")
Invoke-GoCommand -Arguments @("vet", "./...")
Invoke-GoCommand -Arguments @("build", "./...")
```

این تابع باعث می‌شود بررسی Exit Code در تمام بخش‌های اسکریپت به شکل یکسان انجام شود.

---

## ۵. استفاده صحیح از مسیرها

یکی از دلایل مهم شکست اسکریپت‌ها، فرض کردن مسیر جاری است.

این دستور:

```powershell
Get-Content .\config.json
```

به Current Directory وابسته است.

اگر اسکریپت از پوشه دیگری اجرا شود، ممکن است فایل پیدا نشود.

### الگوی پیشنهادی

```powershell
$projectRoot = $PSScriptRoot

$configPath = Join-Path $projectRoot "config.json"
$logPath = Join-Path $projectRoot "logs\build.log"
```

### بررسی وجود مسیر

```powershell
if (-not (Test-Path $configPath -PathType Leaf)) {
    throw "Configuration file not found."
}
```

### ساخت پوشه در صورت نبودن

```powershell
if (-not (Test-Path $logPath)) {
    New-Item -ItemType Directory -Path $logPath -Force |
        Out-Null
}
```

در اسکریپت‌های قابل‌انتشار بهتر است مسیرهای پروژه از محل خود اسکریپت محاسبه شوند، نه از محل اجرای تصادفی کاربر.

---

## ۶. امنیت Execution Policy

PowerShell برای کنترل اجرای اسکریپت‌ها از Execution Policy استفاده می‌کند.

بررسی وضعیت:

```powershell
Get-ExecutionPolicy -List
```

محدوده‌های مهم:

| Scope | توضیح |
|---|---|
| Process | فقط نشست جاری |
| CurrentUser | کاربر فعلی |
| LocalMachine | کل سیستم |

برای اجرای موقت یک اسکریپت در نشست جاری:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

این تنظیم پس از بسته شدن نشست از بین می‌رود.

اما نکته بسیار مهم:

**Execution Policy یک مرز امنیتی کامل در برابر کد مخرب نیست.**

این سیاست بیشتر برای کنترل اجرای اسکریپت‌ها و کاهش اجرای تصادفی آن‌ها طراحی شده است.

بنابراین اگر اسکریپتی از اینترنت یا منبع ناشناس دریافت کرده‌اید، صرفاً به دلیل اینکه Execution Policy اجازه اجرا می‌دهد، نباید آن را قابل‌اعتماد بدانید.

---

## ۷. جلوگیری از اجرای تصادفی دستورات مخرب

بعضی دستورات PowerShell می‌توانند اطلاعات یا فایل‌های مهم را حذف کنند.

نمونه:

```powershell
Remove-Item .\data -Recurse -Force
```

این دستور تمام محتویات پوشه را به‌صورت بازگشتی حذف می‌کند.

قبل از چنین عملیاتی باید چند مرحله انجام شود.

### مرحله اول: بررسی مسیر

```powershell
$target = ".\data"

Resolve-Path $target
```

### مرحله دوم: مشاهده محتویات

```powershell
Get-ChildItem $target -Force
```

### مرحله سوم: شبیه‌سازی عملیات

```powershell
Remove-Item $target -Recurse -WhatIf
```

### مرحله چهارم: اجرای واقعی پس از اطمینان

```powershell
Remove-Item $target -Recurse -Confirm
```

برای عملیات حساس، استفاده از `-Confirm` و بررسی دقیق مسیر توصیه می‌شود.

نکته: `-Force` به معنای دور زدن تمام محدودیت‌های امنیتی نیست؛ اما می‌تواند برخی محدودیت‌های معمول حذف فایل را کنار بزند. آن را بی‌دلیل به دستورات حذف اضافه نکنید.

### توقف پردازش

به‌جای اجرای مستقیم:

```powershell
Stop-Process -Id 1234 -Force
```

ابتدا پردازش را بررسی کنید:

```powershell
Get-Process -Id 1234 |
    Select-Object Id, ProcessName, Path
```

سپس در صورت اطمینان:

```powershell
Stop-Process -Id 1234 -WhatIf
```

و در نهایت:

```powershell
Stop-Process -Id 1234 -Confirm
```

استفاده از PID بدون بررسی نام و مسیر برنامه می‌تواند باعث توقف پردازش اشتباه شود.

---

## ۸. مدیریت اطلاعات حساس

در پروژه‌های واقعی ممکن است با اطلاعات زیر سروکار داشته باشیم:

- رمز عبور PostgreSQL
- JWT Secret
- API Key
- Access Token
- اطلاعات اتصال سرویس‌ها
- کلیدهای خصوصی
- اطلاعات احراز هویت

این اطلاعات نباید در خروجی اسکریپت یا فایل لاگ چاپ شوند.

### روش اشتباه

```powershell
Write-Host $env:POSTGRES_DSN
```

این دستور ممکن است اطلاعات اتصال و رمز عبور را آشکار کند.

### روش بهتر

```powershell
if ([string]::IsNullOrWhiteSpace($env:POSTGRES_DSN)) {
    throw "POSTGRES_DSN is not configured."
}

Write-Host "POSTGRES_DSN is configured."
```

### بررسی وجود Secret

```powershell
if ([string]::IsNullOrWhiteSpace($env:JWT_SECRET)) {
    throw "JWT_SECRET is missing."
}

if ($env:JWT_SECRET.Length -lt 32) {
    throw "JWT_SECRET is too short."
}
```

در این مثال مقدار Secret نمایش داده نمی‌شود.

### نکته درباره فایل‌های .env

فایل `.env` نباید بدون بررسی وارد Git شود.

در `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

فایل `.env.example` باید فقط شامل نام متغیرها و مقادیر نمونه غیرحساس باشد.

---

## ۹. استفاده از WhatIf و SupportsShouldProcess

برای توابعی که تغییرات مهمی در سیستم ایجاد می‌کنند، بهتر است امکان شبیه‌سازی عملیات وجود داشته باشد.

PowerShell این قابلیت را با `SupportsShouldProcess` فراهم می‌کند.

### مثال: تابع حذف پوشه داده

```powershell
function Remove-ProjectData {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory)]
        [string]$Path
    )

    $resolved = Resolve-Path $Path -ErrorAction Stop

    if ($resolved.Path -eq (Get-PSDrive -Name C).Root) {
        throw "Refusing to delete drive root."
    }

    if ($PSCmdlet.ShouldProcess(
        $resolved.Path,
        "Delete project data"
    )) {
        Remove-Item $resolved.Path -Recurse -Force
    }
}
```

شبیه‌سازی:

```powershell
Remove-ProjectData -Path ".\data" -WhatIf
```

اجرای واقعی با تأیید:

```powershell
Remove-ProjectData -Path ".\data" -Confirm
```

در طراحی ابزارهای مدیریتی، این قابلیت باعث می‌شود کاربر پیش از اجرای عملیات مخرب بتواند اثر آن را مشاهده کند.

---

## ۱۰. نوشتن اسکریپت‌های Idempotent

یک اسکریپت Idempotent اسکریپتی است که اجرای چندباره آن، در صورت ثابت بودن شرایط، وضعیت نهایی را خراب نمی‌کند یا تغییر ناخواسته ایجاد نمی‌کند.

برای مثال، ساخت یک پوشه در صورت نبودن آن:

```powershell
$path = ".\logs"

if (-not (Test-Path $path)) {
    New-Item -ItemType Directory -Path $path |
        Out-Null
}
```

اگر پوشه از قبل وجود داشته باشد، اسکریپت آن را دوباره ایجاد نمی‌کند.

### مثال: بررسی و ساخت فایل تنظیمات

```powershell
$configPath = ".\config\app.json"

$configDir = Split-Path $configPath -Parent

if (-not (Test-Path $configDir)) {
    New-Item -ItemType Directory -Path $configDir -Force |
        Out-Null
}

if (-not (Test-Path $configPath)) {
    $defaultConfig = @{
        LogLevel = "Info"
        Port     = 8080
    }

    $defaultConfig |
        ConvertTo-Json |
        Set-Content $configPath -Encoding UTF8
}
```

اگر فایل تنظیمات وجود داشته باشد، محتوای آن بازنویسی نمی‌شود.

این الگو برای اسکریپت‌های راه‌اندازی محیط توسعه و Provisioning بسیار مفید است.

---

## ۱۱. مدیریت لاگ به شکل حرفه‌ای

در اسکریپت‌های بزرگ بهتر است از یک تابع مشترک برای ثبت پیام‌ها استفاده کنیم.

### تابع Write-Log

```powershell
function Write-Log {
    param(
        [Parameter(Mandatory)]
        [string]$Message,

        [ValidateSet("INFO", "WARN", "ERROR")]
        [string]$Level = "INFO",

        [string]$LogFile = ".\logs\script.log"
    )

    $directory = Split-Path $LogFile -Parent

    if ($directory -and -not (Test-Path $directory)) {
        New-Item -ItemType Directory -Path $directory -Force |
            Out-Null
    }

    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    $line = "[$timestamp] [$Level] $Message"

    Add-Content -Path $LogFile -Value $line -Encoding UTF8

    Write-Host $line
}
```

استفاده:

```powershell
Write-Log "Starting build."

Write-Log "Configuration is missing." -Level WARN

Write-Log "Build failed." -Level ERROR
```

### ثبت خطا در Catch

```powershell
try {
    go test ./...

    if ($LASTEXITCODE -ne 0) {
        throw "Go tests failed."
    }

    Write-Log "Tests passed."
}
catch {
    Write-Log $_.Exception.Message -Level ERROR
    throw
}
```

در این الگو خطا ثبت می‌شود و سپس دوباره به فراخواننده منتقل می‌شود.

---

## ۱۲. استفاده از Transcript

برای ثبت فعالیت‌های یک نشست PowerShell می‌توان از Transcript استفاده کرد.

شروع:

```powershell
Start-Transcript -Path ".\logs\session.txt"
```

اجرای دستورات:

```powershell
Get-Process
Get-Service
go version
```

پایان:

```powershell
Stop-Transcript
```

برای اطمینان از توقف Transcript حتی در صورت بروز خطا:

```powershell
Start-Transcript -Path ".\logs\session.txt"

try {
    Get-Process
    go test ./...
}
finally {
    Stop-Transcript
}
```

توجه: Transcript ممکن است ورودی‌ها و خروجی‌های حساس را نیز ثبت کند. پیش از اشتراک‌گذاری فایل لاگ، محتوای آن را بررسی کنید.

---

## ۱۳. مدیریت نسخه PowerShell

همه سیستم‌ها الزاماً از یک نسخه PowerShell استفاده نمی‌کنند.

برای مشاهده نسخه:

```powershell
$PSVersionTable
```

یا:

```powershell
$PSVersionTable.PSVersion
```

دو محیط مهم:

- Windows PowerShell 5.1
- PowerShell 7.x

PowerShell 7 امکانات جدیدتری دارد، اما ممکن است اسکریپت‌های قدیمی برای آن نیاز به اصلاح داشته باشند.

### نکاتی برای سازگاری

1. از Syntaxهای جدید بدون بررسی نسخه هدف استفاده نکنید.
2. رفتار Encoding را بررسی کنید.
3. نحوه هدایت خروجی Native Commandها را آزمایش کنید.
4. مسیرها را با `Join-Path` بسازید.
5. برای اجرای برنامه‌های خارجی Exit Code را بررسی کنید.
6. اسکریپت را در نسخه‌ای که قرار است استفاده شود واقعاً اجرا کنید.

برای مثال:

```powershell
$PSVersionTable.PSVersion

$PSVersionTable.PSEdition
```

این دو مقدار نسخه و Edition محیط را نشان می‌دهند.

---

## ۱۴. استانداردسازی پارامترها و اعتبارسنجی ورودی

اسکریپت حرفه‌ای نباید هر ورودی‌ای را بدون بررسی قبول کند.

### مثال: اعتبارسنجی شماره پورت

```powershell
param(
    [ValidateRange(1, 65535)]
    [int]$Port = 8080
)

Write-Host "Selected port: $Port"
```

اگر مقدار خارج از محدوده وارد شود، PowerShell خطا می‌دهد.

### مثال: اعتبارسنجی مسیر

```powershell
param(
    [Parameter(Mandatory)]
    [ValidateScript({
        Test-Path $_ -PathType Container
    })]
    [string]$ProjectPath
)
```

### مثال: انتخاب محیط

```powershell
param(
    [ValidateSet("Development", "Testing", "Production")]
    [string]$Environment = "Development"
)
```

این روش از ورود مقادیر نامعتبر جلوگیری می‌کند.

برای عملیات حساس در محیط Production باید علاوه بر اعتبارسنجی ورودی، تأیید صریح کاربر نیز در نظر گرفته شود.

---

## ۱۵. طراحی ساختار استاندارد برای اسکریپت‌های پروژه

برای پروژه‌های Go بهتر است اسکریپت‌ها در پوشه‌ای مستقل قرار بگیرند.

ساختار پیشنهادی:

```text
project/
├── go.mod
├── go.sum
├── cmd/
├── internal/
├── pkg/
├── config/
├── data/
├── logs/
└── scripts/
    ├── Helpers.ps1
    ├── Build.ps1
    ├── Test.ps1
    ├── HealthCheck.ps1
    ├── DatabaseCheck.ps1
    ├── NativeCheck.ps1
    └── Cleanup.ps1
```

هر اسکریپت بهتر است مسئولیت مشخصی داشته باشد.

برای مثال:

| اسکریپت | مسئولیت |
|---|---|
| Build.ps1 | ساخت برنامه |
| Test.ps1 | اجرای تست‌ها |
| HealthCheck.ps1 | بررسی سلامت سرویس |
| DatabaseCheck.ps1 | بررسی اتصال دیتابیس |
| NativeCheck.ps1 | بررسی DLL و Compiler |
| Cleanup.ps1 | پاک‌سازی فایل‌های موقت |

### استفاده از فایل Helper

در `Helpers.ps1`:

```powershell
function Write-Log {
    param(
        [string]$Message,
        [string]$Level = "INFO"
    )

    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    Write-Host "[$timestamp] [$Level] $Message"
}

function Invoke-GoCommand {
    param(
        [Parameter(Mandatory)]
        [string[]]$Arguments
    )

    & go @Arguments

    $code = $LASTEXITCODE

    if ($code -ne 0) {
        throw "Go command failed: $code"
    }
}
```

در اسکریپت اصلی:

```powershell
. "$PSScriptRoot\Helpers.ps1"

Write-Log "Starting tests."

Invoke-GoCommand -Arguments @("test", "./...")
```

نکته: Dot Sourcing باعث می‌شود توابع فایل Helper در Scope جاری در دسترس قرار بگیرند.

---

## ۱۶. یک اسکریپت نهایی برای کنترل پروژه Go

در این مثال چند اصل حرفه‌ای را ترکیب می‌کنیم:

- مسیر مستقل از Current Directory
- مدیریت خطا
- ثبت لاگ
- بررسی Exit Code
- اجرای Format، Test، Vet و Build
- توقف فرایند در صورت شکست یک مرحله

فایل را با نام `ProjectCheck.ps1` ذخیره کنید:

```powershell
[CmdletBinding()]
param(
    [string]$ProjectRoot = $PSScriptRoot,

    [string]$OutputDirectory = "logs"
)

$ErrorActionPreference = "Stop"

$ProjectRoot = (Resolve-Path $ProjectRoot).Path

$logDirectory = Join-Path $ProjectRoot $OutputDirectory

if (-not (Test-Path $logDirectory)) {
    New-Item -ItemType Directory -Path $logDirectory -Force |
        Out-Null
}

$logFile = Join-Path $logDirectory "project-check.log"

function Write-Log {
    param(
        [string]$Message,
        [string]$Level = "INFO"
    )

    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    $line = "[$timestamp] [$Level] $Message"

    Add-Content $logFile $line -Encoding UTF8

    Write-Host $line
}

function Invoke-GoStep {
    param(
        [string]$Name,
        [string[]]$Arguments
    )

    Write-Log "Starting: $Name"

    & go @Arguments

    $code = $LASTEXITCODE

    if ($code -ne 0) {
        Write-Log "$Name failed with exit code $code" "ERROR"
        throw "$Name failed."
    }

    Write-Log "$Name completed successfully."
}

Push-Location $ProjectRoot

try {
    Write-Log "Project check started."

    go version

    if ($LASTEXITCODE -ne 0) {
        throw "Go is not available."
    }

    Invoke-GoStep `
        -Name "Format" `
        -Arguments @("fmt", "./...")

    Invoke-GoStep `
        -Name "Test" `
        -Arguments @("test", "-count=1", "./...")

    Invoke-GoStep `
        -Name "Vet" `
        -Arguments @("vet", "./...")

    Invoke-GoStep `
        -Name "Build" `
        -Arguments @("build", "./...")

    Write-Log "All project checks passed."
}
catch {
    Write-Log $_.Exception.Message "ERROR"
    throw
}
finally {
    Pop-Location
}
```

اجرا:

```powershell
.\ProjectCheck.ps1
```

این اسکریپت یک الگوی آموزشی است. در پروژه‌های واقعی ممکن است لازم باشد خروجی هر مرحله جداگانه ذخیره شود، مسیر خروجی Build مشخص باشد و اجرای `go fmt` نیز به‌عنوان مرحله‌ای تغییردهنده فایل‌ها از اجرای بررسی صرف جدا شود.

---

## ۱۷. اشتباهات رایج در استفاده از PowerShell

| اشتباه | روش بهتر |
|---|---|
| فرض کردن Current Directory | استفاده از `$PSScriptRoot` |
| نادیده گرفتن Exit Code | بررسی `$LASTEXITCODE` |
| چاپ مستقیم Secretها | بررسی وجود مقدار بدون نمایش آن |
| حذف بدون بررسی مسیر | استفاده از `Resolve-Path` و `-WhatIf` |
| استفاده بی‌دلیل از `-Force` | محدود کردن عملیات به موارد ضروری |
| فرض یکسان بودن PowerShell 5.1 و 7 | تست روی نسخه هدف |
| استفاده از Format-Table وسط Pipeline | نگه داشتن داده به‌صورت Object |
| نادیده گرفتن خطاهای Non-Terminating | استفاده آگاهانه از `-ErrorAction Stop` |
| تکرار کدهای مشابه | ساخت توابع Helper |
| اجرای تست بدون بررسی نتیجه | کنترل Exit Code |
| استفاده از DLL هم‌نام و ناشناس | بررسی مسیر و SHA256 |
| ذخیره اطلاعات حساس در Log | حذف یا Mask کردن اطلاعات حساس |

---

## ۱۸. چک‌لیست نهایی اسکریپت حرفه‌ای

پیش از استفاده از یک اسکریپت در پروژه واقعی، موارد زیر را بررسی کنید:

- [ ] مسیرهای ورودی اعتبارسنجی شده‌اند.
- [ ] مسیرهای پروژه از `$PSScriptRoot` محاسبه می‌شوند.
- [ ] ورودی‌های ضروری بررسی می‌شوند.
- [ ] خطاهای مهم مدیریت می‌شوند.
- [ ] Exit Code برنامه‌های خارجی بررسی می‌شود.
- [ ] منابع و تنظیمات موقت در `finally` بازگردانده می‌شوند.
- [ ] عملیات مخرب امکان شبیه‌سازی یا تأیید دارند.
- [ ] اطلاعات حساس در خروجی یا لاگ چاپ نمی‌شوند.
- [ ] اسکریپت در برابر اجرای چندباره مقاوم است.
- [ ] نسخه PowerShell هدف مشخص است.
- [ ] لاگ‌ها قابل تحلیل هستند.
- [ ] اسکریپت روی یک محیط آزمایشی بررسی شده است.

---

## ۱۹. جمع‌بندی کل مقاله

در این راهنما از دستورات پایه PowerShell شروع کردیم و به مدیریت پروژه‌های واقعی Go و وابستگی‌های پیچیده رسیدیم.

مسیر یادگیری ما شامل این فصل‌ها بود:

1. آشنایی با PowerShell و محیط خط فرمان ویندوز
2. مسیرها، فایل‌ها و پوشه‌ها
3. جست‌وجو و تحلیل محتوا و کدها
4. مدیریت پردازش‌ها، سرویس‌ها، پورت‌ها و شبکه
5. متغیرها، آرایه‌ها، آبجکت‌ها و Pipeline
6. نوشتن اسکریپت‌های قابل‌استفاده مجدد
7. مدیریت پروژه‌های Go، Build و Test
8. لاگ‌گیری و عیب‌یابی پروژه‌های واقعی
9. مدیریت PostgreSQL و سرویس‌های محلی ویندوز
10. مطالعات موردی GoStorage و NeuroCallAi
11. کار با مدل‌های صوتی، فایل‌های داده و DLLهای Native
12. امنیت، خطاهای رایج و الگوهای حرفه‌ای PowerShell

### مهم‌ترین اصل

PowerShell را فقط به‌عنوان محیطی برای اجرای چند دستور نبینید.

PowerShell می‌تواند به یک ابزار اتوماسیون جدی برای مدیریت چرخه توسعه نرم‌افزار تبدیل شود؛ از آماده‌سازی محیط و کنترل سرویس‌ها گرفته تا تست، Build، بررسی وابستگی‌ها، تحلیل لاگ‌ها و عیب‌یابی.

وقتی اسکریپت‌ها با اعتبارسنجی ورودی، مدیریت خطا، ثبت لاگ و اصول امنیتی نوشته شوند، بخش زیادی از کارهای تکراری توسعه و نگهداری پروژه قابل اتوماسیون خواهد بود.

**پایان راهنمای جامع PowerShell برای توسعه‌دهندگان Go در ویندوز**
