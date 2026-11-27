# DeadHUD storage page

DeadHUD keeps its settings in the `localStorage` of this page, which the
game's built-in browser (Steam's CEF) holds on the player's PC. DeadHUD
loads the page in a hidden `CitadelHTMLPanel` and talks to it through the
URL fragment and the page title. The fragment is never sent to the server,
so the server only serves the file; it never sees settings.

Published at `https://kasper-nil.github.io/deadhud-storage/v1/` from the
repo `kasper-nil/deadhud-storage`. The source and tests live in the
`deadlock-mods` repo (`web/deadhud-storage/`,
`mods/deadhud/tests/storage_page.test.mjs`).

## Protocol DH1

Request, set as the fragment (`SetURL(page + "#" + request)`):

```
DH1.<op>.<id>.<payload>.<sum>
```

- `op`: `hello`, `load`, `save` or `clear`.
- `id`: the request's id, 1 to 32 characters of `[A-Za-z0-9_-]`.
- `payload`: base64url (no padding) of UTF-8 JSON. Empty for every op but
  `save`, whose payload is a JSON object of at most 32 KB.
- `sum`: FNV-1a 32 of `<op>.<id>.<payload>`, as 8 lowercase hex digits.

Reply, set as `document.title`:

```
DH1.<id>.<ok|err>.<base64url of UTF-8 JSON>
```

| op      | ok reply                          | effect                                  |
|---------|-----------------------------------|-----------------------------------------|
| `hello` | `{"protocol":"DH1","key":"..."}`  | none                                    |
| `load`  | the stored object, or `null`      | none                                    |
| `save`  | `{"saved":true}`                  | old value to `.prev`, payload to the key |
| `clear` | `null`                            | old value to `.prev`, key removed       |

Every malformed request (wrong tag, id, base64url, checksum, op, or a
payload where none belongs) gets an `err` reply with `{"error": "..."}`
and writes nothing. When the id cannot be read, the reply uses id `0`.
The page handles the fragment on `load` and on `hashchange`.

Storage keys: `deadhud.settings.v1` and `deadhud.settings.v1.prev`. Every
page under `kasper-nil.github.io` shares one origin, so keys are
namespaced. The page reads no other key.

## Changing the protocol

Never change `v1/` in a way an older DeadHUD build would misread. A new
protocol ships as `v2/index.html` beside it; `v1/` stays up.

## Publishing

1. Run the tests:
   `nix develop -c node tools/deadhud_test.mjs mods/deadhud storage_page`.
2. Copy this folder's contents (`README.md`, `v1/`) to the root of the
   `kasper-nil/deadhud-storage` repo, commit and push to `main`.
3. GitHub Pages serves `main` from the root. Check:
   `curl -s https://kasper-nil.github.io/deadhud-storage/v1/ | diff - web/deadhud-storage/v1/index.html`.
