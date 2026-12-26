# ndkhrapov.net

The plain HTML link directory lives in `me/index.html` and is served at
[me.ndkhrapov.net](https://me.ndkhrapov.net/). It has six main links followed
by an alphabetical list of other profiles. The apex homepage redirects there,
and former directory addresses go directly to the links.

## Hosting and deploy

The site is self-hosted, not on GitHub Pages:

- **Domain:** registered at reg.ru, with DNS managed on Cloudflare. The `ndkhrapov.net` record points at the home router's public IP.
- **Router:** a MikroTik hAP ax³ forwards incoming HTTP (80) and HTTPS (443) traffic to a container running on the router (on the `192.168.x.x` container network).
- **Web server:** that container runs [Caddy](https://caddyserver.com/), which serves the files from this repository and handles TLS.

Deploys from `main` are manual. The public routes are defined in the
[Caddy snippet](.github/self-host/me.Caddyfile). The separate home-network
page at `links.lan` uses `links/directory.css` and the root `favicon.svg`.

## License

GPL-3.0, see [LICENSE](LICENSE).
