# Expired To Be: Release Notes and Version History

## 1.0

  - Initial Release.

## 1.1

  - Added link to Chrome Store. Filled in outer edge with orange to better complement the outer border.

## 1.2

  - Added a 'confirm' to 'Clear All' button. Also zeroed out form on clear all. Pertinent Chrome Store files updated.

## 1.3

  - Issue resolved. Decorative Unicode character replaced with CSS border-left: 5px;

## 1.4

  - Will begin patch-level updates when applicable from here on out (although this particular version does warrant a minor version increment).

  - Changed font. (Discovered iPad (iOS?) fell back to a near illegible cursive font.)

  - Implemented 'Export' feature. Will save as a JSON file or open in a new tab (depending on your system).

  - Implemented 'Import' feature (includes a progress bar, error handling, and sample JSON data).

  - Added both those features with the 'Clear All' and implemented a `List Options` pop-up menu in the footer.

  - Major code refactor with storage (created `x2bStorage`) and alarms: Prepped for integration of Notifications and a custom `alarms` interface.

  - Created Functional Diagram for visual representation of storage and alarms (notifications).

  - Finished [Happy Paths file](/public/x2b/x2b-happy-paths.md).

  - Got entire app to work standalone, on any browser -- There just aren't any alarms or notifications to let you know when an item's expiration lead time has matured. And, it's not hosted anywhere... yet (will be going through GitHub pages and Travis CLI with ver 1.5).

## 1.4.1

  - Padded 'day' for proper `date` input field compatibility.

## 2.0

  - Run Expired To Be in any browser as a Web App (in lieu of installing the Chrome extension).

The Web App version of X2B provides for opt-in browser-level Notifications, or just visit the web app page regularly to check on your expirations. It also includes a custom Alarms interface. The code that runs the Chrome Extension is injected directly into the Web App and is the underlying face and brains of the Web App (2 apps; 1 source code).

## 2.0.1

  - Fixed error on initial page load with an active expired item.

## 2.0.2

  - Fixed issue with 'reset' button allowing for more than 10 weeks.
  - Added GA tag.

## 2.0.3

  - Fixed issue with messages (e.g., preference update messages) being overwritten by expired items message.
  - Made a few relative path adjustments in [README.md](README.md).

## 2.1.0

- Added sorting (6 in all).
  - 3 sortable columns (title; date; days remaining).
  - Ascending and Descending; each sortable column.

## 2.1.1

- Fixed low-level vulnerabilities with open-source dependencies.

## 2.1.2

- Added automated UI testing using TestCafe.
  - Lead times.
  - Importing.
  - Clearing all items.
  - Sorting.

## 2.2.0

  * Added **'Replacement Date'** feature (optional).

  This is for when you have a backup on hand (such as an overlapping spare butter; gotta have spare butter).

  - See [History file](/public/extensions/chrome/history.md#new-feature-thought-replacement-dates) for details.

## 2.2.1

- Aesthetic adjustment.

## 2.2.2

- Fixed import error.

## 2.2.3

- Stripped SPA: A React-based wrapper that now [lives in its own repo](https://github.com/KDCinfo/expired-to-be-spa).

## 2.3.0

- Converted expired items listing from an HTML `<table>` to `<div>`s.
- Instead of scrolling the entire screen when the list fills up, scrolling is now isolated to just the expired item list (below the sortable list headings).
- Updated favicons to accommodate the browser's dark themed bar.
- Added FAQ / Help.

## 2.3.1

- Aesthetic fix for new FAQ slide-up modal when list is empty.

## 2.3.2

- Placed and prettied fill-in copy for empty list.
- Adjusted 'Import Items' placeholder copy so it is more informative, and which now also helps to visually see when the 'Click for 2 examples' link is clicked and the textarea entry field is populated with actual samples.
- Converted all HTML IDs from <code>kebab-case</code> to <code>PascalCase</code> based on research I did for my recent [JavaScript Informational](https://kdcinfo.blogspot.com/2020/01/javascript-informational-best-of-basics.html) article.

```HTML ID attributes should avoid using kebab-case, and instead use either camelCase or PascalCase. After many years of seeing differently, this took some major thought adjustment, but my IDs from here-on-out will be PascalCase (aka, TitleCase).```
