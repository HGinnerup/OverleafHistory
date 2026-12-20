# Overleaf History: Back and Forward between files in Overleaf

A userscript that makes the browser's Back and Forward buttons move between the files you have opened in an [Overleaf](https://www.overleaf.com) project.
It was written in December 2022 for Overleaf's editor of that time, and has not been tested against later versions of the editor.

![Diagram: clicking a file in Overleaf's file tree adds a browser history entry with the file's path after the #; pressing Back makes the script find that file in the tree and click it](docs/how-it-works.svg)

The diagram above ([`docs/how-it-works.svg`](docs/how-it-works.svg)) shows how a click in the file tree becomes a step in the browser's history, and how Back opens that file again.

## Why

Overleaf opens every file of a project inside one page.
Clicking files in the file tree does not add anything to the browser's history, so pressing Back leaves the project altogether instead of returning to the file you were just in.
In a thesis or report split over many `.tex` files, that makes jumping between two chapters, or back to the preamble, a hunt through the file tree.

With this script installed:

- Back and Forward step through the files you opened, as if each file were its own page.
- The address bar shows the open file's path after a `#`, for example `…/project/<id>#chapters/introduction.tex`.
- The tab title names the project and the open file, so the browser's history list says which file each entry is.

It is for anyone who writes LaTeX in Overleaf's web editor with more than a couple of files.

## Install

The script runs in a userscript manager.
Its `@updateURL` points at this repository, so the manager can update it when a new version is published here.

### Chrome, with Tampermonkey

1. Install [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo).
2. Open https://github.com/HGinnerup/OverleafHistory/raw/master/dist/overleaf-history-navigation.user.js
3. Click "Install".

### Safari, with Userscripts

1. Install [Userscripts](https://apps.apple.com/us/app/userscripts/id1463298887).
2. Open https://github.com/HGinnerup/OverleafHistory/raw/master/dist/overleaf-history-navigation.user.js
3. Click "Install".

### Firefox, with Greasemonkey (untested)

1. Install [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/).
2. Add a new userscript in Greasemonkey.
3. Replace its contents with the contents of https://github.com/HGinnerup/OverleafHistory/raw/master/dist/overleaf-history-navigation.user.js

## Use

Open a project on `www.overleaf.com` and click files in the file tree as usual.
The script starts three seconds after the page has loaded, to give the editor time to build its file tree.
From then on, use the browser's Back and Forward buttons, or the mouse's side buttons, to move between the files you opened.

## How it works

Overleaf's file tree has no stable ids, so the script identifies a file by its path in the tree, built from each item's `aria-label` up through its parent folders.

- `OverleafPathListener` listens for clicks in the file tree and, on the next tick (after Overleaf has marked the new file as selected), reads the selected item's path.
- `OverleafManager` turns each new path into a history entry with `history.pushState`: the path goes in the URL's fragment and the file name in the page title.
- On Back or Forward, the browser fires `popstate`; the manager reads the path from the fragment, finds the matching tree item with a CSS selector built from the path, and clicks it.
  It stops listening to clicks while it does so, so its own click does not create a new history entry.
- `OverleafPath` holds one tree item and knows its parent, its name and its full path.

The source is TypeScript in [`src/`](src), bundled by webpack into the single file [`dist/overleaf-history-navigation.user.js`](dist/overleaf-history-navigation.user.js).

## Build from source

You need [Node.js](https://nodejs.org) with npm.

```sh
npm install
npm run build
```

The build writes `dist/overleaf-history-navigation.user.js` and then runs `post-build.js`, which puts the userscript header in front of it: name, version and description from `package.json`, the `@match` for Overleaf projects and the update URL.
To release a new version, raise `version` in `package.json`, build and commit `dist/`; installed copies update from there.

## Limits

- It depends on the markup of Overleaf's file tree.
  It was written against Overleaf's editor in December 2022 and has not been tested against later versions of the editor, so a redesign of Overleaf can break it.
- Only files opened by clicking in the file tree are recorded; a file opened another way (for example from the PDF or a search) does not add a history entry.
- Opening a link that already has a file path after the `#` does not open that file; the path is only used when you go Back or Forward.
- A file or folder name with an apostrophe (`'`) breaks the selector: going Back to that file fails, and the script stops recording until the page is reloaded.
- It runs only on `https://www.overleaf.com/project/*`, not on self-hosted Overleaf.

## Credits and licence

The build setup (webpack, the TypeScript config and `post-build.js`) comes from [tarkant/greasemonkey-webpack-typescript-boilerplate](https://github.com/tarkant/greasemonkey-webpack-typescript-boilerplate), which this repository was created from.
The navigation code in `src/` is by Henrik Ginnerup.

Licensed under the GNU General Public License v3.0 or later; see [LICENSE](LICENSE).
