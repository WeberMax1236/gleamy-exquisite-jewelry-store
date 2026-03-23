# Gleamy Exquisite Jewelry Store — Project Analysis & Security Report

**Date:** February 21, 2025  
**Scope:** Full project analysis and virus/malicious code review

---

## 1. Project Overview

### 1.1 What It Is

- **Name:** Gleamy (from `systemDetails()` in `app/Http/Helpers/helpers.php`).
- **Type:** Laravel 9.x PHP e‑commerce web application for a jewelry store.
- **Reported versions:** `1.9.5` / build `1.7.1` (from helpers).

### 1.2 Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | Laravel 9.x, PHP ^8.0.2 |
| Payments | Stripe, Razorpay, CoinGate, PayPal, Paystack, Flutterwave, Paytm, Perfect Money, Instamojo, Coinbase Commerce, CoinPayments, Voguepay |
| Email/SMS | PHPMailer, Twilio |
| Images | Intervention Image |
| Content | HTML Purifier (ezyang/htmlpurifier) |
| Dev tools | Laravel Debugbar, Query Detector, Faker, PHPUnit |

### 1.3 Main Features

- **Frontend:** Shop, product catalog, categories, cart, checkout, custom orders, blog, contact, newsletter, cookie policy.
- **User area:** Registration/login, 2FA, profile, deposits, orders, custom orders, support tickets, transactions.
- **Admin:** Dashboard, user management, categories/products, orders & custom orders, coupons, subscribers, payment gateways (auto/manual), deposits, reports, support tickets, languages, general/notification settings, extensions, SEO, frontend sections, page builder.

### 1.4 Directory Layout (High Level)

- `app/` — Application code (Controllers, Models, Lib, Traits, Rules, Notify, Http).
- `config/` — Laravel and app config (includes custom `timezone.php`).
- `routes/` — `web.php`, `admin.php`, `user.php`.
- `resources/views/` — Blade templates (admin, user, templates).
- `public/` — Entry point, assets (JS/CSS/images), `.htaccess`.
- `storage/`, `bootstrap/` — Laravel standard.
- `vendor/` — Composer dependencies (not audited in detail; only app code reviewed for malware).

---

## 2. Virus / Malicious Code Check

### 2.1 Summary

- **No virus or backdoor code was found** in application code (`app/`, `resources/`, `routes/`, `config/`).
- **No obfuscated or encoded payloads** (e.g. `gzinflate`, `base64_decode` of user input, `eval` of request data, suspicious `chr()` chains) were found in app code.
- Findings below are **security hardening and correctness issues**, not malware.

### 2.2 Dangerous Patterns Searched (App Code Only)

| Pattern | In app/ | Notes |
|--------|--------|--------|
| `eval(`, `base64_decode(`, `shell_exec(`, `passthru(`, `system(`, `exec(`, `proc_open(`, `assert(` (code execution) | No | Only in `vendor/` (Symfony, etc.). |
| `unserialize(` on user input | No | Not used on request data in app. |
| Obfuscation (`\xNN`, `gzinflate`, `str_rot13`, etc.) | No | Only normal use (e.g. TOTP in `GoogleAuthenticator`). |
| Raw `$_GET` / `$_POST` / `$_REQUEST` | Yes | Used in payment IPN callbacks and one frontend reference (see below). |

### 2.3 External / License Call

- **`getTemplates()` in `app/Http/Helpers/helpers.php`**  
  - Sends `purchasecode` (from `env("PURCHASECODE")`) and a website identifier to `https://license.wstacks.com/updates/templates/...`.  
  - This is a **license/update check** for templates, not malicious; ensure you are comfortable with this domain and data sent.

### 2.4 Entry Point — `public/index.php`

- **Issue (fixed):** Paths previously pointed to an **`application`** directory inside `public/`, which does not exist in this project. They were updated to standard Laravel paths:
  - `__DIR__.'/../storage/framework/maintenance.php'`
  - `__DIR__.'/../vendor/autoload.php'`
  - `__DIR__.'/../bootstrap/app.php'`
- The app should now load correctly when the document root is `public/`.

### 2.5 PHP in Public Assets

- **`public/assets/templates/basic/css/color.php`**  
  - Serves dynamic CSS using `$_GET['color']`.  
  - `checkhexcolor()` exists but **is not used** before `hex2rgb($color)`; invalid input can cause undefined or wrong values.  
  - Output is CSS (HSL), so impact is limited, but **validate and sanitize** (e.g. use `checkhexcolor()`) and ensure no injection into styles.

### 2.6 JavaScript

- **`resources/views/admin/partials/sidenav.blade.php`**  
  - Uses `eval($(".active").offset().top - 320)` for scroll position.  
  - **Not user-controlled** (fixed expression). Low risk; replacing with a simple numeric expression would avoid `eval()`.

---

## 3. Security-Related Findings (Not Malware)

### 3.1 Payment Gateway IPN / Callbacks

- Several gateway controllers use **raw `$_POST`** (e.g. Perfect Money, Paytm, PayPal, Instamojo) for IPN verification.
- **Behavior:** They validate using hashes/checksums and compare amounts/ids; this is common for IPN.
- **Recommendation:** Where possible, prefer Laravel `Request` and validated inputs; ensure no `$_POST` value is used in includes, `eval`, or file paths. No such misuse was found.

### 3.2 Referral / GET Parameter

- **`SiteController::index()`** uses `$reference = @$_GET['reference'];` and stores it in session.
- Used for referral tracking. **Recommendation:** Validate/sanitize (e.g. alphanumeric length limit) before storing.

### 3.3 File Uploads

- **FileManager** uses `getClientOriginalExtension()` for both image detection and saved filename. Client can spoof extension; for **images**, `Intervention\Image::make()` provides some protection by failing on non-image content.
- **Support tickets:** Attachments restricted to `jpg, png, jpeg, pdf, doc, docx` in `SupportTicketManager`.
- **Custom order images:** Validated with `FileTypeValidate(['jpg', 'jpeg', 'png'])` and `'image'` rule.
- **Recommendation:** Where applicable, validate MIME type server-side and consider a strict extension allowlist for non-image uploads; keep uploads outside web root or serve via controller.

### 3.4 IP Detection

- **`getRealIP()` in helpers** reads several `$_SERVER` headers (`HTTP_X_FORWARDED_FOR`, etc.). Headers can be spoofed if the app is not behind a trusted proxy.
- **Recommendation:** Use Laravel’s `Request::ip()` and trusted proxies configuration; only trust proxy headers when behind a known proxy.

---

## 4. Recommendations Summary

| Priority | Item | Action |
|----------|------|--------|
| Done | `public/index.php` paths | Updated to standard Laravel paths (`../vendor`, `../bootstrap/app.php`, `../storage`). |
| Medium | Payment IPN | Prefer `Request` and validated fields; avoid using raw superglobals in new code. |
| Medium | `color.php` | Validate `$_GET['color']` with `checkhexcolor()` (or equivalent) before use. |
| Low | Referral `reference` | Validate/sanitize before session store. |
| Low | Admin sidenav | Replace `eval()` with a direct numeric expression. |
| General | License call | Confirm `license.wstacks.com` and env `PURCHASECODE` are acceptable for your use. |

---

## 5. Conclusion

- The **application code shows no signs of viruses, backdoors, or malicious payloads**.
- The project is a **legitimate Laravel e‑commerce application** (jewelry store) with multiple payment gateways, user and admin areas, and template/license checks.
- The main corrective action is fixing **`public/index.php`** so it loads the framework from the correct paths; the rest are security and maintainability improvements.

All new documentation has been placed in the **`docs`** folder as requested.
