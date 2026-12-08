# Registration setup
Add Registration.html as a new HTML file named Registration in the existing Apps Script project. Replace only doGet with:
```js
function doGet(e) {
 const page = e && e.parameter && e.parameter.view === 'registration' ? 'Registration' : 'Index';
 return HtmlService.createHtmlOutputFromFile(page).setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
}
```
Save and update the existing deployment to a new version. Do not run setup again. Test registration before switching Wix. Keep private data in the private spreadsheet.
