# Scoop bucket for NanoTorrent

[NanoTorrent](https://github.com/Power2All/nanotorrent) is a tiny, hackable
BitTorrent client.

```powershell
scoop bucket add nanotorrent https://github.com/Power2All/scoop-nanotorrent
scoop install nanotorrent/nanotorrent
```

This unpacks the release installer into Scoop's own folder without running
it, so no administrator rights are needed and nothing is written to Program
Files. You get a NanoTorrent Start menu shortcut and the `nanotorrent` command
on your PATH. `scoop update nanotorrent` keeps it current.

Because the installer does not run, `.torrent` files and magnet links are not
claimed automatically. To claim them, use Preferences > General > *Set as
default for .torrent files & magnet links* in the app.

## How it stays current

`.github/workflows/update.yml` checks NanoTorrent's latest release every six
hours and, when it is newer, commits the new version, URL and checksum to
`bucket/nanotorrent.json`. It can also be run by hand from the Actions tab.
The manifest also carries Scoop's own `checkver` and `autoupdate` rules, so
Scoop's `checkver.ps1 -Update` reaches the same result.
