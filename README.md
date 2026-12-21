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

## 3. Turn on Face ID

1. iPhone **Settings → Face ID & Passcode** → turn on **Password AutoFill**.
2. **Settings → your name → iCloud → Passwords** → syncing on (Face ID for websites uses passkeys stored there).
3. In the app: **Settings → App lock** → set a 4–8 digit passcode → **Save passcode**.
4. Tap **Turn on Face ID** → **Continue** → look at the phone.
5. From then on the app opens locked. Tap **Unlock with Face ID**, or type the passcode.

## Apple Pay with your Revolut card

The automation (app: Settings → Apple Pay) sends the shop name with each payment.
The app recognises common Malta shops (fuel stations, supermarkets, cafés, Bolt, cinemas and more).
New shops are marked "to review": pick a category once and the app remembers that shop.

## Sharing with friends

Send them your github.io address. The app starts blank for everyone: each person enters
their own income, bills and loans, and it is saved only on their own phone.
Nobody can see anyone else's data.

## Updating later

Upload the new `index.html` to the same repository (it replaces the old one). Your data stays on your phone.

## Privacy

- GitHub Pages sites are public web pages, even from a private repository. Nothing personal is in these files.
- The page asks search engines not to index it.
- **Settings → Backup** gives a backup code that contains your data. Keep it in a locked note.
