<div align="center">

<img src="assets/dorj-banner.svg" alt="DORJ project banner" width="100%">

</div>

# Dorj (دورج) — Smart App Store & Auto-Installer

**Dorj** (درج — meaning "box" or "package") is the next-generation evolution of **Nasb-Yar**, the nationally awarded Windows software installer.

Moving beyond a simple installer, Dorj is a client-server **Smart App Store and Package Manager** for Windows: a FastAPI backend that decides what to install and a native Windows desktop client that performs the local installation safely.

*(Note: this project is in active development. The backend V1 and the native Windows client are implemented and tested; public release is pending production deployment, code signing and OS-matrix verification.)*

---

## ✨ Key Features (implemented)

- **Intelligent Discovery:** single-application recommendation from natural-language Persian/English requests, catalog resolution, and search across Soft98, P30Download and YasDownload.
- **Server-Driven Installation:** a Decision Engine plans each installation step and sends allow-listed actions to the client, with checkpoints, bounded retries, pause/resume and backtracking.
- **Controlled Download & Extraction:** resumable streaming downloads with `.part` staging and integrity checks; built-in ZIP extraction with path-traversal/symlink/limit protection; optional external 7z/UnRAR support for 7z/RAR packages.
- **Safe Installer Execution:** verified silent-argument recipes for MSI, Inno Setup, NSIS and WiX Burn; unknown installers run interactively; single-instance mutex; UAC elevation only when required.
- **Post-Install Verification:** Windows uninstall-registry detection, version comparison and a duplicate-install guard.
- **Native Windows Client:** C++17 + wxWidgets 3.4 desktop app with portable x86/x64 builds, Online and Free/Local modes, and a controlled installer automation layer.
- **Accounts & Administration:** JWT authentication with rotating refresh tokens, quota/plans/payments/credit ledger, and an owner-only admin panel with mandatory TOTP.

---

## 🛠 Tech Stack

**Backend**
- **Framework:** FastAPI + Pydantic
- **Database:** SQLite (WAL, raw SQL repository layer; schema v10)
- **Worker:** DB-backed queue with leases, heartbeat and solution cache/refresh
- **Search Core:** Playwright, httpx, BeautifulSoup with a deterministic scorer
- **Auth & Security:** JWT (HS256), bcrypt passwords, opaque rotating refresh tokens, rate limits
- **AI Integration:** OpenAI-compatible API (GapGPT) for recommendation parsing

**Client**
- **Language / UI:** C++17, wxWidgets 3.4 (static, MSW)
- **Networking:** libcurl 8.11 + OpenSSL 3.0 (static, TLS 1.2+)
- **Build:** CMake + Ninja, MinGW-w64 (x86 and x64 portable builds)

---

## 🏗 Architecture Overview

1. **Native Client (Windows desktop):** wxWidgets UI, local download/extract/install engine, Online mode (backend-driven) and Free/Local mode (no account required).
2. **Backend V1 (FastAPI):** versioned REST API (`/api/v1`), authentication, catalog, jobs, recommendation, Decision Engine, billing and admin endpoints.
3. **Worker:** DB-backed job queue with leases/heartbeat, Playwright search pipeline and version-isolated solution cache.
4. **Data Layer:** SQLite (WAL) with migrations, solution cache and stable per-installation device identity.

Earlier Tauri/WebView2 and legacy clients are archived under `archive/obsolete-builds/`; the current client lives in `client/native`.

---

## ⚠️ Limitations & Roadmap

- Windows only (x86/x64 portable builds).
- Local release candidate for manual testing — **not yet ready for public release**: no production HTTPS endpoint is configured, binaries are unsigned, and Windows 7 SP1/8/8.1/11 plus ARM64 remain unverified.
- The payment provider is a sandbox/fake provider until a real gateway is selected.
- Roadmap: code signing, production deployment, broader OS-matrix verification and signed auto-updates.

---

## 🔗 Related

