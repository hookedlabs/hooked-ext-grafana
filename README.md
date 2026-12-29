# Grafana views for hooked

A [hooked](https://github.com/hookedlabs/hooked) extension. Install it from the Store tab of the
Extensions page, or with Install from git and `https://github.com/hookedlabs/hooked-ext-grafana`.
The floating window is drawn by hooked's desktop app, which shows it while this extension is on.

Prometheus / Mimir (PromQL) and Loki (LogQL) queries drawn live in a floating window of the
apps, refreshed on a timer. Three ways in:

- **`show_query`** (agent tool): the session asks hooked to open a view.
- **View on a tool chip**: a `…__grafana_query_prometheus|loki` call (or a `show_query` call) of a
  session, once it has a result. The window first shows the result the session got, then re-runs it.
- **View on a code block**: ```` ```promql datasource=mimir-prod range=6h ```` and
  ```` ```logql ````; a block without `datasource=` (or `ds=`) has no View.

hooked signs in to mcp-gateway once, through the browser, with its own client: it never reads the
CLI's credentials. A refresh keeps the range's length and ends it now, so the view slides.

Contributing: see [AGENTS.md](AGENTS.md).

## Develop

```bash
npm ci && npm test                        # the tests (vitest)
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

## Versions

A release is a tag `vX.Y.Z` on `main`, with the same version in `extension.json`.
