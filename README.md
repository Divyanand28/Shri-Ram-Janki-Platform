# Shri Ram Janki
### A bilingual Vedic astrology platform for web and Android

[Open the website](https://shri-ram-janki.vercel.app) · [Generate a Kundli](https://shri-ram-janki.vercel.app/astrology/kundli) · [Explore the Panchang](https://shri-ram-janki.vercel.app/panchang) · [Architecture and setup](docs/architecture.md)

My father has practised Vedic astrology for four decades in Ayodhya. When I started building tools for his work, I had a very specific question. Could he prepare a birth chart on a phone, read it in Hindi and hand someone a printed copy without entering the same details twice?

That question shaped the platform I built for **Shri Ram Janki Vaidik Jyotish Seva Sansthan**. It brings chart calculations, a daily calendar and free phone consultation requests into one place. The Android app carries its calculation tools on the device so they also work away from a reliable connection.

![Hindi homepage with shortcuts for Panchang, Kundli, Rashifal and matching](media/home.webp)

*Hindi homepage from an earlier web build. The main button has since changed to Generate Kundli.*

## Try a chart without using personal details

1. Open [Kundli](https://shri-ram-janki.vercel.app/astrology/kundli) and enter **Sample**, **1 January 2000**, **12:10 PM**.
2. Choose **Ayodhya, Uttar Pradesh, India** from the place suggestions. Keep the default calculation settings.
3. Generate the chart. Switch between Lagna and Navamsha, then open the PDF to compare the charts side by side.

You can explore the calculators without an account. Please reserve the callback form for genuine requests, as it reaches the team directly.

<p align="center">
  <img src="media/charts.webp" width="660" alt="Four North Indian charts from a sample Hindi report, showing Lagna, Moon, Sun and Navamsha">
</p>

*An excerpt from the Hindi PDF. The four charts share a square grid so each house keeps its proportions on paper.*

## What I worked on

| Area | Implementation |
| --- | --- |
| Chart generation | Integrated the calculation engine with location and time-zone selection, divisional charts, Dasha periods and printable reports. |
| Hindi and English | Adapted chart labels, form prompts and reports for both languages. |
| Offline Android | Packaged the interface, calculation code, fonts and city data inside the app. |
| Daily readings | Kept one [Rashifal](https://shri-ram-janki.vercel.app/astrology/rashifal) for each sign and Indian calendar date across web and Android. |
| Free consultations | Connected a callback request to a private dashboard where the team can review and follow up by phone. |

## Two decisions that shaped the product

**Where should a saved chart live?** People can revisit a chart without creating an account. The browser or app encrypts the birth details locally with a passphrase. The trade-off is recovery. If users clear local data or lose their passphrase, the team cannot restore their saved charts.

**What should the app show without a connection?** A birth chart can be calculated locally. A daily reading has a date. The app keeps that date with the cached reading so a reader can tell when it was written.

[See the system diagram, stack and release workflow](docs/architecture.md)

**Android distribution** • Google Play Protect blocked a sideloaded build during installation. The cause is unresolved. Use the web demo while this is investigated.

[VirusTotal report for ShriRamJanki-1.0.15.apk](https://www.virustotal.com/gui/file/b213dfe489b1eff2dc0fbaff5bc359f77d6d70c68c179687b73c868efd78f00f) · 0 of 55 vendors flagged this file at the time of the scan. This result does not resolve the Play Protect warning.

SHA-256 `b213dfe489b1eff2dc0fbaff5bc359f77d6d70c68c179687b73c868efd78f00f`

---

**Developed by [Divyanand Pandey](https://github.com/Divyanand28)** · B.Tech Computer Science and Engineering, MMMUT Gorakhpur

This public repository documents the project. The application source is maintained privately.
