# ThePlayerCity

ThePlayerCity is a static landing page for GusToughSon.com. It shows a gameplay preview and points visitors to the game and the latest editor download. The editor download excludes server files.

## Preview locally

Open `index.html` in a browser. For an HTTP preview, run this from the repository root and open [localhost:8000](http://localhost:8000).

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Site files

| File | Purpose |
| --- | --- |
| `index.html` | Page content, navigation, and links |
| `style.css` | Gunmetal theme, button styles, and responsive layout |
| `city.png` | Original gameplay screenshot |

The site works on a static host. Serve these three files from the same directory, with `index.html` as the entry point.

## Links

- [ThePlayerCity game](https://theplayercity.gustoughson.com/)
- [Editor download](https://theplayercity.gustoughson.com/EditorDownload/)
