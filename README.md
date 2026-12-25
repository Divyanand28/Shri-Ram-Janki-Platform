# Shri Ram Janki
### A bilingual Vedic astrology platform for web and Android

[Open the website](https://shri-ram-janki.vercel.app) · [Generate a Kundli](https://shri-ram-janki.vercel.app/astrology/kundli) · [Explore the Panchang](https://shri-ram-janki.vercel.app/panchang)

My father has practised Vedic astrology for four decades in Ayodhya. When I started building tools for his work, I had a very specific question. Could he prepare a birth chart on a phone, read it in Hindi and hand someone a printed copy without entering the same details twice?

That question shaped the platform I built for **Shri Ram Janki Vaidik Jyotish Seva Sansthan**. It brings chart calculations, a daily calendar and free phone consultation requests into one place. The Android app carries its calculation tools on the device so they also work away from a reliable connection.

## Try a chart without using personal details

1. Open [Kundli](https://shri-ram-janki.vercel.app/astrology/kundli) and enter **Sample**, **1 January 2000**, **12:10 PM**.
2. Choose **Ayodhya, Uttar Pradesh, India** from the place suggestions. Keep the default calculation settings.
3. Generate the chart. Switch between Lagna and Navamsha, then open the PDF to compare the charts side by side.

You can explore the calculators without an account. Please reserve the callback form for genuine requests, as it reaches the team directly.

## What I worked on

| Area | Implementation |
| --- | --- |
| Chart generation | Integrated the calculation engine with location and time-zone selection, divisional charts, Dasha periods and printable reports. |
| Hindi and English | Adapted chart labels, form prompts and reports for both languages. |
| Offline Android | Packaged the interface, calculation code, fonts and city data inside the app. |
| Daily readings | Kept one [Rashifal](https://shri-ram-janki.vercel.app/astrology/rashifal) for each sign and Indian calendar date across web and Android. |
| Free consultations | Connected a callback request to a private dashboard where the team can review and follow up by phone. |

**Developed by [Divyanand Pandey](https://github.com/Divyanand28)** · B.Tech Computer Science and Engineering, MMMUT Gorakhpur

This public repository documents the project. The application source is maintained privately.
