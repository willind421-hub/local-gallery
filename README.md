# Local Gallery

**English** | [한국어](README.ko.md) | [日本語](README.ja.md)

A read-only web gallery for local folders of generated artefacts — images, video, audio
and HTML reports — with one-click downloads of the original files.
Pure Python standard library, no dependencies, a single module.

## Contents

- [Problem](#problem)
- [Safeguards](#safeguards)
  - [Files and paths](#files-and-paths)
  - [File responses](#file-responses)
  - [Network and access](#network-and-access)
- [Design](#design)
  - [Functions](#functions)
  - [Path check order](#path-check-order)
  - [Thumbnails and streaming](#thumbnails-and-streaming)
  - [Token flow](#token-flow)
- [Quick start](#quick-start)
  - [Settings](#settings)
  - [Access token](#access-token)
  - [HTTP endpoints](#http-endpoints)
- [Running tests](#running-tests)
  - [Example](#example)
- [Limitations and non-goals](#limitations-and-non-goals)
  - [Out of scope](#out-of-scope)
  - [Security caveats](#security-caveats)
- [Origin](#origin)
- [License](#license)

## Problem

Scripts, renderers and AI agents keep writing results into output folders. You want to
look at them in a browser — a thumbnail grid, inline video, a download button for the
original — without installing a media server.

At the same time, the viewer must have no way to
[change, delete, or wander outside those folders](#files-and-paths).

Local Gallery separates the two roles:

- whatever produces files writes them;
- the gallery only reads and shows them.

[↑ Contents](#contents)

## Safeguards

### Files and paths

- **Read-only.**
  - Only `GET` is implemented.
  - `POST`/`PUT`/`DELETE` answer `405`, any other method `501`.
  - The code contains no call that writes, renames or deletes files.
  - Downloading an original is a read and is supported.
- **Confined to [registered roots](#settings).**
  - Refused: `..` segments, drive letters and other `:` segments (including NTFS
    alternate data streams), unregistered paths, percent-encoded traversal.
  - Also refused: symlinks/junctions that lead outside a root.
  - Containment is checked on the fully resolved path in a stable tree
    (see [Path check order](#path-check-order)).
  - Concurrent filesystem replacement is not secured (see the
    [filesystem race](#security-caveats) limitation).
- **Hidden and secret-looking entries stay invisible.**
  - Covered: dot files and names that look like credentials — `.env`, `*.pem`, `*.key`,
    `id_rsa`, names containing `token`, `secret`, `password`, `credential`, `auth.json`,
    browser `Cookies`/`Login Data`, `id_ed25519`, `id_ecdsa`, `.ppk`, `.kdbx`, `.jks`,
    `wallet.dat`, directories such as `.ssh`, `.aws`, `AppData`, …
  - They are left out of listings and cannot be fetched.
  - Not even through an alias such as a Windows 8.3 short name (`ENV~1`) or an
    innocent-looking symlink inside the root.
  - The filter matches names, not contents (see [Security caveats](#security-caveats)).

### File responses

- **Fixed inline allowlist, not platform MIME guesses.**
  - Only the raster image, video, audio and `.txt` extensions in
    [`_INLINE_TYPES`](src/local_gallery/gallery.py) are sent inline with a fixed MIME type.
  - Everything else (including SVG/HTML/XML, `.xht`, `.rdf`, `.xsd`, `.wsdl`, unknown
    extensions) is `application/octet-stream` + attachment +
    `Content-Security-Policy: default-src 'none'; sandbox`.
  - Every file response carries `X-Content-Type-Options: nosniff`.
  - This is a response policy, not a browser vulnerability guarantee.
  - SVG thumbnails may not render under the attachment policy.
- **Any file name downloads.**
  - `Content-Disposition` follows RFC 6266 / RFC 5987: an ASCII fallback plus the exact
    UTF-8 name in `filename*`.
  - Korean, Japanese or emoji names keep their name.
  - Quotes or CR/LF in a name cannot inject headers.

### Network and access

- **Local by default.** Binds `127.0.0.1` unless told otherwise (see [Settings](#settings)).
- **Host validation before authentication.**
  - Only the configured bind name/address and actual port are accepted (plus
    `localhost`/`127.0.0.1` for local binds).
  - Missing, duplicate or untrusted `Host` headers get `421`.
  - A wildcard bind does not permit arbitrary LAN hostnames.
  - A reverse proxy must forward an accepted local Host including its port.
- **Non-loopback requires a token.**
  - CLI/API refuse before binding when no token is set.
  - Only loopback IP literals and `localhost` qualify for the token-free bind.
- **Optional access token** with an HttpOnly session cookie (see
  [Access token](#access-token), [Token flow](#token-flow)).

[↑ Contents](#contents)

## Design

One module, [`local_gallery/gallery.py`](src/local_gallery/gallery.py): pure functions
that hold all the decisions, plus a thin `http.server` handler that calls them.

### Functions

All functions below are defined in [`gallery.py`](src/local_gallery/gallery.py).

| Function | Role | Explained in |
| --- | --- | --- |
| [`parse_roots(spec, default_root, default_name)`](src/local_gallery/gallery.py) | `NAME=PATH;NAME=PATH` → `{name: resolved dir}`; falls back to one default folder | [Settings](#settings) |
| [`is_hidden(name)`](src/local_gallery/gallery.py) | dot files, secret-looking names, protected directories | [Files and paths](#files-and-paths) |
| [`safe_resolve(roots, rel)`](src/local_gallery/gallery.py) | `ROOT/sub/path` → `(root, absolute path)` or `None` | [Path check order](#path-check-order) |
| [`list_dir(path)`](src/local_gallery/gallery.py) | folder listing without hidden entries, folders first, capped at 2000 | [Out of scope](#out-of-scope) |
| [`classify_ext(name)`](src/local_gallery/gallery.py) | `image` / `video` / `audio` / `other` for rendering | [Thumbnails and streaming](#thumbnails-and-streaming) |
| [`content_disposition(filename)`](src/local_gallery/gallery.py) | RFC 5987 attachment header value | [File responses](#file-responses) |
| [`render_roots_page`, `render_dir_page`](src/local_gallery/gallery.py) | HTML pages (all names escaped, all links percent-encoded) | [HTTP endpoints](#http-endpoints) |
| [`serve(roots, host=, port=, token=)`](src/local_gallery/gallery.py) | run the server until Ctrl+C | [Network and access](#network-and-access) |
| [`main(argv)`](src/local_gallery/gallery.py) | the `local-gallery` command | [Quick start](#quick-start) |

### Path check order

[`safe_resolve`](src/local_gallery/gallery.py) applies its layers in order:

1. unknown root name
2. `..`, `.` or `:` segment
3. hidden segment
4. `Path.resolve()` must stay inside the root
5. no hidden name on the resolved path

Because these are pure functions, the tests ([`tests/test_gallery.py`](tests/test_gallery.py))
call them directly as well as over HTTP.

### Thumbnails and streaming

- Thumbnails are the originals scaled by the browser (`<img loading="lazy">`).
- There is no server-side cache or transcoding.
- Files are streamed in 64 KiB chunks.

### Token flow

With `LOCAL_GALLERY_TOKEN` set (see [Access token](#access-token)):

- **Login.** First open `/?token=<value>`.
- **Cookie.** A successful page/file response issues
  `local_gallery=<random session ID>; Path=/; HttpOnly; SameSite=Strict; Max-Age=3600`,
  never the reusable login token.
- **Session lifetime.**
  - Session IDs are stored server-side in memory.
  - They are valid only on that server for an absolute one hour (navigation does not
    extend it).
  - At most 1024 sessions are retained; oldest sessions are evicted.
  - Restarting invalidates all sessions.
- **Checks.**
  - Links omit the login token.
  - A valid session or query token is required, otherwise `401`.
  - Login-token comparison is constant-time.
- **Headers.** All responses use `Cache-Control: no-store` and `Referrer-Policy: no-referrer`.

Cookie-related risks are listed under [Security caveats](#security-caveats).

[↑ Contents](#contents)

## Quick start

```bash
pip install .                 # or: pip install -e ".[test]" for development

cd path/to/outputs
local-gallery                 # serves the current folder at http://127.0.0.1:18140

# several folders, explicit names, another port
local-gallery --root renders=./renders --root /srv/reports --port 8080

python -m local_gallery --help
```

Open the printed URL. Folder cards lead to a grid with image thumbnails, inline video and
audio players, and a ⬇ button that downloads the original.

### Settings

| Setting | CLI | Environment | Default |
| --- | --- | --- | --- |
| Folders | `--root [NAME=]PATH` (repeatable) | `LOCAL_GALLERY_ROOTS="NAME=PATH;NAME=PATH"` | current directory |
| Bind address | `--host` | `LOCAL_GALLERY_HOST` | `127.0.0.1` |
| Port | `--port` | `LOCAL_GALLERY_PORT` | `18140` |
| [Access token](#access-token) | — | `LOCAL_GALLERY_TOKEN` | none (open on localhost) |

Choosing roots:

- `--root` takes precedence over `LOCAL_GALLERY_ROOTS`.
- A root without `NAME=` is named after its folder; two roots with the same name are rejected.
- Only an **unset** `LOCAL_GALLERY_ROOTS` permits cwd fallback.
- An explicitly set empty, malformed or nonexistent registry with no valid directories
  fails before serving.[^parse-roots]
- Implicit home/drive roots are refused; deliberately serving one requires `--root`.
- Even another cwd can contain private files: prefer a dedicated output folder.

A non-loopback `--host` needs a token; see [Network and access](#network-and-access).

### Access token

- The CLI reads the token from the environment, not a command-line argument (so it is not
  in process arguments).
- Do not type a literal secret into shell history.
- Use a random URL-safe ASCII value:

```bash
export LOCAL_GALLERY_TOKEN="$(python -c 'import secrets; print(secrets.token_urlsafe(24))')"
local-gallery
# open http://127.0.0.1:18140/?token=<the same value> once; the cookie keeps the session
```

PowerShell: `$env:LOCAL_GALLERY_TOKEN = python -c "import secrets; print(secrets.token_urlsafe(24))"`

What happens after the first visit is described in [Token flow](#token-flow).

- No token is shipped or generated by default.
- The token is a second line of defence, not a replacement for network access control:
  - there is no TLS ([Out of scope](#out-of-scope));
  - the first URL contains the token once ([Security caveats](#security-caveats)).

### HTTP endpoints

| Request | Result |
| --- | --- |
| `GET /` | one card per root |
| `GET /view?path=ROOT/sub/dir` | folder grid |
| `GET /raw?path=ROOT/sub/file` | inline only for the [fixed allowlist](#file-responses); all other files are attachments |
| `GET /raw?path=ROOT/sub/file&download=1` | the file as an attachment |

Refusals:

| Code | Meaning | See |
| --- | --- | --- |
| `401` | token required | [Token flow](#token-flow) |
| `403` | path rule violation | [Files and paths](#files-and-paths) |
| `404` | missing | |
| `405` | write method | [Files and paths](#files-and-paths) |
| `421` | untrusted Host | [Network and access](#network-and-access) |

[↑ Contents](#contents)

## Running tests

```bash
python -m venv .venv
. .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e ".[test]"
pytest -q
```

Test files: [`test_gallery.py`](tests/test_gallery.py),
[`test_security_regressions.py`](tests/test_security_regressions.py),
[`test_cli.py`](tests/test_cli.py), [`test_demo.py`](tests/test_demo.py).

Some tests depend on the operating system and skip when it cannot provide the setup:

- symlinks (Windows without Developer Mode or admin rights; directory tests fall back to an
  NTFS junction there);
- Windows 8.3 short names (only when enabled on the volume).

### Example

```bash
python examples/demo.py          # synthetic folder, real server, prints what it gets back
python examples/demo.py --keep   # same, then keeps serving so you can browse it
```

Source: [`examples/demo.py`](examples/demo.py). A mismatch exits nonzero.

<details>
<summary>What the demo builds and checks</summary>

- **Builds**, in a temporary folder: a PNG gradient, a Korean-named HTML report, a note,
  a `.xht` attachment and synthetic hidden `.env`/`auth.json`.
- **Asserts**: listing/download links, bytes, RFC 5987 headers, attachment policy and
  refusals (`../`, `%2e%2e`, `.env`, `auth.json`, `POST`).
- **Then** prints the responses.

</details>

[↑ Contents](#contents)

## Limitations and non-goals

### Out of scope

- **No upload, delete, rename or editing** — by design.
- **No TLS and no user accounts.**
  - Keep it on `127.0.0.1`.
  - For remote access use a VPN or an authenticated reverse proxy rather than binding a
    public interface.
- **No server-side thumbnails, transcoding or pagination.**
  - Large folders of large images are heavy for the browser.
  - Listings stop at 2000 entries per folder.
- **No `HEAD` or HTTP `Range` support.**
  - Seeking in long videos may be limited.
  - Some browsers may refuse to stream video.

### Security caveats

- **Cookies are not port-isolated.**
  - Another service on the same host can receive this live session ID and replay it to the
    issuing gallery until expiry.
  - HttpOnly/SameSite do not prevent that; the login token is no longer exposed, but
    session theft remains.
  - Use a dedicated gallery hostname not shared with untrusted services (and configure the
    accepted bind/forwarded Host — see [Network and access](#network-and-access)).
  - Cookies on different gallery ports can also overwrite each other.
  - This HTTP server does not mark cookies Secure.
  - The first token URL can remain in browser history; headers do not erase it.
  - There is no per-session logout endpoint; restart or expiry invalidates sessions
    (see [Token flow](#token-flow)).
- **The hidden-file filter matches names, not contents.**
  - Do not point a root at a folder that holds secrets under ordinary names.
- **Filesystem race remains.**
  - Validation/`stat`/`open` are separate path operations, not a root-relative safe-handle
    traversal.
  - A concurrent writer replacing files, symlinks or junctions can change what is read,
    escape the checked tree or invalidate response size.
  - Serve trusted stable copies, with writers stopped or the tree made read-only by the
    operator; the gallery does not create a snapshot or enforce that.
  - Stable-link tests are not proof of race safety.
  - Do not serve an attacker-writable tree.
- **Outside symlinks can appear in listings.**
  - A listing may show a symlink whose target is outside the root (with the target's size);
    opening it is refused.

[↑ Contents](#contents)

## Origin

Local Gallery was originally developed as part of willind, a personal AI assistant
project, where it displayed the images, videos and reports the assistant produced.

This repository is a standalone extraction: project-specific paths and names were replaced
with options, and the tests were ported to synthetic fixtures.

[↑ Contents](#contents)

## License

Apache License 2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).

[↑ Contents](#contents)

[^parse-roots]: [`parse_roots`](src/local_gallery/gallery.py) still ignores individual invalid entries and keeps valid ones for API compatibility.
