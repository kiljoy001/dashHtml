# dashHtml

Three hand-written static HTML pages plus an image folder: a short informational page about the Dash cryptocurrency, a cat-and-dog image list, and a text page about rabbits.

## What it does

- `Dash.html` – page titled "Dash Digital Currency", with a "What is Dash?" description of masternodes and governance, an "Essential Links" section pointing at the Dash forum, and the Dash logo. It links Bootstrap 3 CSS (`css/bootstrap.min.css`), jQuery 1.11.3 from the Google CDN, `js/bootstrap.min.js`, and the IE8 shims from maxcdn.
- `10 cats.html` – an unordered list of ten rows, each pairing one `img/CATS/catN.gif` with one `img/DOGS/dogN.jpg`.
- `bunny.html` – two text sections, "Basic info" (a description of rabbits) and "Songs" (the lyrics of "Little Bunny Foo Foo").

There is no JavaScript, CSS or templating of its own; the pages are plain HTML files.

## Layout

```
Dash.html           Dash information page
10 cats.html        image list
bunny.html          rabbit text page
img/CATS/           cat1.gif ... cat12.gif
img/DOGS/           dog1.jpg ... dog10.jpg
img/Images/         coffee product photos (blondroast.jpg, caffemisto.jpg, ...)
img/dash_logo_f.png Dash logo used by Dash.html
img/pic_mountain.jpg
.vscode/settings.json   empty workspace settings
```

## Requirements

A web browser. No server, package manager, or build step is involved.

## Build / Run

None required. Open the HTML files directly in a browser, for example `Dash.html`.

## Usage

`Dash.html` and `bunny.html` are self-contained text pages. `10 cats.html` displays the animal images from `img/CATS` and `img/DOGS`.

## Status / Notes

- The `css/` and `js/` directories referenced by `Dash.html` are not in the repository, so the Bootstrap stylesheet and `js/bootstrap.min.js` will 404; only the CDN jQuery and shim scripts resolve.
- `10 cats.html` places `<body>` inside `<head>` and closes tags out of order; browsers will still render it.
- In `Dash.html` the forum link is written `href="https:dashtalk.org"` (missing `//`), and the `<ul>`/`<div id="links">` elements are never closed.
- Only `dash_logo_f.png`, `cat1`–`cat10` and `dog1`–`dog10` are referenced by the pages. `img/Images/`, `pic_mountain.jpg`, `cat11.gif` and `cat12.gif` are unused.
- The checked-out commit is `all I'm doing for tonight` (2016-04-08). No LICENSE file.
