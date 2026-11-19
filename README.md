# Dorj (دورج) — Smart App Store & Auto-Installer

**Dorj** (درج — meaning "box" or "package") is the next-generation evolution of **Nasb-Yar**, the nationally awarded Windows software installer. 

Moving beyond a simple installer, Dorj is designed as a comprehensive, client-server based **Smart App Store and Package Manager** for Windows. It aims to discover, install, bundle, and manage Windows applications seamlessly, providing a modern and secure experience for users.

*(Note: This project is currently in active development.)*

---

## ✨ Vision & Key Features

Dorj is built to solve the fragmentation of software installation and management on Windows. 

- **Intelligent Discovery:** Search and discover applications using natural language (Persian/English) powered by AI.
- **Automated Installation:** Download, extract, and silently install software across various formats (EXE, MSI, ZIP, 7z, RAR).
- **Hardware-Aware Selection:** Automatically detects system specifications (GPU, CPU, RAM) and reads the Windows Registry to select the most compatible software version.
- **Comprehensive Management:** View, manage, and uninstall installed applications from a unified interface.
- **AI-Assisted Bundling:** Generate and apply custom scripts for software configuration or specific package requirements.
- **High-Speed Downloading:** Multi-threaded, chunk-based downloading for large packages.

---

## 🛠 Tech Stack

Dorj is built with a modern, decoupled client-server architecture:

**Backend:**
- **Framework:** FastAPI (Python)
- **Database:** SQLite (managed via SQLAlchemy)
- **Authentication:** JWT (JSON Web Tokens)
- **System Integration:** Windows Registry (`winreg`), `psutil`, `PyAutoGUI`, `pywinauto`, `Selenium` (for web automation)
- **AI Integration:** OpenAI-compatible APIs

**Frontend:**
- **Framework:** React
- **Build Tool:** Vite
- **Language:** TypeScript

---

## 🏗 Architecture Overview

Dorj operates on a robust API-driven architecture, separating the core logic from the user interface:

1. **Client (Frontend):** A React/TypeScript web interface that communicates with the backend via REST APIs. Provides a seamless UI for discovering and managing apps.
2. **Core Server (Backend):** A FastAPI application that handles business logic, database operations, file processing, and system-level automation. 
3. **Database:** SQLAlchemy ORM mapping to a local SQLite database for persistent storage of user data, app catalogs, and installation history.
4. **Automation Engine:** A secure execution layer handling downloads, extractions, and silent installations.

---

## ⚠️ Limitations & Roadmap
- Currently targeting the **Windows** platform.
- Automated installation success rate is highly dependent on standard installer configurations (aiming for ~80%+ of single-file applications).
- Future updates will include advanced bundling features, extended AI capabilities, and potentially multi-platform support.

---

## 📄 License
This project is currently in development. License details will be announced upon the first stable release.

---
# دورج (Dorj) — فروشگاه هوشمند و نصب‌کننده خودکار نرم‌افزار

**دورج** (به معنای جعبه یا پکیج) نسل جدید و تکامل‌یافته‌ی **نصب‌یار** (برنده رتبه سوم کشوری جشنواره خوارزمی) است. 

دورج فراتر از یک نصب‌کننده ساده، به عنوان یک **فروشگاه هوشمند و مدیر پکیج** با معماری کلاینت-سرور برای ویندوز طراحی شده است. هدف این پروژه، کشف، نصب، مدیریت و یکپارچه‌سازی نرم‌افزارهای ویندوز با تجربه‌ای مدرن و امن است.

*(توجه: این پروژه در حال حاضر در مرحله توسعه فعال قرار دارد.)*

## ✨ چشم‌انداز و ویژگی‌های کلیدی

- **کشف هوشمند:** جستجو و کشف برنامه‌ها با استفاده از زبان طبیعی (فارسی/انگلیسی) به کمک هوش مصنوعی.
- **نصب کاملاً خودکار:** دانلود، استخراج و نصب بی‌صدا (Silent Install) نرم‌افزارها در فرمت‌های مختلف (EXE, MSI, ZIP, 7z, RAR).
- **انتخاب سازگار با سخت‌افزار:** تشخیص خودکار مشخصات سیستم و خواندن رجیستری ویندوز برای انتخاب بهترین نسخه سازگار.
- **مدیریت جامع:** مشاهده، مدیریت و حذف (Uninstall) نرم‌افزارهای نصب‌شده از یک رابط کاربری یکپارچه.
- **دانلود پرسرعت:** دانلود چندنخی (Multi-threaded) و مبتنی بر Chunk برای پکیج‌های حجیم.

## 🛠 تکنولوژی‌ها

**بک‌اند:**
- **فریمورک:** FastAPI (Python)
- **دیتابیس:** SQLite (مدیریت شده با SQLAlchemy)
- **احراز هویت:** JWT
- **یکپارچه‌سازی با سیستم:** Windows Registry (`winreg`), `psutil`, `PyAutoGUI`, `pywinauto`, `Selenium`
- **هوش مصنوعی:** APIهای سازگار با OpenAI

**فرانت‌اند:**
- **فریمورک:** React
- **ابزار بیلد:** Vite
- **زبان:** TypeScript

## 🏗 معماری کلی

دورج بر پایه یک معماری مدرن و مبتنی بر API بنا شده است:
1. **کلاینت:** یک رابط کاربری وب مبتنی بر React که از طریق REST API با بک‌اند ارتباط برقرار می‌کند.
2. **سرور اصلی:** اپلیکیشن FastAPI که منطق تجاری، عملیات دیتابیس و اتوماسیون سطح سیستم را مدیریت می‌کند.
3. **دیتابیس:** لایه ORM مبتنی بر SQLAlchemy روی SQLite برای ذخیره‌سازی پایدار.
4. **موتور اتوماسیون:** لایه اجرایی امن برای مدیریت دانلود، استخراج و نصب بی‌صدا.

## ⚠️ محدودیت‌ها و چشم‌انداز
- در حال حاضر فقط برای سیستم‌عامل **ویندوز** توسعه می‌یابد.
- نرخ موفقیت نصب خودکار به پیکربندی استاندارد نصب‌کننده‌ها بستگی دارد (هدف‌گذاری روی ۸۰٪+ برنامه‌های تک‌فایله).
- آپدیت‌های آینده شامل قابلیت‌های پیشرفته بسته‌بندی، قابلیت‌های گسترده‌تر هوش مصنوعی و احتمالاً پشتیبانی از چند پلتفرم خواهد بود.

## 📄 مجوز
این پروژه در حال توسعه است. جزئیات مجوز در اولین نسخه پایدار اعلام خواهد شد.
