# Heepa Restaurant POS — Web Security Audit & Remediation

Defensive web security and HTTP header audit of the live Cloudflare-hosted **Heepa Restaurant POS** distribution website ([heepa.in](https://heepa.in)), conducted by **Uday Gowda M**, including full remediation and live production verification.

> **Scope Statement:** This assessment was a strictly defensive review of HTTP traffic and response headers captured from my own production property (`heepa.in` / formerly `heepa.udayu0794.workers.dev`). No destructive testing, active exploitation, or unauthorized scanning was performed.

## Executive Summary

| Metric | Result | 
| ----- | ----- | 
| **Target Site** | `https://heepa.in` *(migrated from `heepa.udayu0794.workers.dev`, now disabled)* | 
| **Installer Endpoint** | `https://downloads.heepa.in/Heepa-Restaurant-POS-Setup-v0.1.0.exe` *(29.8 MB)* | 
| **Audit Date** | 21 December 2026 | 
| **Remediation Verified** | 28 December 2026 | 
| **Tooling** | Burp Suite Proxy Intercept (Chromium / Chrome 159.0.0.0 on Windows), `curl.exe` | 
| **Initial False Positives Triaged** | 4 *(3rd-party Google Fonts, collapsed headers, Tailwind CSS tokens, Chrome Safe Browsing `key=dummytoken`)* | 
| **Confirmed Findings** | **9** (`0` Critical/High · `2` Medium · `4` Low · `3` Informational) | 
| **Security Header Coverage** | **0/6** (Before) → **6/6** (After, verified live on `https://heepa.in`) | 

## Verified Findings & Remediation Status

| ID | Severity | Finding | Remediation Applied | Status | 
| ----- | ----- | ----- | ----- | ----- | 
| **F-01** | Medium | Missing `Content-Security-Policy` (CSP) | Added strict `'self'` CSP with `object-src 'none'`, `frame-ancestors 'none'`, `base-uri 'self'`, `form-action 'self'` | Fixed & Verified | 
| **F-02** | Medium | Missing `Strict-Transport-Security` (HSTS) | Enabled `max-age=31536000; includeSubDomains; preload` | Fixed & Verified | 
| **F-03** | Low | Missing Clickjacking Protection | Added `X-Frame-Options: DENY` and CSP `frame-ancestors 'none'` | Fixed & Verified | 
| **F-04** | Low | Missing `X-Content-Type-Options` | Added `X-Content-Type-Options: nosniff` globally | Fixed & Verified | 
| **F-05** | Low | Missing `Referrer-Policy` & `Permissions-Policy` | Added `strict-origin-when-cross-origin` and disabled `camera`, `microphone`, `geolocation`, `payment` | Fixed & Verified | 
| **F-06** | Low | Direct Public Cloudflare R2 `.r2.dev` URL | Routed installer through custom domain `https://downloads.heepa.in` (TLS 1.2+) and disabled raw `.r2.dev` subdomain | Fixed & Verified | 
| **F-07** | Info | Missing `charset=utf-8` on Content-Type | Noted for optional Worker response wrapper | Accepted / Backlog | 
| **F-08** | Info | Suboptimal Caching on Hashed Assets | Configured `Cache-Control: public, max-age=31536000, immutable` on `/assets/*` in `_headers` | Fixed | 
| **F-09** | Info | External Google Fonts Dependency | Self-hosted fonts locally via Fontsource; removed external Google Fonts `<link>` tags and tightened CSP | Fixed & Verified | 

## Before vs. After — Live Header Verification

Verified directly against production on **28 December 2026** via `curl.exe -sI https://heepa.in`:

```
HTTP/1.1 200 OK
Server: cloudflare
CF-Cache-Status: HIT
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
content-security-policy: default-src 'self'; script-src 'self'; style-src 'self'; font-src 'self'; img-src 'self' data:; connect-src 'self'; object-src 'none'; frame-ancestors 'none'; base-uri 'self'; form-action 'self';
permissions-policy: camera=(), microphone=(), geolocation=(), payment=()
referrer-policy: strict-origin-when-cross-origin
x-content-type-options: nosniff
x-frame-options: DENY

```

Additional hardening completed:

* Disabled the default `heepa.udayu0794.workers.dev` production route so traffic resolves strictly to `https://heepa.in`.

* Disabled the raw `.r2.dev` Public Development URL in favor of `https://downloads.heepa.in`.

* Verified `robots.txt`, `sitemap.xml`, and `llms.txt` deployed cleanly with zero external `.r2.dev` references.

* Submitted `https://heepa.in/sitemap.xml` to both **Google Search Console** and **Bing Webmaster Tools**.

## Repository Structure

```
heepa-web-security-audit/
├── README.md                              # Audit summary, remediation matrix, live verification
├── report/
│   └── Heepa-Security-Audit-Report.pdf    # Full defensive audit report (5 pages)
├── fixes/
│   └── _headers                           # Deployed Cloudflare security headers config
└── evidence/
    └── headers-after-fix.png              # Live curl.exe -sI https://heepa.in verification

```

## Remaining Manual Checks (Continuous Hardening)

* Inspect R2 download headers (`HEAD https://downloads.heepa.in/Heepa-Restaurant-POS-Setup-v0.1.0.exe`) to confirm `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`.

* Publish the installer SHA-256 checksum on the download modal and adopt Authenticode code signing prior to wide commercial release.

**Author:** Uday Gowda M · [heepa.in](https://heepa.in) · [GitHub](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FUDAY0794)
