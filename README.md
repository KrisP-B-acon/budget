# Budget

A private budget and savings app that runs in Safari on iPhone.
Your data (income, expenses, goals, loans) is saved only on the device that opens the app.
These files hold no personal data, so they are safe on GitHub Pages.

## 1. Put it on GitHub Pages (easiest from a computer)

1. Sign in at github.com → **+** → **New repository**. Name it `budget`, choose **Public**, **Create repository**.
2. Click **uploading an existing file** (or **Add file → Upload files**). Add all five files:
   `index.html`, `manifest.webmanifest`, `icon-180.png`, `icon-512.png`, `README.md`. Click **Commit changes**.
3. **Settings → Pages** → Source: **Deploy from a branch** → branch **main**, folder **/ (root)** → **Save**.
4. After a minute or two the address shows at the top of that page, e.g. `https://yourname.github.io/budget/`.

## 2. Add it to your iPhone home screen

Open the address in **Safari** → **Share** → **Add to Home Screen** → **Add**. Your picture is the icon.
The icon opens the app full screen, without Safari. (A Shortcuts "Open URLs" icon always opens Safari, so don't use that.)
The home-screen app keeps its own data, separate from Safari. To move data across, use Settings → Backup.

## 3. Turn on Face ID

1. iPhone **Settings → Face ID & Passcode** → turn on **Password AutoFill**.
2. **Settings → your name → iCloud → Passwords** → syncing on (Face ID for websites uses passkeys stored there).
3. In the app: **Settings → App lock** → set a 4–8 digit passcode → **Save passcode**.
4. Tap **Turn on Face ID** → **Continue** → look at the phone.
5. From then on the app opens locked. Tap **Unlock with Face ID**, or type the passcode.

## Apple Pay with your Revolut card

Each Wallet payment is saved in the background by a Shortcuts automation; nothing pops up.
Open the app and tap the **wallet icon** at the top, then **Allow Paste**. You'll see every payment found:
new ones are ticked (you can untick or change the category), ones already added are greyed out. Tap **Add**.

Automation (Shortcuts → Automation → + → Transaction / Wallet → your card → Run Immediately → New Blank Automation):
1. **Text**: `[Shortcut Input → Amount]|[Shortcut Input → Merchant]|[Current Date]` (Current Date format: ISO 8601)
2. **Append to Text File**: path `Budget/payments.txt`, Make New Line on
3. **Copy to Clipboard**: Appended File

Choose Run Immediately and turn off Notify When Run.

Already-imported payments are skipped. The app recognises common Malta shops; new shops appear under
"New shops to sort", and once you pick a category the app remembers that shop.

## Bills paid after payday

In Plan, set your payday and tap a bill to pick its date on the calendar. Pick a date in the
following month for bills like a garage fee paid on the 10th after a payday on the 25th:
they still come out of the earlier month's pay.

## Updating later

Upload the new `index.html` to the same repository (it replaces the old one). Your data stays on your phone.

## Privacy

- GitHub Pages sites are public web pages, even from a private repository. Nothing personal is in these files.
- The page asks search engines not to index it.
- **Settings → Backup** gives a backup code that contains your data. Keep it in a locked note.
