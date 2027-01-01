# Magic Wheel

A random name picker in the spirit of Wheel of Names, with a few extras: last one left, take turns, elimination mode, multi-pick, a team splitter, history and saved lists.

## [▶ Open the live demo](https://khanhdoan4106.github.io/Magic-Wheel/)

[![Magic Wheel with ten names, ready to spin](docs/screenshot.png)](https://khanhdoan4106.github.io/Magic-Wheel/)

The app is a single `index.html` file with no build step and no dependencies apart from Google Fonts. `sw.js` and `manifest.webmanifest` only add offline use and installing.

## Run it

- Use the [live demo](https://khanhdoan4106.github.io/Magic-Wheel/), or
- Open `index.html` in any modern browser, or
- Host it on GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## Features

| Feature | How |
|---|---|
| Spin | Press **Spin**, click the wheel, or press `Space` / `Enter` |
| Big view | **Big view** or `F` fills the screen with the wheel, for projectors and calls |
| Language | Vietnamese for browsers or time zones in Vietnam, English elsewhere. Switch with the link at the top of the page |
| Offline | Works without a connection after the first visit, and can be installed as an app |
| Import | **More** → read names from a `.txt` file or the first column of a `.csv` |
| Share | **Copy link** packs the list into a link. Opening one saves your current list first |
| Tidy up | **More** → sort A to Z, remove duplicates, clear. Clear, sort, import, open and delete can all be undone |
| Ignore a line | Start it with `#` |
| Last one left | Settings → **The winner is** → each spin knocks a name out until one remains |
| Take turns | Settings → nobody is picked twice until everyone has been picked once |
| Title | Name the draw above the wheel. It travels with the shared link |
| Elimination mode | Settings → remove each winner automatically, **Put back** returns them |
| Several winners | Settings → **Winners per spin** picks N different people in one go |
| Teams | Teams tab → split the list evenly into N random teams |
| History | Every result with time, plus who won most |
| Saved lists | Name and save the current list, reopen with one click |
| Look and feel | Spin duration, sound, confetti, 5 color palettes (Classic by default), light/dark theme |

There is also an advanced mode with custom odds per name. Press **How to use** at the top of the page for the full guide.

## Storage

Entries, settings, saved lists and history are kept in the browser's `localStorage`. Nothing is sent to a server.
