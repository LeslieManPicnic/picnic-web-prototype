# Picnic web prototype

Static mobile browser prototype. Content snapshot: 2 December 2026.
Only Home and Search are enabled; submit douchegel or tandpasta to explore
product results and details. Orders, prices and promotions are prototype
scenarios and dated snapshots, not a live shopping or checkout service.

This publishing repository contains only the built site, split into archive
parts for browser upload. GitHub Actions verifies and extracts them before
deploying. Site assets are bundled; visitors need no account.

For updates: in the source web project run pnpm check, pnpm build:pages,
then python3 scripts/prepare-pages-publish.py. Replace every site.part-*
file and site.sha256 together; remove obsolete parts. Commit and verify
the Pages deployment. Do not edit compiled JavaScript or upload the whole
Creative OS workspace. Source and editable handover are maintained separately.

Enable Settings → Pages → GitHub Actions. Use the URL displayed there after
a successful deployment. The intended project path is /picnic-web-prototype/.
Assets remain their respective owners' property; no new license is granted.
