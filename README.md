# Book Tracker

A web app on GitHub Pages that reads and writes a Google Sheet.

- **Frontend:** `index.html` (hosted on GitHub Pages)
- **Backend:** `apps-script/Code.gs` (a Google Apps Script web app attached to your Sheet)
- **Data:** the "Library" tab of your Google Sheet

## 1. Set up the Sheet and backend
1. Create a new Google Sheet (name it anything).
2. Extensions > Apps Script. Delete the starter code and paste in `apps-script/Code.gs`.
3. Change `ACCESS_KEY` at the top to a passcode of your own.
4. Choose `setup` in the function dropdown and click Run. Approve the permissions.
   This creates the Library tab with headers and dropdowns. (To bring in an existing list,
   paste it into the Library tab using the same columns; IDs are added automatically.)
5. Deploy > New deployment > type: Web app. Execute as: **Me**. Who has access: **Anyone**. Deploy.
6. Copy the Web app URL (it ends in `/exec`).

If you edit `Code.gs` later, use Deploy > Manage deployments > Edit > New version so the change goes live.

## 2. Publish the site
1. Create a GitHub repository and upload `index.html` (the `apps-script` folder is optional).
2. Settings > Pages > Deploy from a branch > `main` / root.
3. Open `https://<username>.github.io/<repo>/`, click Connect, and paste the Web app URL and your passcode.

## 3. Share it
Settings and sharing > Copy share link, and send it to the other person. The link carries the
Web app URL and passcode in the part after `#`, so it is never sent to GitHub, and opening it
connects their browser automatically. They need no Google account. Their additions land in your Sheet.
Anyone with the link can view, add, edit and delete books. To cut off access, change `ACCESS_KEY`
and redeploy a new version.

## Updating from an earlier version
This version stores cover art and extra details in new Sheet columns, so the backend needs refreshing:
1. Paste the new `Code.gs` over the old one (keep your own `ACCESS_KEY`).
2. Run `setup` once more (it only adds the new columns and formatting; your data is untouched).
3. Deploy > Manage deployments > Edit (pencil) > Version: New version > Deploy.
4. Replace `index.html` in your repo.

## Using it
- Add book > Scan uses the camera to read the ISBN barcode, then fills title, author and genre from Google Books.
- Save and scan next adds a stack of books quickly.
- Click any spine for a popup with the cover, description and all details. "Fetch cover and details" fills in books added earlier.
- Shelf view shows each book as a spine: same-series books share a color. Filter by status, format
  or genre, search, and sort by author, title, series, date finished or rating.
- You can also edit the Sheet directly; use Refresh in the app to pull changes.

## Notes
- Camera scanning needs HTTPS (GitHub Pages is) or `localhost`. To test locally: `python3 -m http.server`.
- GitHub Pages sites are public, but your data is not in the repo: it lives in your Sheet and
  is only returned to requests that include the passcode.
