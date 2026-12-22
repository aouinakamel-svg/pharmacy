# Alternative Pharmacy

## Deploy with GitHub Pages
1. Create a GitHub repository (public if required by your plan).
2. Upload all six files from this package directly to the repository root, not inside a subfolder.
3. Open Settings > Pages. Under Build and deployment, select Deploy from a branch.
4. Select `main` and `/ (root)`, then Save.
5. Wait for deployment and open the HTTPS address shown in Settings > Pages.

## Install on iPhone
1. Open the deployed address in Safari while online.
2. Tap Share, then Add to Home Screen (scroll if needed).
3. Enable Open as Web App if offered, then tap Add.

## Install on Android
1. Open the deployed address in Chrome while online.
2. Open the three-dot menu and choose Install app or Add to Home screen.
3. Confirm installation.

## Offline use and updates
Open the deployed app online first to allow the service worker to cache all assets. Reload, then test in airplane mode. The built-in directory, saved entries, custom entries and exports work locally; external Drugs.com lookup requires internet. Local data is stored per browser/origin and does not sync; export backups before clearing site data. For future releases, increment the cache version in service-worker.js when changing app assets. HTTPS or localhost is required for service workers; opening the HTML directly is not a deployment test.

Educational reference only. Natural support does not replace prescribed treatment. Consult a qualified clinician or pharmacist.

## Expanded directory (v2)
- The alphabetical catalog is in `catalog.js`, loaded and cached offline alongside `index.html`.
- Canada: Health Canada DPD marketed extract, December 1, 2026. France: BDPM composition, November 30, 2026 (active substances and active fractions; Etalab/open data). Tunisia: partial ingredient matches against the January 2024 generic directory. Middle East: Saudi Arabia 2023 Essential Medicines List, not a comprehensive regional list.
- Market tags are reference matches, not real-time availability. Records use active-ingredient names and brand aliases; original database records are retained. Source-linked natural options are supportive only, not equivalents to prescribed therapies.
- Existing saved names and custom entries are migrated on device. No server storage or account is added. Keep browser data to preserve saved entries.
- Updates: replace the files in the repository root and increment the service worker cache version; GitHub Pages publishes the changes. Close and reopen the installed app online to refresh.

## Support profiles (v4)
Every built-in directory record maps to at least one sourced conditional support profile. Profiles are shared across active ingredients and therapeutic classifications, not individually clinically validated treatment plans. Each includes multiple practical options, a source, limitations, and relevant precautions. High-risk treatments have complementary care or emergency/specialist prevention options only; no claims of equivalent natural replacement. Offline support profile data is in `support-catalog.js`.
