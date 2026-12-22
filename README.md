# Dynamic Full Stack Developer Portfolio & GSAP Showcase

This repository contains the **Dynamic Full Stack Developer Portfolio** (`index.html`) for **Anuj Lokari**, powered by GSAP, ScrollTrigger, Lenis smooth scroll, and Supabase Email OTP Verification.

---

## 🚀 Quick Start / How to Run

You can open either file directly in any modern browser:

- **Portfolio Website (Default Entrypoint)**: Open [`index.html`](./index.html)
- **Resume Page**: Open [`resume.html`](./resume.html)

Or run a local static server:
```bash
python -m http.server 8000
```
*(Use `python3` on macOS/Linux.)*

Then visit:
- Portfolio: `http://localhost:8000/` or `http://localhost:8000/index.html`

> **Note**: Both pages include a sleek floating switcher badge in the top-right corner allowing 1-click toggling between the **Original GSAP Showcase** and the **Full Stack Developer Portfolio**.

---

## 🛠 What Was Done

### Phase 1: In-Depth Analysis of the Workspace Files
The source files consisted of `Gsap X Webflow.html` and the `Gsap X Webflow_files` asset directory containing:
- **GSAP Animation Suite**: Core GSAP, ScrollTrigger, SplitText, ScrollSmoother, Flip, ScrollToPlugin, InertiaPlugin, ScrambleTextPlugin, Observer, Draggable, MotionPathPlugin, MotionPathHelper.
- **Smooth Scroll**: Lenis smooth scroll engine synced to GSAP ticker.
- **31 Visual Assets**: High-resolution AVIF cutouts, layered shadow passes, sky textures, runner sequences, and typography SVGs.
- **Issue Discovered**: The raw HTML was serialized from a live Chrome browser session, containing:
  - 113 DOM nodes with stale `aria-hidden="true"` generated mid-animation by SplitText.
  - Browser extension debris (`#volume-booster-visusalizer`, hidden textareas, audio outputs).
  - Remotely linked fonts and remote videos that would stall if offline.
  - Dynamic overlay proxies injected by Draggable that caused duplicate items in 3D perspective carousels.

### Phase 2: Pristine Recreation of the Original Website (`original.html`)
- **Offline Self-Containment**: Downloaded `WorkSans` (Regular, Medium, SemiBold) and `Anton-Regular` woff2 fonts locally into `Gsap X Webflow_files/`, with Google Fonts fallback.
- **Local Video Integration**: Downloaded the high-res `running.mp4` video locally into `Gsap X Webflow_files/`.
- **DOM Sanitization**: Reconstructed pure string nodes for all SplitText targets (`hero` title, `par` subtext, buttons, `videogrow` title, and text effects triggers).
- **Inertia & Slider Fixes**: Removed stale draggable overlay proxies and reset slide states so 3D cylinder and loop slider calculations run smoothly on startup.
- **Navigation Bar**: Section selector powered by GSAP `Flip` to glide the highlight indicator between tabs (`Flip`, `Scroll Trigger`, `Slider`, `Inertia`, `Text Effects`, `Marquee`).

### Phase 3: Personalized Portfolio (`index.html`)
The website is customized section-by-section for **Anuj Lokari** (Full Stack Developer & BCA Student):

| Section | Feature | Description |
| :--- | :--- | :--- |
| **Top Nav** | Brand Header | **ANUJ LOKARI // FULL STACK DEV** badge |
| **Hero (`#hero`)** | Kinetic Tech Strips | *"Turning Ideas into..."* hero with split-character animations and moving tech icon strips |
| **About (`#flower-track`)** | About Me | Interactive animated showcase introducing Anuj Lokari |
| **Projects (`#flip`)** | Selected Projects | Interactive project cards with hover and GSAP animations |
| **Journey (`#scrolltrigger`)** | **MY JOURNEY ↗** (Career Chronicle) | Winding-road GSAP MotionPath timeline: School (2022) → Government Sardar PU College (2022–2024) → BCA, Jain College (2024–2027) → Web Dev Journey → Projects (AI Resume Screener & ATS, Student Management System, Portfolio, ResQFood AI) → Ongoing Internship (San Web Technology) → Future Vision |
| **Services (`#services`)** | **MY SERVICES ↗** | *"What I can build for you."* — 5 custom-illustrated comic cards: **Web Development**, **Full-Stack Solutions**, **Frontend Development**, **Database Integration**, and **Custom Web Applications** |
| **Contact (`#contact`)** | **GET IN TOUCH / LET'S CONNECT** | Social links (**Instagram** `@anujjjj._05`, **LinkedIn** `/in/anuj-lokari`, **GitHub** `/Anuj-lokari`) + interactive mascot contact form secured with **Supabase Email OTP Verification** (with existing EmailJS code preserved as fallback) |
| **Ecosystem (`#marquee`)** | Dual-Direction Marquee | Continuous dual-flow technology banner |
| **Footer** | Signature Logo | Animated **ANUJ LOKARI** SVG wordmark |

---

## 🔐 Contact Form: Supabase Email OTP Verification

The **LET'S CONNECT** form (`#cloud-watch-contact-form`) uses three deployed **Supabase Edge Functions** (`send-otp`, `verify-otp`, `submit-contact`) backed by Postgres tables (`public.email_otps`, `public.contact_messages`) with Row Level Security (RLS) enabled:

1. **Send OTP** (`POST /functions/v1/send-otp`): Validates email, enforces a 60-second resend cooldown, stores an HMAC-SHA256 hashed 6-digit OTP (5-min expiry), and delivers it via Resend.
2. **Verify Email** (`POST /functions/v1/verify-otp`): Verifies the OTP with constant-time comparison (max 5 attempts) and atomically generates a **single-use 32-byte bearer token** (stores only its SHA-256 hash + 10-min expiry).
3. **Submit Contact** (`POST /functions/v1/submit-contact`): Validates `name`, `email`, `subject`, `message`, and `verificationToken`; calls the `service_role`-only RPC `public.submit_verified_contact` to consume the token and insert into `public.contact_messages`.

> **Note:** Only the public `sb_publishable_...` key is used in `index.html`. Existing EmailJS code remains intact behind the `window.USE_SUPABASE_OTP` flag (`true` by default). During Resend sandbox testing, OTP delivery is restricted to the configured `OTP_TEST_EMAIL`.

---

## 📂 File Architecture
```
Dynamic-Portfolio-Website-/
├── index.html                   # Personalized Full Stack Developer Portfolio (Anuj Lokari)
├── resume.html                  # Resume placeholder page (Anuj Lokari)
├── Gsap X Webflow_files/        # Local styles, scripts, fonts, and referenced AVIF assets
│   ├── gsap.min.js              # GSAP Core
│   ├── ScrollTrigger.min.js     # ScrollTrigger plugin
│   ├── SplitText.min.js         # SplitText plugin
│   ├── Flip.min.js              # Flip plugin
│   ├── InertiaPlugin.min.js     # InertiaPlugin
│   ├── Draggable.min.js         # Draggable plugin
│   ├── ScrambleTextPlugin.min.js# ScrambleText plugin
│   ├── lenis.min.js             # Lenis smooth scroll
│   ├── Anton-Regular.woff2      # Local Anton heading font
│   ├── WorkSans-*.woff2         # Local Work Sans body fonts
│   └── *.avif                   # Referenced sky/cutout/shadow assets
├── assets/                      # Favicons, OG image, and tech icons
├── Project Images/              # Background textures and mascot/project images
└── README.md                    # Project documentation
```

