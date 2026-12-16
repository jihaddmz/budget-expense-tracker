# Pocket Budget

A small installable web app for tracking monthly budgets and expenses by category (Restaurants, Activities, Shopping, Gym, Health, Groceries, Transport, Bills, Other).

- Set each category's budget month by month (new months start from the previous month's budgets)
- Add, rename or remove categories
- Add expenses with amount, date, category and a note
- See spending per category with progress bars, month by month
- Save and load a JSON backup, or export a month as CSV
- Works offline and can be installed to a phone's home screen (PWA)

Data is stored in the browser's local storage on each device.

## Run it

It's plain HTML, CSS and JavaScript with no build step. Serve the folder with any static server, for example:

```
npx serve .
```

To host it for free, turn on GitHub Pages for the `main` branch (Settings > Pages), then open the Pages address on your phone and choose Add to Home Screen.
