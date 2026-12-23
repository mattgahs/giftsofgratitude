# Gifts of Gratitude

A page where OLPH staff spend their Gifts of Gratitude money on RaiseRight gift cards.
They enter a token, fill a cart with physical cards, and submit. Orders land in a Google Sheet.

- `index.html`: the page, hosted on GitHub Pages
- `config.js`: the script's web address, kept apart so replacing `index.html` can't overwrite it
- `logos.json`: web addresses of the brand logos on RaiseRight's image server
- `apps-script/Code.gs`: the script that lives inside the Google Sheet

Names, amounts and tokens stay in the Sheet. Never commit them here.

## Set up

1. **Sheet.** Create a blank Google Sheet. Open **Extensions > Apps Script**, replace the sample code with `apps-script/Code.gs`, and save. In **Project Settings**, check that the time zone is New York.
2. **Tabs.** Reload the Sheet. Choose **Gifts of Gratitude > 1. Set up tabs** and approve access. Google warns that the app is unverified because it is your own script: choose **Advanced**, then continue.
3. **Catalog.** Open RaiseRight's brand list (https://www.raiseright.com/c/Shop/Product/BrandAlphabeticalList), select all, copy, and paste into cell A1 of **Catalog Import**. Choose **2. Import pasted catalog**, then spot-check several brands against the list.
4. **Web app.** In Apps Script choose **Deploy > New deployment > Web app**. Execute as **Me**, access **Anyone**. Copy the URL ending in `/exec`.
5. **Page.** Paste that URL into `config.js`. Push everything to a new repo, then turn on **Settings > Pages > Deploy from a branch > main > / (root)**. Allow a minute or two, then hard-refresh.
6. **Settings tab.** Fill in the deadline, the most an order can go over, and the page URL.
7. **Staff tab.** Enter names and amounts, then choose **3. Fill in tokens and links**. Send each person their token or personal link.

Try it with a test person first, then delete their Staff row and Orders rows.

## Running it

- **Placing the order:** the **Order Summary** tab totals cards by brand and amount. **Orders** has the detail for sorting cards by teacher. Wait until the deadline passes, because staff can change orders until then.
- **Hiding a brand:** untick **Show** in the Catalog tab. The choice survives the next import.
- **Refreshing the catalog:** clear Catalog Import, paste the new list, and import again.
- **Logos:** a brand without a match in `logos.json` just shows its name. Logos load from RaiseRight's image server, so one can disappear if RaiseRight replaces it.
- **Who owes money:** a positive **Over / (under)** on the Staff tab is what that person pays.
- **Changing `Code.gs`:** use **Deploy > Manage deployments > pencil icon > Version: New version > Deploy**. Don't create a new deployment: that changes the URL and breaks the page.
- **Page won't load:** first check that the URL in `config.js` matches the active deployment.
- **A lost or leaked token:** clear the Token cell and fill in tokens again. If that person already ordered, delete their rows in Orders, since those are filed under the old token.
- **Next year:** make a copy of the Sheet, clear Staff and Orders, deploy the copy, and put its new URL in `config.js`.
