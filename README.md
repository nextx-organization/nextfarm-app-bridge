# @nextfarm/app-bridge

Talk to NextFarm from a page your app shows **inside** the product — app pages, modals, record tabs and
home widgets declared in `nextfarm.app.json`.

```bash
npm install @nextfarm/app-bridge
```

```html
<!-- or without a bundler -->
<script src="https://cdn.jsdelivr.net/npm/@nextfarm/app-bridge@2/dist/app-bridge.min.js"></script>
<script>NextFarm.createApp().then(nf => nf.toast.show('Xin chào'))</script>
```

## Manifest

```json
{
  "embed": {
    "origins": ["https://your-app.example.com"],
    "bridge": 2,
    "capabilities": ["navigate", "pick"]
  }
}
```

`bridge: 2` keeps the session token off the URL — your page asks for it with `getSessionToken()`.
No third-party cookies are needed, so the page works in Safari and iOS.

## Usage

```ts
import { createApp, BridgeError } from '@nextfarm/app-bridge'

try {
  const nf = await createApp()
  const ctx = await nf.context()            // { surface, record, user, locale, theme, ... }

  // Call your own backend; the token is a 60-second ES256 JWT (aud = your client_id).
  const res = await nf.fetch('/api/plots', { method: 'POST', body: JSON.stringify({ seasonId: ctx.record?.id }) })

  nf.saveBar.show()
  nf.on('saveBar.save', async () => { await save(); nf.saveBar.hide(); nf.toast.show('Đã lưu', { tone: 'success' }) })

  const growers = await nf.pickRecords({ type: 'growers.grower', multiple: true })   // needs "pick"
  if (await nf.confirm({ title: 'Xoá liên kết?', danger: true })) { /* ... */ }
  await nf.record.refresh()
} catch (e) {
  if (e instanceof BridgeError && e.code === 'not_embedded') showStandaloneLogin()
}
```

| Method | Needs capability | Where |
|---|---|---|
| `context()`, `getSessionToken()`, `fetch()` | — | everywhere |
| `toast.show`, `loading`, `confirm`, `resize`, `close`, `saveBar.*`, `clipboard.write` | — | everywhere |
| `navigate(path)`, `openRecord(type, id)` | `navigate` | everywhere |
| `pickRecords({ type, multiple })` | `pick` | everywhere |
| `insertText(text)` / `insertAttachment({ url, name })` | — / `composer` | chat composer |
| `record.get(fields)` | `record.read` | record surfaces |
| `record.refresh()` | — | record surfaces |
| `print(url)` | `print` | everywhere (URL on your origin) |

Events: `theme.changed`, `locale.changed`, `record.updated`, `saveBar.save`, `saveBar.discard`.

## Security

- Messages are only accepted from the NextFarm host origin and only sent to it.
- `navigate` only accepts in-product paths; `print` only accepts URLs on your own origin.

Docs: https://developers.nextfarm.vn/docs/apps

## UI kit (`/ui`)

Embedded pages look like NextFarm — same tokens, light/dark follows the user's theme.

```html
<script src="https://cdn.jsdelivr.net/npm/@nextfarm/app-bridge@2/dist/app-bridge.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@nextfarm/app-bridge@2/dist/app-ui.min.js"></script>
<script>NextFarm.createApp().then(nx => NextFarmUI.mountUi({ app: nx }))</script>
```

Plain `button`, `input`, `select`, `textarea`, `table` are styled; components `<nx-card>`, `<nx-badge>`, `<nx-banner>`,
`<nx-stat>`, `<nx-empty>`, `<nx-spinner>`, `<nx-tabs>`.
