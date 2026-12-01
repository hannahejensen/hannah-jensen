# Hannah's psychology portfolio

Plain HTML and CSS, nothing to build. Same hosting as danekeckley.com: GitHub Pages, with DNS at the domain registrar.

- `site/` is the website. Only this folder is published to the web.
- `Images/` and `_incoming/` hold raw files (CV, photos, papers). Git ignores both, so they are never uploaded.

## Going live at hannah-jensen.com

The domain was registered at Wix on 2026-12-01. Keep auto-renew on.

1. On the GitHub account that owns the repo (Hannah), verify the domain: GitHub profile picture > Settings > Pages > Add a domain > `hannah-jensen.com`. Add the TXT record it shows in Wix DNS, then click Verify. This stops anyone else claiming the domain.
2. On that same account, create the public repo, push `main`, and set Pages to GitHub Actions with custom domain `hannah-jensen.com`.
3. In Wix: Domains > hannah-jensen.com > Manage DNS Records. Replace what is there:

| Type  | Host | Remove (Wix default) | Set to |
|-------|------|----------------------|--------|
| A     | @    | 185.230.63.107, .171, .186 | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 (four records) |
| CNAME | www  | initial.wixdns.net (Wix default) | hannahejensen.github.io |

   Leave the NS and SOA records alone.
4. When GitHub finishes its DNS check and certificate, tick **Enforce HTTPS** in the repo's Pages settings.

If the repo is made private on a free GitHub plan, Pages is unpublished and the site goes down.
