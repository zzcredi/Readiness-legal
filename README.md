# Legal pages (host on GitHub Pages)

Ready-to-host static pages, mirroring your Sleep Architect legal site.

## Host them
1. Put this `legal/` folder's contents in a GitHub Pages repo (e.g. a new
   `readiness-legal` repo, or this repo's `/docs` with Pages enabled).
2. Your URLs become, e.g.:
   - `https://<user>.github.io/readiness-legal/privacy-en.html`
   - `https://<user>.github.io/readiness-legal/terms-en.html`

## Then wire the URLs (3 places)
- `Readiness/Support/LegalLinks.swift` → `privacy` and `terms`
- `AppStore/listing.md` → the two `[Your … URL]` placeholders (en + ru blocks)
- App Store Connect → **App Privacy** (Privacy Policy URL) and **App Information**
  (Privacy Policy + optional Terms / EULA URL)

## Languages
English, Russian, German and Spanish. `LegalLinks` opens the page in the
interface language and falls back to English for any other. A new language
needs both pages, a link in the switcher on every page, a card in `index.html`
and its code in `LegalLinks.translated`.

## Notes
- The privacy policy covers the Pro cloud analysis (section 3) and the PostHog
  usage statistics (section 4). Update it and the App Privacy label before any
  change to what leaves the device, as its section 9 promises.
- Section 10 is the GDPR part: the controller (Uladzislau Radchykau, Georgia,
  the seller name in the App Store), legal bases, recipients (Railway,
  OpenRouter, PostHog, and Apple for the Apple Ads attribution) and rights. A new server host or AI provider goes there
  too, in all four languages.
- Terms started from a generic template. A lawyer's look at liability,
  governing law and EU consumer rules is still worth it.
- Legal pages use the formal address (Russian «вы», German «Sie», Spanish
  «usted»), unlike the app's informal tone.
