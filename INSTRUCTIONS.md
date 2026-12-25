# Meridian on iPhone — Free Route (No $99 Apple Developer Account)

This project builds a **real native iOS app** (Capacitor/WKWebView) around Meridian.
All your data is stored **only on your iPhone** (localStorage inside the app). No account, no server.

The trick: GitHub's free Mac computers compile the app for you, and **AltStore**
signs it with your free Apple ID so your iPhone accepts it. Free Apple ID signing
lasts **7 days**, so AltStore refreshes it weekly (see Part 3).

---

## Part 1 — Build the IPA on GitHub (free, ~10 minutes, one time)

1. Create a free account at **github.com** (skip if you have one).
2. Click **New repository** → name it `meridian-ios` → keep it **Private** → Create.
3. Unzip `Meridian-iOS-Project.zip` on your Windows laptop.
4. On the repo page, click **uploading an existing file** and drag in **all the
   unzipped contents** (including the `.github` folder — if Windows hides it,
   enable "Hidden items" in File Explorer's View menu). Commit the upload.
   - Note: do NOT upload the `node_modules` folder if present; it is not needed.
5. Open the **Actions** tab → if asked, click **I understand my workflows, enable them**.
6. Click **Build Meridian IPA (unsigned, for AltStore)** → **Run workflow** → Run.
7. Wait ~5–10 minutes. When the run shows a green tick, open it and download the
   **Meridian-IPA** artifact (a zip containing `Meridian.ipa`). Unzip it.
   - Red X instead? Open the failed step, screenshot the error, send it to Muse.

## Part 2 — Install AltStore (free, ~10 minutes, one time)

AltStore is the app that signs and installs Meridian with your Apple ID.

1. On your Windows laptop, install **iCloud** and **iTunes** from **apple.com**
   (the direct downloads — NOT the Microsoft Store versions, AltStore needs the
   Apple versions). Sign in to iCloud with your Apple ID.
2. Download **AltServer for Windows** from **altstore.io** and install it.
3. Connect your iPhone to the laptop with a cable. Unlock it and tap **Trust** if asked.
4. Run AltServer (it sits in the system tray near the clock) → click its icon →
   **Install AltStore** → choose your iPhone → enter your Apple ID + password.
   - This goes to Apple to create your free signing certificate. Use your real
     Apple ID; if you use two-factor authentication, approve the prompt.
5. On iPhone: **Settings → General → VPN & Device Management** → tap your Apple ID
   under Developer App → **Trust**.
6. Open **AltStore** on your iPhone and sign in with the same Apple ID
   (Settings tab inside AltStore).

## Part 3 — Install Meridian + weekly refresh

1. Copy `Meridian.ipa` to your iPhone (AirDrop from laptop isn't possible on
   Windows — use iCloud Drive, Google Drive, WhatsApp-to-self, or cable via iTunes
   file sharing; save it in the **Files** app).
2. In AltStore → **My Apps** → **+** (top-left) → pick `Meridian.ipa` from Files.
   AltStore signs and installs it. Meridian now sits on your home screen like any app.
3. **Weekly refresh (important):** free signing expires after 7 days. To refresh:
   keep AltServer running on your laptop and both devices on the **same Wi-Fi** —
   AltStore refreshes automatically in the background, or open AltStore →
   My Apps → **Refresh All**. Takes seconds.
   - If it expires before you refresh, Meridian simply won't open until you
     refresh. **Your data is NOT deleted** — refresh and everything is intact.
4. Free Apple ID limit: max **3 sideloaded apps** at once (AltStore counts as one),
   so Meridian + AltStore + one more is fine.

## Your data

- Everything you log lives only inside the app on your iPhone. Nothing is uploaded.
- To back up or move data to the Windows app: use **Export** inside Meridian
  (Logbook → Export JSON), and **Import/Restore** on the other device.
- Deleting the app deletes its data — export first if you ever remove it.

## Updating Meridian later

When Muse gives you a new version: replace `www/index.html` in the GitHub repo,
re-run the workflow, download the new IPA, install it over the old one via
AltStore. Your data stays (same bundle ID `com.arnav.meridian`).
