# How the platform works

[Back to the project](../README.md) · [Web demo](https://shri-ram-janki.vercel.app)

The project has two clients. A browser loads the website from Vercel. On Android, a Java activity loads the packaged interface in a WebView. Both use the same calculation code. Each Android release includes its own copy, so fixes to the website reach installed devices through an app update.

## Where the work happens

```mermaid
flowchart TB
    W["Website · Next.js"] --> C["Local calculations in each client"]
    A["Android · bundled WebView"] --> C
    C --> R["Charts, Panchang and PDF"]
    C --> S["Optional encrypted local saves"]
    W --> D["Daily Rashifal service"]
    A --> D
    A -->|Opens browser| F["Callback form"]
    W --> F
    F --> V["Server validation"]
    V --> P[("Supabase PostgreSQL")]
    P --> H["Private admin dashboard"]
    V --> T["Telegram delivery"]
```

### From birth time to printed chart

The place picker resolves a city to coordinates and a time zone. The calculation layer uses the local birth date, time and selected settings to produce chart data. The interface turns that data into labelled houses and planetary positions. The report lays out the charts in pairs and keeps their geometry intact.

The distinction between birth time and publication time matters. A horoscope for a particular birth uses the selected place. Daily Rashifal uses the Indian calendar date. Android fetches the website’s reading and stores the original date with it.

### When a callback request arrives

The server validates the request and checks for duplicates. The normal path stores the request in PostgreSQL, returns a reference and alerts the team. An administrator can review the request and record the outcome of a phone call. A reference confirms receipt. The team still needs to agree on a time with the caller.

If the database is unavailable, a caller who has consented to sharing details through Telegram can use the fallback delivery path. That path issues a separate reference after delivery. A Telegram-only request can be absent from the dashboard, so the team must also check that channel. If a notification fails after a database write, the saved request remains available in the dashboard.

## Technology choices

| Layer | Tools and responsibility |
| --- | --- |
| Web | Next.js 16, React 19, TypeScript and Tailwind CSS for the bilingual interface and server routes |
| Calculations | Tattva Astro Core, Astronomy Engine and project-specific traditional calculation utilities |
| Local storage | Web Crypto with PBKDF2 and AES-GCM for saved profiles. Protection depends on the passphrase. |
| Android | Java, WebView, packaged assets and city data for offline use |
| Operations | Supabase Auth and PostgreSQL for administrator access and request records, Telegram for staff alerts |
| Delivery | Vercel for web hosting, GitHub Actions for signed Android releases, Firebase Cloud Messaging for push notifications |

## Running the project

**Public demo.** Open the [website](https://shri-ram-janki.vercel.app) in a browser. No installation is needed. This showcase contains documentation and screenshots only.

**For maintainers with private source access.** In the application directory with Node.js 24 and npm, run the following commands.

```sh
npm ci
npm run dev
```

Open `http://localhost:3000`. Use a separate development environment for connected services. The callback and admin workflows need configured service credentials. Keep them out of source control.

Before building, stop the development server and run the checks from the same directory.

```sh
npm run type-check
npm run lint
npm test
npm run build
```

These commands describe the development workflow. They do not certify the accuracy of astrological interpretations.

## Android releases

GitHub Actions builds a versioned APK from the Android branch and signs it with release credentials held in CI. The updater checks the downloaded file's digest and signing identity before handing installation to Android for confirmation. Push messages and update checks require connectivity.

Google Play Protect blocked a sideloaded build. Signing alone cannot establish why it was blocked. Keep Play Protect enabled and use the web demo while the warning remains unresolved.

## Credits

Tattva Astro Core is developed by Tattvasphere Technologies LLP and distributed under Apache 2.0. Astronomy Engine is developed by Don Cross and distributed under the MIT license. The application retains third-party notices. This showcase does not distribute either library.
