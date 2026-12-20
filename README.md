# SortRight

**Know before you throw.** SortRight is a local-first recycling guide that combines clear item preparation tips with editable, facility-specific acceptance rules. It helps reduce guesswork without pretending recycling rules are universal.

## Run it

Open `index.html` in a current browser. No install, server, account, or network access is required. Use the example chips, type an item, or edit the local guide to match a real collection point. Guide edits are stored in the browser on this device and can be reset at any time.

## What it does

- Recognizes common household items including paper, packaging, containers, batteries, electronics, textiles, and plastic film.
- Gives item-specific preparation or safer next-step instructions.
- Compares recyclable materials to an editable local acceptance list and explicitly returns “confirm” when the guide has no answer.
- Keeps local guide data in browser storage; the app makes no network requests.

The included facility is illustrative example data, not municipal advice. Confirm local instructions before disposal. Special handling advice is included for batteries and electronics.

## Waste problem and measurement

People often put materials in recycling bins based on assumptions that do not match local collection rules, contaminating otherwise recyclable loads. SortRight targets that mismatch by making facility acceptance and preparation visible at the moment of sorting. A pilot could measure the share of lookups that produce a confident local answer, user-reported sorting confidence before and after use, and contamination rates in participating collection bins against a baseline. Unknown results are surfaced rather than counted as accepted.

## Built with

One standalone HTML file: semantic HTML, CSS, and plain JavaScript. No dependencies, APIs, or data collection.

## Demo flow

1. Check a clean plastic bottle: see the guide accept it and the preparation tip.
2. Check a pizza box: see the clean/dry guidance and grease caveat.
3. Edit the guide to remove plastic bottles from accepted materials, save, and recheck: the answer changes to “confirm.”
4. Check a battery: see dedicated drop-off safety advice.
