# Kleinanzeigen Dark

A small browser extension that gives the German classifieds site [kleinanzeigen.de](https://www.kleinanzeigen.de) a dark theme. It is one CSS file: no JavaScript, no settings, no tracking.

![Kleinanzeigen search page with the dark theme](docs/search.png)

## Install

### Waterfox

1. Download `kleinanzeigen-dark.xpi` from the [latest release](https://github.com/Anivia1337/kleinanzeigen-dark/releases/latest).
2. Open `about:addons`, click the gear and choose **Install Add-on From File…**.
3. Pick the file and reload any open Kleinanzeigen tabs.

### Chrome, Edge and other Chromium browsers

1. Download this repository (**Code → Download ZIP**) and unpack it.
2. Open `chrome://extensions` or `edge://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the folder. Keep the folder, the browser loads the extension from it.

### Firefox

The add-on is not signed by Mozilla, so regular Firefox only loads it until the next restart: open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on…** and pick `manifest.json`.

## How it works

The extension does not recolour single elements, so it should survive most redesigns. It inverts the whole page with a CSS filter and turns photos and videos back to their real colours. The photo viewer is dark already and stays as it is.

## Known limits

- Pages behind the sign-in (messages, posting an ad, my ads) and the mobile menu have not been tested.

## Build the XPI

```sh
python -m zipfile -c kleinanzeigen-dark.xpi manifest.json dark.css
```

## See also

[ricardo-dark](https://github.com/Anivia1337/ricardo-dark), the same for the Swiss marketplace ricardo.ch.

## License

[MIT](LICENSE). Unofficial, not affiliated with Kleinanzeigen.
