# Creignificent-tv-dashboard

# CREIGNIFICENT TV Dashboard — 1.0.0
Original dashboard for Samsung Tizen / TizenBrew. CREIGNIFICENT LLC branding. No paid API, ads, tracking, dependencies, firmware changes, HDMI configuration changes or embedded credentials.

## First: preview on your Windows laptop
Extract this ZIP. Open `app/index.html` in Chrome. Try arrow keys, Enter, Settings and Escape. Desktop preview cannot open TV apps. Only weather, when explicitly enabled, contacts Open-Meteo using the entered coordinates (Fontana is a suggested default; edit it anytime). The rest uses local storage. No proprietary logos or assets are bundled.

## Preferred TV pilot: TizenBrew module
TizenBrew is already installed on the target television. The Host PC IP is 127.0.0.1 for TizenBrew. Leave it alone for the module pilot. No cable changes.
1. Create a new GitHub repository named `creignificent-tv-dashboard` under your own account. Upload the **contents** of this folder (package.json and app/ at repository root), not the enclosing folder. A GitHub module generally requires a publicly reachable repository (publishing source is optional and must be owner-approved). Do not publish credentials or private data. The code has none. Tag the release `v1.0.0` after owner review.
2. On TV, open TizenBrew; go to Module Manager (box icon); choose Add GitHub Module.
3. Type your actual GitHub username, slash, repository and tag: `YOUR-USERNAME/creignificent-tv-dashboard@v1.0.0`. Confirm. If the tagged release isn't created yet, create it first; do not type this placeholder literally.
4. Return to TizenBrew Home. Choose CREIGNIFICENT TV. Test the dashboard.

TizenBrew module format: https://github.com/reisxd/TizenBrew/blob/main/docs/MODULES.md . Actual TV execution is unverified; the module runtime may not expose Tizen app APIs. Use Samsung Home as the fallback. If TizenBrew won't load the code or app launch permissions are unavailable, use the native path below rather than trying to bypass restrictions.

## Alternative: standalone signed Tizen web app (private distribution)
Use the Samsung Tizen Studio TV SDK and Samsung certificate extension. The `config.xml` is a starter native manifest, not a signed widget. Create a TV Web project/import the sources, configure an owner-issued Samsung certificate for this TV, build/package in Tizen Studio, and install via Device Manager. For PC installation only, temporarily set Host PC IP to your laptop address and restart as required; restore 127.0.0.1 and reboot before using TizenBrew again. For this path use https://developer.samsung.com/smarttv/develop/guides/getting-started/using-sdk/tv-device.html and https://developer.samsung.com/smarttv/develop/guides/fundamentals/configuring-tv-applications.html. The project does not include a WGT because it must be signed for your TV. Never share private keys or disable certificate checks.

## Acceptance test on the user's TV (not yet performed)
- Launch, navigate using all four remote arrows, select, and Back.
- Check Netflix, YouTube, Spotify and My Apps: only discovered IDs are used. If API unavailable, use native Samsung Home.
- Save the actual existing input labels (do not guess ports). PlayStation and Mac Mini/Elgato sections intentionally display a manual Source instruction; they do not switch ports or alter HDCP/CEC.
- Return with physical Home; verify PlayStation image, capture/streaming, Mac Mini, audio and HDR using existing setup.
- Try theme changes, then reopen and verify persistence; weather opt-in is optional, media picker depends on TV browser/codec support.
- Remove only this module from TizenBrew if any problem arises. Do not reset the TV or delete native apps. The original Smart Hub remains available via the physical Home button. If no longer using unofficial apps, remove them and disable Developer Mode; close the PC installer service and remove its private firewall rule when no longer needed.

## Development verification
`node --check` can validate extracted JavaScript. `python tests/smoke.py` requires Playwright and a working Chromium binary. The integration test uses mock TV APIs, not the physical Samsung. See TEST-STATUS.md for actual results. No production or hardware compatibility claim is made.