- [Nasb-Yar](https://github.com/m-Researcher-Dev/nasb-yar) — previous generation Windows installer (Young Khwarizmi Festival national award).

---

## 📄 License

This project is currently in development. License details will be announced upon the first stable release.

---
---

# دورج (Dorj) — فروشگاه هوشمند و نصب‌کننده خودکار نرم‌افزار

**دورج** (به معنای جعبه یا پکیج) نسل جدید و تکامل‌یافته‌ی **نصب‌یار** (برنده رتبه سوم کشوری جشنواره خوارزمی) است.

دورج فراتر از یک نصب‌کننده ساده، یک **فروشگاه هوشمند و مدیر پکیج** با معماری کلاینت-سرور برای ویندوز است: بک‌اند FastAPI تصمیم می‌گیرد چه چیزی نصب شود و کلاینت بومی ویندوز عملیات نصب را به‌صورت امن روی سیستم انجام می‌دهد.

*(توجه: این پروژه در حال توسعه فعال است. بک‌اند V1 و کلاینت بومی ویندوز پیاده‌سازی و تست شده‌اند؛ انتشار عمومی منوط به استقرار تولیدی، امضای دیجیتال و تأیید نسخه‌های مختلف ویندوز است.)*

## ✨ ویژگی‌های کلیدی (پیاده‌سازی‌شده)

- **کشف هوشمند:** پیشنهاد تک‌برنامه‌ای از درخواست فارسی/انگلیسی زبان طبیعی، تطبیق با کاتالوگ و جستجو در Soft98، P30Download و YasDownload.
- **نصب سرورمحور:** موتور تصمیم (Decision Engine) مراحل نصب را برنامه‌ریزی می‌کند و اقدام‌های مجاز را به کلاینت می‌فرستد؛ همراه با Checkpoint، تلاش مجدد محدود، توقف/ادامه و بازگشت.
- **دانلود و استخراج کنترل‌شده:** دانلود استریم قابل‌ادامه با فایل موقت `.part` و بررسی یکپارچگی؛ استخراج درون‌برنامه‌ای ZIP با محافظت در برابر Path Traversal/Symlink و محدودیت حجم؛ پشتیبانی اختیاری از 7z/RAR با ابزار خارجی.
- **اجرای امن نصب‌کننده:** دستورهای تأییدشده برای نصب بی‌صدا در MSI، Inno Setup، NSIS و WiX Burn؛ نصب‌کننده‌های ناشناخته به‌صورت تعاملی اجرا می‌شوند؛ قفل تک‌نمونه؛ درخواست UAC فقط در صورت نیاز.
- **تأیید پس از نصب:** تشخیص برنامه از رجیستری Uninstall ویندوز، مقایسه نسخه و جلوگیری از نصب تکراری.
- **کلاینت بومی ویندوز:** اپلیکیشن C++17 + wxWidgets 3.4 با بیلدهای پرتابل x86/x64، حالت‌های Online و Free/Local و لایه اتوماسیون کنترل‌شده نصب‌کننده.
- **حساب کاربری و مدیریت:** احراز هویت JWT با Refresh Token چرخشی، سهمیه/طرح‌ها/پرداخت/دفتر اعتبار و پنل ادمین مخصوص مالک با TOTP اجباری.

## 🛠 تکنولوژی‌ها

**بک‌اند**
- **فریمورک:** FastAPI + Pydantic
- **دیتابیس:** SQLite (حالت WAL، لایه Repository با SQL خام؛ اسکیما نسخه ۱۰)
- **Worker:** صف مبتنی بر دیتابیس با Lease، Heartbeat و کش/به‌روزرسانی راه‌حل
- **هسته جستجو:** Playwright، httpx، BeautifulSoup با امتیازدهی قطعی
- **احراز هویت و امنیت:** JWT (HS256)، رمز عبور bcrypt، Refresh Token چرخشی، محدودیت نرخ درخواست
- **هوش مصنوعی:** API سازگار با OpenAI (GapGPT) برای تحلیل پیشنهاد

**کلاینت**
- **زبان / رابط کاربری:** C++17، wxWidgets 3.4 (استاتیک، MSW)
- **شبکه:** libcurl 8.11 + OpenSSL 3.0 (استاتیک، TLS 1.2+)
- **بیلد:** CMake + Ninja، MinGW-w64 (بیلد پرتابل x86 و x64)

## 🏗 معماری کلی

1. **کلاینت بومی (ویندوز):** رابط wxWidgets، موتور محلی دانلود/استخراج/نصب، حالت Online (سرورمحور) و حالت Free/Local (بدون نیاز به حساب).
2. **بک‌اند V1 (FastAPI):** REST API نسخه‌دار (`/api/v1`)، احراز هویت، کاتالوگ، کارها، پیشنهاد، Decision Engine، پرداخت و مدیریت.
3. **Worker:** صف کار مبتنی بر دیتابیس با Lease/Heartbeat، خط لوله جستجوی Playwright و کش راه‌حل نسخه‌محور.
4. **لایه داده:** SQLite (WAL) با Migration، کش راه‌حل و شناسه پایدار نصب دستگاه.

کلاینت‌های قدیمی Tauri/WebView2 و نسخه‌های Legacy در `archive/obsolete-builds/` بایگانی شده‌اند؛ کلاینت فعلی در `client/native` قرار دارد.

## ⚠️ محدودیت‌ها و چشم‌انداز

- فقط ویندوز (بیلد پرتابل x86/x64).
- نسخه کاندید انتشار محلی برای تست دستی — **هنوز آماده انتشار عمومی نیست**: آدرس HTTPS تولیدی تنظیم نشده، باینری‌ها امضا نشده‌اند و ویندوز 7 SP1/8/8.1/11 و ARM64 تأیید نشده‌اند.
- ارائه‌دهنده پرداخت تا انتخاب درگاه واقعی، یک ارائه‌دهنده آزمایشی (fake) است.
- چشم‌انداز: امضای کد، استقرار تولیدی، تأیید نسخه‌های بیشتر ویندوز و به‌روزرسانی خودکار امضاشده.

## 🔗 مرتبط

- [نصب‌یار (Nasb-Yar)](https://github.com/m-Researcher-Dev/nasb-yar) — نسل قبلی نصب‌کننده ویندوز (برنده رتبه کشوری جشنواره جوان خوارزمی).

## 📄 مجوز

این پروژه در حال توسعه است. جزئیات مجوز در اولین نسخه پایدار اعلام خواهد شد.
