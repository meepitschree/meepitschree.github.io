# xtxu.space

My personal site :0

## Run locally

Any static server works:

```bash
npx serve .
```

or

```bash
python3 -m http.server 8000
```

opening `index.html` directly (`file://`) won't work, because the scripts are ES
modules and need to be served over HTTP. If the TV doesn't play in Safari, use
`npx serve`: Python's server doesn't support the range requests Safari needs for
video.
