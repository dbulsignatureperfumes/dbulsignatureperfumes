# Set up your website with your phone

Keep the file names exactly as they are. If your phone renames one to something like "logo (1).jpg", rename it back.

## 1. Unzip

Tap dbul-website.zip in your Files app and choose **Extract**.

## 2. Make the Google Sheet

1. Open the Google Drive app, tap **+**, then **Upload**, and pick **sheet.csv**.
2. Open it with Google Sheets. Tap the menu (⋮), then **Share & export**, then **Save as Google Sheets**. Use this new copy from now on.
3. Share the new copy: **General access: Anyone with the link: Viewer**. Never choose Editor.
4. Tap **Copy link**.

Anyone with the link can read the sheet, so put nothing private in it.

## 3. Publish free with GitHub Pages

1. In Chrome, go to github.com and create a free account.
2. Tap **+**, then **New repository**. Name it **dbul**, choose **Public**, and create it.
3. Tap **uploading an existing file** (or **Add file**, then **Upload files**). If you can't see it, turn on **Desktop site** in Chrome's menu.
4. Select all the extracted files and tap **Commit changes**.
5. Open **config.js**, tap the pencil, paste your sheet link between the quotes, and commit. You only do this once.
6. Go to **Settings**, then **Pages**. Under Source choose **Deploy from a branch**, then **main** and **/ (root)**, and **Save**.
7. Wait a few minutes. Your site is at `https://YOURUSERNAME.github.io/dbul/`

## 4. Test

Open your site with **?check** at the end. The bottom of the page should say **Sheet loaded**.

- Logo shows completely.
- All 8 bottles show, and each enlarges and closes.
- On every bottle, **WhatsApp** opens your number with the right size and price (don't need to send).
- **Call** shows +211925605750 in the dialler (hang up before it connects).
- **Email** opens with your address, subject and message filled in.
- In Contact, pick two different sizes and test all three buttons.
- The map link shows the right place.
- Change one price in the sheet, reload, and check it changed. Then change it back.

## 5. Share

Send `https://YOURUSERNAME.github.io/dbul/` (without ?check) on WhatsApp, or put it in your status.

## Editing later (only the sheet)

- **Price:** change the number in the price column.
- **New product:** add a row with type **product**, a name, a price and a photo.
- **Remove a product:** delete its row.
- **Phone, email, location, texts:** change the **detail** column. Keep the dashes in phone numbers.
- **Map:** replace the map detail with your exact Google Maps share link.
- **Photo:** upload it to Google Drive, share as Anyone with the link: Viewer, and paste its link in the photo column. You can also upload it to GitHub and type its file name.

Don't rename the column headings or the words in the name column of setting rows.

The logo and the browser tab title are not in the sheet. To change the logo, upload a new logo.jpg to GitHub.

If the sheet fails to load, returning visitors see the details their phone saved last. First-time visitors see the original details from today. Sheet changes can take a few minutes to appear.
