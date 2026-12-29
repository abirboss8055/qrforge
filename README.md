# QRForge

A 100% client-side, zero-upload branded QR code and vCard studio. Generate permanent static QR codes for links, WhatsApp, Wi-Fi, and contacts with custom dot patterns, center logos, live contrast checks, and print-ready exports.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-UI-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Privacy](https://img.shields.io/badge/Processing-100%25_Client--Side-10B981?style=flat-square)

**Live Application:** [https://heyabir.bro.bd/qrforge/](https://heyabir.bro.bd/qrforge/)

---

## Overview

Most free QR code generators either lock downloads behind sign-ups, add watermarks, or route links through expiring dynamic redirects. **QRForge** builds 100% static, permanent QR codes directly in the browser with zero backend calls—ideal for product packaging, hangtags, business cards, and client sites.

## Key Features

* **5 Static Payload Modes:**
  * **URL / Link:** Direct static links with zero third-party tracking.
  * **WhatsApp:** Click-to-chat `wa.me` links with optional pre-filled messages.
  * **vCard 3.0:** Complete digital contact cards (name, brand, role, phone, email, website, address).
  * **Wi-Fi:** Instant network login codes supporting WPA/WPA2/WPA3, WEP, open, and hidden networks.
  * **Plain Text:** Coupons, notes, or custom strings.
* **Custom Brand Styling:** 6 dot patterns (`Rounded`, `Circular Dots`, `Classy`, `Classy Rounded`, `Extra Rounded`, `Sharp Square`), custom corner frames, solid or linear gradient fills, transparent background mode, and 1-click color presets.
* **Center Logo Support:** Upload PNG, SVG, JPG, or WebP logos with size and padding controls. Automatically elevates Error Correction to **High (30%)** for reliable scanning.
* **Live Contrast Guard:** Calculates foreground-to-background luminance ratios in real time and warns when low-contrast palettes may fail on phone cameras.
* **Print-Ready Exports:** Download at **512px**, **1024px**, or **2048px** in **PNG**, **SVG**, or **WebP**, or copy the PNG directly to your clipboard.

## Repository Structure

```text
qrforge/
├── index.html      # Complete single-file application (Tailwind CSS + Vanilla JS + qr-code-styling)
└── README.md       # Project documentation
