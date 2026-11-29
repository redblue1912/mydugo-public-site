# MyDugo public website

A static, mobile-friendly information website. It does not sign users in or collect medical data. It is separate from the Flutter donor app and the existing admin deployment.

## Preview locally

From the repository root:

```powershell
python -m http.server 8080 --bind 127.0.0.1 --directory public-site
```

Open `http://127.0.0.1:8080/`.

## Release maintenance and outstanding items

1. The app showcase uses four screenshots rendered from actual Flutter widgets with local demo data. The public-user capture uses its dashboard, and the donor capture uses its full preparation page; the hospital and volunteer captures combine existing feature widgets in demo page layouts. They are not captures of signed-in production accounts or live inventory. Keep the on-page demo-data disclosure when replacing them.
   The five images in the “Why it matters” cards are AI-generated editorial illustrations. They are labeled on the page and do not document chapter activity.
2. Publish and link an approved MyDugo **app** privacy policy before describing this preview as a full public launch. `privacy.html` covers only this public website. Build 24 provides Terms of Use and a Privacy Notice inside the app; this remains an Android preview.
3. For each Android update, run `flutter pub get` in a fresh worktree so Android's plugin registrant is generated, then build with the same private release signing key. Smoke-test that the installed APK reaches the first app screen beyond the native splash. Verify its version, size, signature, and SHA-256 checksum; publish it as a GitHub Release asset; download it again to verify its hash. Only then update the hero and download section. Never copy the keystore or `key.properties` into this public repository.
4. Recheck the chapter’s address and phone number against the [official Philippine Red Cross blood-service listing](https://redcross.org.ph/give-blood/) before sharing widely.

The current public Android preview is [version 1.1.0 (build 54)](https://github.com/redblue1912/mydugo-public-site/releases/tag/v1.1.0-build54), published November 29, 2026. Its APK is 64,692,583 bytes, with SHA-256 `e825efa47d2ea54159d2a08b86eaa2a650c9bd2e7bd216b124ba78a9ce5fdd7e`. Build 54 adds optional app-open live location sharing for donors and a private map for authorized chapter staff. Choose Profile > Live location sharing to consent, start and stop. Sharing ends when you leave the screen, open another screen, background the app or after one hour. Disconnected positions expire within one minute; staff see approximate accuracy, last update, stale status and expiry. Coordinates are rounded before upload; no background tracking or journey history is stored. The donation-center map, private nearby invitations and existing donor, hospital and volunteer workflows are preserved. Static analysis is clean; 449 Flutter tests passed with one skipped, and 39 backend/role tests passed. Database privacy tests passed before and after installation. Native Android coarse fixes, refresh and actual background stopping passed on the QA emulator. Signature, plugin registration and a Build 53 update were verified. The admin live-map UI was deployed separately. Physical-device GPS, lock-screen behavior and authenticated production donor-to-staff acceptance still require manual testing. This signed Android preview is distributed outside Google Play.

Build 9 is the full MyDugo app. In **Find Blood Help**, donors, hospitals and volunteers can open **Albay–Legazpi chapter contact** for the real published PRC address and number. Dialer, address map search and source-page links are included; call to confirm current services, hours and the entrance. The chapter contact remains accessible if the live directory is unavailable or empty. It is not a standalone locator or a fictional-facility demo, and no draft facility was marked verified or published.

## App screen captures

From the full private repository, regenerate the donor, hospital, and volunteer image files with:

```powershell
flutter test test/public_site_capture_test.dart --no-pub --dart-define=EXPORT_PUBLIC_SCREENS=true
```

The fourth preview, `assets/public-feature.png`, is the populated Public User dashboard captured by:

```powershell
flutter test test/public_account_capture_test.dart --no-pub --dart-define=EXPORT_PUBLIC_ACCOUNT_PREVIEW=true
```

Copy `docs/audits/2026-11-01/public-account-dashboard-sample.png` to `public-site/assets/public-feature.png`. It uses `PublicDashboardView` with a fictional profile and local sample events and announcements, clearly labeled as sample data. Public users register and verify their email; their dashboard has read-only public content.

The test uses the actual `AppointmentPreparationPage`, `HospitalInventoryAvailability`, `VolunteerImpactCard`, and `VolunteerDestination` Flutter widgets. Its demo values are hard-coded locally and never query Firebase or Supabase. Review the rendered images before copying them to the public repository. The public website labels them as widget previews with demo data.

## Deploy to Render

The live site is [mydugo-public-site.onrender.com](https://mydugo-public-site.onrender.com). Render publishes the separate public repository [`redblue1912/mydugo-public-site`](https://github.com/redblue1912/mydugo-public-site), which contains only the website files at its root. The full app repository stays private and the admin-side Vercel project stays separate.

1. Copy only the reviewed contents of `public-site/` into the separate public-site repository. Review the staged file list before committing; do not copy `.env` files, APKs, app source, or private data.
2. Push the public-site repository's `main` branch. In the Render Static Site service, deploy that commit if it does not start automatically. Its build command is `true` and its publish directory is `./`.
3. Check the live homepage, `/privacy.html`, stylesheet, logo, phone-width layout, browser console, and Android download URL. Confirm the live metadata matches the published APK asset.

The Philippine Red Cross descriptions link to official resources. The supplied MyDugo logo and Manrope font are copied from this repository into `assets/`; the Manrope license is included there.

## Editorial image credits

The homepage hero uses `assets/medical-building-photo.jpg`, a real photograph of a modern medical building by LEDC. It is an illustrative building photograph, not the Albay–Legaspi City Chapter's building. It is used under the [Unsplash License](https://unsplash.com/license), with the photographer and source credited below. The visible hero credit badge was removed at the user's request. The two other local photographs are illustrative editorial images, not photographs of chapter activity.

- `assets/medical-building-photo.jpg`: [LEDC / Unsplash](https://unsplash.com/photos/modern-medical-centre-building-with-glass-facade-Ytcp0r7SIE4), downloaded at 2400 × 1600 pixels without retouching.
- `assets/community-aid.jpg`: [Julia M Cameron / Pexels](https://www.pexels.com/photo/volunteers-preparing-donations-6995212/).
- `assets/volunteers.jpg`: [Gustavo Fring / Pexels](https://www.pexels.com/photo/volunteers-packing-up-goods-7156179/).

Pexels marks these photos free to use under its [photo license](https://www.pexels.com/license/). Their credits and illustrative status also appear beside the images on the page. Blood-transfusion context links to the [World Health Organization](https://www.who.int/health-topics/blood-transfusion-safety/); the [Philippine Red Cross](https://redcross.org.ph/about-us/) is the source for its services and principles.

## Checks

Run `python -m unittest scripts.test_public_site -v` from the repository root for the page's navigation, image provenance, and release-state contracts. Run `node --check public-site/site.js` for script syntax, then check layout, keyboard interactions, and console output in a browser at desktop and phone widths.

Build 10 adds saved System/Light/Dark appearance, readable role screens, and private Help & Support conversations with chapter staff. The support database and admin/API have been deployed. Authenticated multi-role acceptance and real device email/push delivery remain separate checks.
