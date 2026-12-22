# Mahendran J — Profile, Utilities Support & Private Client Payments

A clean, modern static website combining **16+ years of C++ / Windows / Data Recovery engineering** with **Gemini AI Websites, Chatbots & Booking Agents** — using a high-trust **Intro First → Scope & Quote → Private Invoice** workflow, plus a **Buy Me a Coffee** section supporting your free utilities and browser extensions.

## Files Included
- [index.html](file:///c:/Users/mahen/OneDrive/Business/My%20Profile%20-%20Page/index.html) — Main public profile, **How We Work** 4-step workflow, dual service tracks (**AI Websites, Chatbots & Agents** + **C++ / Windows & Data Recovery**) that pre-fill the inquiry form, shipped products, **Buy Me a Coffee / Support Free Utilities & Extensions**, and contact/intake form.
- [pay.html](file:///c:/Users/mahen/OneDrive/Business/My%20Profile%20-%20Page/pay.html) — Dedicated private **Client Payments & Invoices** page (`noindex, nofollow`) with **UPI / QR**, **Razorpay**, **Stripe**, **PayPal / Buy Me a Coffee**, and **Fiverr** escrow.
- [demo-booking-bot.html](file:///c:/Users/mahen/OneDrive/Business/My%20Profile%20-%20Page/demo-booking-bot.html) — Interactive **AI Booking & Support Chatbot Demo** (Consulting, Dental Clinic, Salon presets) for your portfolio and Fiverr gallery.
- [fiverr_ai_websites_chatbots_mahendran.jpg](file:///c:/Users/mahen/OneDrive/Business/My%20Profile%20-%20Page/fiverr_ai_websites_chatbots_mahendran.jpg) — Fiverr gig thumbnail used inside the Projects grid.

## Pre-Filled Invoice Links (Bonus Tip)
After finalizing a project scope with a client, send them a direct link to `pay.html` with query parameters:

- `pay.html?amount=9500&currency=INR&note=AI%20Chatbot%20Deposit`
- `pay.html?amount=375&currency=USD&note=Website%20MVP%20Milestone%201&tab=stripe`
- `pay.html?amount=2000&currency=INR&note=C%2B%2B%20Consultation&tab=upi`

## 1. Update Your Real Links
Update the `CONFIG` block near the bottom of **both** `index.html` (`buyMeACoffeeUrl`, `fiverrGigUrl`) and `pay.html` (`upiId`, `razorpayPaymentUrl`, `stripePaymentUrl`, `paypalBaseUrl`, `buyMeACoffeeUrl`, `fiverrGigUrl`), then set `showSetupBanner: false`.

## 2. Host for Free (2 Minutes)
Drag-and-drop this folder into **Netlify Drop** (`app.netlify.com/drop`), or push to **GitHub Pages / Cloudflare Pages / Vercel** as a static site (no build command needed).
