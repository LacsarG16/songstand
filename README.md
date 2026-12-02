# SongStand

A local-first backing track + lyrics app for performing musicians.
No accounts, no cloud, no subscriptions — everything is stored on-device.

## Easiest option: the single file

`SongStand.html` is the whole app in one file (logo and PDF/Word readers included).
Send it to a tablet, open it, enter the activation code. No hosting needed.
Limits: on iPad it opens inside the Files/Safari viewer and may not keep its saved songs reliably
between sessions, and it can't be added to the home screen as an installed app.
For a proper installed app that keeps songs safely, use the hosted version below.

## Deploying to GitHub Pages (free hosting, gives you a shareable link)

1. Create a new **public** GitHub repository, e.g. `songstand`.
2. Upload these files to the repo root:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - `logo.svg`
   - the whole `lib/` folder (PDF and Word readers, needed for lyrics import)
   - `icon-192.png`
   - `icon-512.png`
3. In the repo, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`,
   branch `main`, folder `/ (root)`. Save.
5. Wait ~1 minute, then your app will be live at:
   `https://<your-github-username>.github.io/songstand/`

Send that link to your friends. On their tablet/phone:
- Open the link in Safari (iOS) or Chrome (Android)
- Tap Share → "Add to Home Screen" (iOS) or the install prompt (Android)
- It now behaves like a real installed app, works offline after first load

## Bulk import

On the library screen tap **Bulk import**, then select many files at once:
backing tracks (MP3, WAV, M4A, AAC, OGG, FLAC) and lyrics files
(PDF, Word .docx, .txt or .lrc). Lyrics are read on the device, nothing is uploaded.

- Lyrics pair with tracks automatically when the file names match
  (`Artist - Song.mp3` + `Artist - Song.txt`).
- `Artist - Title` file names fill in the artist and title fields.
- Unmatched lyrics files can be assigned to a song from a dropdown.
- Everything can be edited (or lyrics pasted in) before tapping **Import**.
- `.lrc` timestamps are stripped so only the plain words remain.
- Word files keep their blank-line stanza breaks. PDFs keep their lines and stanza spacing.
- Scanned PDFs, photos (PNG/JPG) and image-only Word files have no readable text, so the original file is kept and shown in a **document viewer** on stage. Any PDF or Word file can also be switched between text and document view ("Show as document instead") to keep chords, layout and pictures.
- Old Word `.doc` files aren't supported. Save as `.docx` or PDF first.
- The **Add song** screen also has an **Import from file** button for a single lyrics file.

## Editing and deleting songs

Each song card has a **⋯** button. Tap it for **Edit song** or **Delete**.
Edit opens the same form as Add song, filled in: change the title, artist, backing track
(tap the track box to replace it), lyrics text, or the attached lyrics document, then **Save changes**.

## Document viewer (stage)

When a song's lyrics are a document, the stage shows the original pages instead of the text view:
- Pages scroll like normal. **A- / A+** zoom the document in and out (scroll sideways when zoomed in).
- The **◐** button flips the page between light and dark (white page → black page with white text), which is easier on dim stages. The choice is remembered.
- Everything is rendered on the device and stored locally, so it works offline.

## Activation code

The beta activation code is: **SONGSTAND-BETA**

Give this code to whoever you want to test the app. They only need to enter
it once per device — it's remembered locally after that (stored in the
browser's local storage on their device, nothing sent anywhere).

To change the code yourself later: generate a SHA-256 hash of your new code
(uppercase it first) and replace the `ACTIVATION_HASH` constant near the top
of the `<script>` section in `index.html`. Example (in any terminal with
Python installed):

    python3 -c "import hashlib; print(hashlib.sha256('YOURCODE'.encode()).hexdigest())"

## Local storage note

All songs (audio + lyrics) are stored in the browser's IndexedDB, scoped to
that specific browser on that specific device. There's no sync between
devices or browsers by design — this is intentional and matches the "fully
local, no cloud" goal. If a friend uses Safari and then later opens the link
in Chrome on the same tablet, their songs won't carry over between the two.

## Third-party libraries

In `lib/`: pdf.js (Apache-2.0) and mammoth.js (BSD-2-Clause), bundled locally so lyrics import works offline. Licences are included next to them.
