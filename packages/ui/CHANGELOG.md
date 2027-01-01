# @aiontheballot/ui

## 0.5.6

### Patch Changes

- 937f6b0: Dependencies bump
- Updated dependencies [937f6b0]
  - @aiontheballot/domain@0.18.2

## 0.5.5

### Patch Changes

- 2972c53: Dependencies bump
- 544c2ab: Dependencies bump
- Updated dependencies [2972c53]
- Updated dependencies [544c2ab]
  - @aiontheballot/domain@0.18.1

## 0.5.4

### Patch Changes

- Updated dependencies [85ab98e]
  - @aiontheballot/domain@0.18.0

## 0.5.3

### Patch Changes

- Updated dependencies [31bf143]
  - @aiontheballot/domain@0.17.1

## 0.5.2

### Patch Changes

- Updated dependencies [8c9cf6b]
  - @aiontheballot/domain@0.17.0

## 0.5.1

### Patch Changes

- 4fad3dd: On a phone, the election summary shows each party with a logo by its logo alone, its name kept for screen readers,
  and shows that it scrolls sideways: a shadow at its end while there is more to see, and one along the party column
  once scrolled.

## 0.5.0

### Minor Changes

- e2f139e: The site's mark: a ballot marked «IA» («AI» in English) going into a transparent ballot box, beside the name in every
  page's header, on the coming-soon page and its share image, beside the site's name on every election card, and as the
  default site icon, the admin's included.

## 0.4.13

### Patch Changes

- Updated dependencies [4861bfe]
  - @aiontheballot/domain@0.16.7

## 0.4.12

### Patch Changes

- 267ab61: Dependencies bump
- Updated dependencies [267ab61]
  - @aiontheballot/domain@0.16.6

## 0.4.11

### Patch Changes

- 7de5d6a: Dependencies bump
- Updated dependencies [7de5d6a]
  - @aiontheballot/domain@0.16.5

## 0.4.10

### Patch Changes

- bbc752a: Dependencies bump
- Updated dependencies [bbc752a]
  - @aiontheballot/domain@0.16.4

## 0.4.9

### Patch Changes

- 8a14730: Dependencies bump
- Updated dependencies [8a14730]
  - @aiontheballot/domain@0.16.3

## 0.4.8

### Patch Changes

- 705210c: Dependencies bump
- Updated dependencies [705210c]
  - @aiontheballot/domain@0.16.2

## 0.4.7

### Patch Changes

- 41136b9: Dependencies bump
- Updated dependencies [41136b9]
  - @aiontheballot/domain@0.16.1

## 0.4.6

### Patch Changes

- Updated dependencies [3859ae8]
  - @aiontheballot/domain@0.16.0

## 0.4.5

### Patch Changes

- Updated dependencies [bda934d]
- Updated dependencies [c7a7105]
  - @aiontheballot/domain@0.15.0

## 0.4.4

### Patch Changes

- 1ffae74: Dependencies bmp
- Updated dependencies [1ffae74]
  - @aiontheballot/domain@0.14.1

## 0.4.3

### Patch Changes

- Updated dependencies [83137c3]
  - @aiontheballot/domain@0.14.0

## 0.4.2

### Patch Changes

- Updated dependencies [f5ab992]
  - @aiontheballot/domain@0.13.0

## 0.4.1

### Patch Changes

- Updated dependencies [d7e62ac]
  - @aiontheballot/domain@0.12.0

## 0.4.0

### Minor Changes

- 3854bad: Country admins choose their site's colour in Settings, and the public site and its share images take it, with the
  text that reads on it; parties' colours show beside their names on the share images (PLAN R178).

### Patch Changes

- 3d17625: A site's own colour keeps focus rings, borders and the coming-soon page's button visible on it, the public site
  checks a site's colours again as it loads them, and the colour form's reset and contrast ratio read right (PLAN R178).
- Updated dependencies [3d17625]
- Updated dependencies [3854bad]
  - @aiontheballot/domain@0.11.0

## 0.3.0

### Minor Changes

- b869a83: The public site's election pages (PLAN R125): the scorecard, with a table on desktops and cards per party or per
  criterion on phones, and the party, criterion, cell and methodology pages, every cell able to show "pending", from a
  new public election route in the API. The fixed rating visuals. Security headers on every response (R126); per-site
  sitemaps and robots, and the page's language in `<html lang>` (R127).

## 0.2.1

### Patch Changes

- 7ba5873: Dependencies bump

## 0.2.0

### Minor Changes

- 2f43760: A tenant's home is now its coming-soon page, in PauseAI's brand: the tenant's name, what the site will do, the next
  public election and the operator's links, all from data, in Spanish and English, on a desktop and a phone. The API
  serves it at `GET /public/tenants/{slug}/home` (read as `aiontheballot_web`); the web app caches each tenant's copy
  and keeps it when the API fails. The shared preset gains the brand colours as semantic tokens, contrast-tested, and
  the self-hosted fonts. The e2e suite checks the page with axe at both sizes.

## 0.1.0

### Minor Changes

- 85ada24: Add the shared Panda preset (@aiontheballot/ui) and the public and admin Next.js skeletons: a translated placeholder page,
  an unlogged /healthz, zoom left enabled, and no cookies or X-Powered-By on the public app. Add the "coming soon"
  message. Build packages without composite/incremental output so a JSON-only change can never leave stale
  declarations.

### Patch Changes

- e13c986: Move to @slango.configs/typescript 3.0.0 and @slango.configs/vitest 2.1.0: drop the composite/incremental overrides
  and the i18n JSON include they required, and write the Vitest configs in TypeScript.
- ff9135a: Build the UI package on install, so the web and admin Panda codegen can load its preset on a clean checkout. CI's first
  run failed at `pnpm install` because `dist/` did not exist yet.
