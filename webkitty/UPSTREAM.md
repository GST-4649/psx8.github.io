# WebKitty (self-hosted copy)

Source: https://github.com/ArabPixel/WebKitty
Commit: 4d707c61ec65b7ac146191176499278580f254a5 (2026-12-13)
Copied 2026-12-13 into GST-4649/psx8.github.io under webkitty/ so it is
served next to PSPulse at /webkitty/ (LAN) and /ps4/webkitty/ (fuzzycloud).

Local changes vs upstream:
- Removed the HTTPS prompt that redirected PS4 browsers to
  http://webkitty.arabpixel.net (would leave the self-hosted copy).
- Removed og/twitter meta tags pointing at the upstream domain.
- Not copied: CNAME, package files, CacheMaker.py, showcase screenshots.
- Kept as upstream: the secondHostBtn payload-loader link to
  http://webkitty.arabpixel.net/ (shown only on HTTPS / unsupported FW).

Update route: clone upstream, re-copy with the same exclusions,
re-apply the two index.html patches above, bump this commit line.
