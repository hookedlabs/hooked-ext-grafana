# AGENTS.md for Grafana views

This repository is the `grafana` extension of [hooked](https://github.com/hookedlabs/hooked). hooked installs it from git and loads it at runtime, with no rebuild and no restart. What it does for a user is in [README.md](README.md); this file is for whoever changes it.

<!-- common:start — the same block in every hookedlabs extension; change it everywhere at once -->
## Contributing

- **Never push to `main`.** Everything lands through a pull request.
- Write all code in English: identifiers, comments, commit messages.
- A PR body is a plain list of the user-visible changes, one line each. Leave out implementation
  details: the diff already shows them.

## Rules every extension follows

The contract (`extension.json`, `ctx`, `tools.cjs`, `settings.json`, `contributes`, declarative
views) is hooked's [docs/extensions.md](https://github.com/hookedlabs/hooked/blob/main/docs/extensions.md).
Read the part you touch before changing it.

- **Import only `node:` modules and the extension's own files.** hooked refuses any other import
  and installs no dependencies: a library is copied into the extension. `devDependencies` are for
  the tests only.
- **Server code reaches hooked through `ctx` only**, never by importing one of hooked's files.
- **The extension runs inside the hooked service**, with access to every session and to the disk.
  Keep background work cheap, and make `stop()` undo what `start()` did.
- **Loops that launch sessions or processes run only in the service** (`ctx.service`), never in a
  dev server next to it.
- **Never mutate `process.env`**: the sessions the service resumes would inherit it.
- Keep the extension's data in its own folder under `ctx.hookedDir`.
- A page is a declarative view (`desktop.view`). Native UI needs code in hooked's apps, which an
  extension cannot bring (see "Code that lives in hooked" below).
- **Settings keys never move** once released. `settings.json` declares them; hooked keeps their
  values on disk while the extension is off or uninstalled.
- **Tools are part of every session's prompt prefix.** A tool's name, description, schema and place
  (`after`), and the text of `instructions(settings)`, stay byte for byte the same: any change costs
  every session launched or resumed afterwards one re-cache. Change them only on purpose, and say so
  in the PR.

## Check and release

```bash
npm test                                  # the tests
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with `npm ci` done; the check only uses temporary
folders. Where the tests drive hooked's own modules, `npm test` needs it too: the README's Develop
section gives the exact commands. CI runs both on every pull request, and every Monday against hooked's `main`: a red Monday
run means hooked changed under the extension.

A release is a tag `vX.Y.Z` on `main`, with the same `version` in `extension.json`. hooked installs
the newest tag that is not a pre-release (`v2.0.0-rc.1` is one).
<!-- common:end -->

## Code that lives in hooked

The floating window and its View buttons are native code of the apps; `contributes.toolChip` and
`contributes.codeBlock` only declare them. They are hidden while the extension is off.

- hookedlabs/hooked: the window (`desktop/src/querywin.rs`), and `/api/query-result`
  (`src/routes/api/query-result/`), a core forward to `/api/grafana/result` that the apps still read.
- hookedlabs/hooked-android: the query window (`ui/QueryWindow.kt`, `state/QueryWin.kt`).

A change of the `showQuery` event or of `/api/grafana/result` needs a matching pull request there.

## Rules and traps

- **`show_query` keeps its historical place**, after `show_audio` / `get_digest` (`after` in
  `tools.cjs`), so the prompt prefix of sessions does not move. It posts to `/api/grafana/show`,
  which sends the apps the `showQuery` event (and `extensionWindow`, through `ctx.openWindow`).
- **hooked is its own MCP client of mcp-gateway.** It signs in once through the browser (dynamic
  client registration + PKCE, callback on the dashboard's own origin, `/api/grafana/callback`) and
  keeps its tokens in `HOOKED_DIR/grafana-gateway.json` (mode 0600, where they always lived). The
  CLI's credentials are never read.
- **The window first shows the result the session got**, read back through its engine's `toolCall`
  (`/api/grafana/result`), then hooked can re-run it.
- **A refresh re-runs the query with a range of the same length ending now**, so the view slides.
- **A large result lives in `<session>/tool-results/`**, in two formats depending on the CLI version
  (raw text, or the content blocks as JSON).
- **Incognito**: a window opened from the server names its session, so a client in incognito can
  skip it unless that session is on screen.
- A code block without `datasource=` (or `ds=`) on its info-string offers no View.
