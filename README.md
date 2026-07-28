# Stream overlays

Hosted CSS for OBS browser sources.

## TheBull — Xbox One controller skin (gamepadviewer.com)

| File | Overlay URL |
|---|---|
| `thebull-xbox-standalone.css` | `https://gamepadviewer.com/?p=1&css=https://cdn.jsdelivr.net/gh/ferdinandmerlovswe/My-overlays.2@main/thebull-xbox-standalone.css` |
| `thebull-xbox-editcss.css` | `https://gamepadviewer.com/?p=1&s=1&editcss=https://cdn.jsdelivr.net/gh/ferdinandmerlovswe/My-overlays.2@main/thebull-xbox-editcss.css` |

`thebull-xbox-standalone.css` is the real skin — a complete black-glass /
blood-red / chrome Xbox One controller, all artwork inline as SVG data-URIs.
`thebull-xbox-editcss.css` is a fallback that keeps gamepadviewer's stock
artwork and only adds TheBull lighting on top.

OBS Browser Source: **800 x 750** for the standalone skin, **750 x 750** for
the editcss fallback. Background is transparent.

Do not re-host these on gist.github.com or raw.githubusercontent.com —
gamepadviewer rewrites those URLs to the rawgit.com CDN, which shut down in
2019, and the skin silently fails to load.

Updating: commit a new version of the file here; jsDelivr picks up `@main`
changes within about 12 hours. For an instant update, use a new filename.
