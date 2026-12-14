# limonluk.com

The website for **Limonluk**, a soft, dusky colour scheme for terminals and editors with a dark variant (**Gece**) and a light variant (**Sabah**). Built with [Astro](https://astro.build) and deployed to GitHub Pages.

## Develop

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
```

## Where things live

| Path | What it is |
| --- | --- |
| `src/data/palette.json` | The palette: interface colours and the 16 ANSI colours for each variant. The picker's RGB, HSL and OKLCH values are computed from these hex values at build time (`src/lib/color.ts`). |
| `src/data/ports.json` | Every port shown on the home page. Set `status` to `available` once its repo exists under [limonluk-theme](https://github.com/limonluk-theme); `upstream` is the Rosé Pine repo it is adapted from (or `null`). |
| `src/components/` | The logo, terminal preview, palette picker and ports listing. |
| `public/CNAME` | Custom domain for GitHub Pages (`limonluk.com`). |

## Deploying

Pushes to `main` build and deploy through `.github/workflows/deploy.yml`. In the repository settings, set **Pages → Source** to **GitHub Actions**, and point `limonluk.com` at GitHub Pages in DNS.

## Credits

Limonluk is adapted from [Rosé Pine](https://rosepinetheme.com) by the Rosé Pine team, whose neutrals, character and ecosystem of ports it builds on. Each port credits the Rosé Pine repository it comes from. Please support [the Rosé Pine project](https://github.com/rose-pine).

## Licence

MIT. See [LICENSE](LICENSE).
