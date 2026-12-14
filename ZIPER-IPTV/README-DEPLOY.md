# ZIPER IPTV — PWA deployment

The deployable static PWA is in `site/`. The original project archive remains alongside it.

## Included
- M3U/M3U8 URL and local-file import
- India channel directory URL prefilled from the community-maintained iptv-org project
- Search and basic Hindi/Marathi/Bhojpuri/Documentary/News/Music name-based filters
- HLS playback using hls.js, favourites not included in this lightweight deployment
- PWA manifest and service worker

## Deploy
The workflow `.github/workflows/ziper-iptv-pages.yml` publishes only `ZIPER-IPTV/site` from branch `ziper-iptv` using GitHub Pages. In repository Settings → Pages, set Build and deployment source to **GitHub Actions** if it is not already enabled. Push to `ziper-iptv` or run the workflow manually.

Expected URL: `https://digitalfoxstudios.github.io/abn-marketplace/`

## Playlist
Default source: https://github.com/iptv-org/iptv/blob/master/streams/in.m3u

This is a community index. It does not certify licensing or availability of individual channels. Use streams only where you have the rights/permission. Premium channel entries are not supplied.
