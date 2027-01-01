# Bloom — A little space to grow

Bloom is a mobile-first, installable Progressive Web App for personal wellbeing tracking. It is designed around a calm, minimal home screen and gentle, practical tracking spaces.

## Included in this build

- Home, My Plan, My Progress and Profile
- Food and nutrition logging (calories and macros)
- Water logging and a daily goal
- Movement logging and weekly totals
- Medication list and Taken / Skipped logs
- Weight and body measurement records
- Recipe collection and shopping list
- Weekly date selection and monthly date picker
- Local IndexedDB storage and an offline app shell
- Bloom branding, flower icon and installable PWA manifest

## Publish with GitHub Pages

1. Upload the contents of this folder to the root of your GitHub repository, keeping the `src`, `icons` and `public/icons` folders intact.
2. In GitHub, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Open the published HTTPS address in Safari on your iPhone.
5. Tap **Share → Add to Home Screen**. If the old app icon is cached, remove the old Home Screen shortcut first, then add Bloom again after the site has updated.

## Existing Morrow data

The IndexedDB database name remains `morrow-local` so an existing Morrow installation in the same browser can continue using its locally stored records after this rebrand. Do not clear Safari website data if you want to retain those records. Browser-local data is not a cloud backup and can be lost if site data is cleared or the device is lost.

## Important limitations

This is an integrated starter build, not yet a fully completed implementation of every item in the original product specification. Some advanced editing, search, recipe-to-shopping transfer, analytics, onboarding and milestone workflows still need further development and real-device testing.
