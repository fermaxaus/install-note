# Install Note

A one-page tool for techs on site. Tick off brackets, monitors, door stations, card readers and cameras, then copy a plain-text note and paste it into the job in Tradify.

Nothing is sent anywhere. Ticks, names and notes stay on the phone in the browser. There is no server and no login.

**Open it:** https://fermaxaus.github.io/install-note/

<img src="qr.png" alt="QR code for the Install Note address" width="200">

## Put it on a phone (once)

**iPhone (use Safari)**
1. Open the address above.
2. Tap the Share button (square with an arrow).
3. Tap **Add to Home Screen**, then **Add**.

**Android (use Chrome)**
1. Open the address above.
2. Tap the three dots, then **Install app** (or **Add to Home screen**).

After that, open it from the home-screen icon. It works with no signal once it has been opened one time.

## Turn on the web address (once, admin)

1. In this repo go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch **main** and folder **/ (root)**, then **Save**.
4. After about a minute the address above works.

## Change the page

Edit `index.html` and commit to `main`. Phones pick up the new version the next time they open the app with signal (they show the old copy first, then update in the background).

To make every phone drop its old copy straight away, change `CACHE = 'install-note-v1'` in `sw.js` to `install-note-v2`, and so on.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (one file, no build step) |
| `manifest.webmanifest` | Name, colour and icons for the home-screen app |
| `sw.js` | Lets the app open with no signal |
| `icons/` | App icons |
| `qr.png` | QR code for the address above, ready to print |

## Office job links

Open `office.html` (https://fermaxaus.github.io/install-note/office.html), fill in the job, levels, numbering and common-area devices, press **Make link**, and send the link to the tech. The job is carried inside the link itself (after the `#`), so nothing is stored on a server. Opening it loads the job into the app; if the tech already has a different job on their phone, that note is kept and comes back when they open its link again.
