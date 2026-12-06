# flexpondi.com — static holding page

Single-page static site for flexpondi.com, served by GitHub Pages, DNS on Bunny.net.

The live WordPress site was a single under-construction holding page (UnderConstructionPage
plugin, Mad Designer theme); this repo is a byte-faithful static re-host of that page:
the HTML with local asset paths, the plugin theme CSS/fonts/images self-hosted under
`assets/ucp/`, the Bunny Fonts stylesheet kept as an external link. No WordPress
chrome, no wp-login/wp-admin, no feeds.

Custom domain: `www.flexpondi.com` (CNAME file added at cutover; apex redirects to www).
Ticket: #AH3D — https://github.com/sjultra/wwwflexpondi
