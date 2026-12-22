# root: tui

*Community 0 | 5 files | cohesion 0.60*

## Definition

This community groups 5 file(s) rooted at `root` with dominant language py (cohesion 0.60). Central symbols: `BookmarksScreen`, `FormScreen`, `Gopher2Connection`, `GopherCommands`, `GopherTUI`, `Identity`, `Page`, `SecureSession`. Core file: [`tui.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py) (84 symbols). Documented purpose: Author: Gris Iscomeback Email: grisiscomeback[at]gmail[dot]com License: GPL v3  Description: convenience launcher for the Gopher 2.0 server..

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`app.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/app.py) | py | utility | 0 | yes |
| [`client.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py) | py | infrastructure | 34 | yes |
| [`identity.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py) | py | utility | 21 | yes |
| [`tests/test_smoke.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tests/test_smoke.py) | py | testing | 4 | no |
| [`tui.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py) | py | utility | 84 | yes |

## Key Symbols

- `SecureSession` (class, [`client.py:26`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L26)) `class SecureSession` - Negotiates an ephemeral AES key via ECDH (X25519) and HKDF.
- `__init__` (method, [`client.py:34`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L34)) `def __init__(self)`
- `get_public_key_fingerprint` (method, [`client.py:40`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L40)) `def get_public_key_fingerprint(self)` - Return the SHA256 fingerprint of the public key.
- `get_public_key_bytes` (method, [`client.py:49`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L49)) `def get_public_key_bytes(self)` - Return the serialized public key (32 bytes).
- `derive_shared_key` (method, [`client.py:56`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L56)) `def derive_shared_key(self, peer_public_key_bytes)` - Deriva la clave compartida usando ECDH + HKDF.
- `encrypt` (method, [`client.py:77`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L77)) `def encrypt(self, plaintext)` - Encrypt plaintext -> nonce (12) + ciphertext + tag (16).
- `decrypt` (method, [`client.py:87`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L87)) `def decrypt(self, data)` - Decrypt nonce + ciphertext -> plaintext.
- `decrypt_response` (function, [`client.py:103`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L103)) `def decrypt_response(b64_data)`
- `get_known_hosts_path` (function, [`client.py:119`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L119)) `def get_known_hosts_path()`
- `save_server_fingerprint` (function, [`client.py:122`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L122)) `def save_server_fingerprint(host, port, fingerprint)`
- `get_saved_fingerprint` (function, [`client.py:127`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L127)) `def get_saved_fingerprint(host, port)`
- `forget_server_fingerprint` (function, [`client.py:141`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L141)) `def forget_server_fingerprint(host, port)`
- `_term_width` (function, [`client.py:155`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L155)) `def _term_width(default)`
- `recv_exact` (function, [`client.py:163`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L163)) `def recv_exact(sock, n)`
- `socks5_connect` (function, [`client.py:173`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L173)) `def socks5_connect(proxy, host, port, timeout)` - Open a SOCKS5 tunnel (Tor: 127.0.0.1:9050) to host:port.
- `get_identity` (function, [`client.py:208`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L208)) `def get_identity()`
- `Gopher2Connection` (class, [`client.py:216`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L216)) `class Gopher2Connection` - Persistent encrypted connection (X25519 + HKDF + AES-256-GCM).
- `__init__` (method, [`client.py:220`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L220)) `def __init__(self, host, port, socks, trust_prompt, timeout)`
- `_open_socket` (method, [`client.py:231`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L231)) `def _open_socket(self)`
- `connect` (method, [`client.py:236`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L236)) `def connect(self)`
- `_fetch_once` (method, [`client.py:278`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L278)) `def _fetch_once(self, selector, width, sign)`
- `fetch` (method, [`client.py:304`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L304)) `def fetch(self, selector, width, sign)`
- `close` (method, [`client.py:319`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L319)) `def close(self)`
- `fetch_frames` (function, [`client.py:329`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L329)) `def fetch_frames(conn, base_selector, max_frames)`
- `fetch_gopher2` (function, [`client.py:341`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L341)) `def fetch_gopher2(url, socks, trust_prompt)` - Return (content, host, port, connection) so animation can follow.
- `play_animation_if_needed` (function, [`client.py:364`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L364)) `def play_animation_if_needed(base_selector, host, port, session)` - Play the animation if base_selector == '/anim'.
- `extract_links` (function, [`client.py:467`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L467)) `def extract_links(content)` - Split machine block LINKS:a\|b -> (clean text, [urls]).
- `extract_forms` (function, [`client.py:477`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L477)) `def extract_forms(content)` - Separa bloques FORM:{json} -> (texto limpio, [forms]).
- `build_query` (function, [`client.py:494`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L494)) `def build_query(action, answers)` - action + dict -> '/base?k=v&...' con quote. Sin cookies.
- `display_content` (function, [`client.py:503`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L503)) `def display_content(content)` - Display content. Multi-frame GIFs are animated. Returns (links, forms).

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 6
- Cross-boundary resolved imports (EXTRACTED): 4

## Connections

- [EXTRACTED] depends_on community 0 <-> 1 (strength 0.9): Extracted import edge crosses communities: client.py imports image_renderer.py.
- [INFERRED] bridges community 1 <-> 0 (strength 0.7): Inferred cross-community bridge: ansi_widgets.py reaches client.py in 3 hops.
- [INFERRED] bridges community 1 <-> 0 (strength 0.7): Inferred cross-community bridge: ansi_widgets.py reaches tests/test_smoke.py in 3 hops.
- [INFERRED] bridges community 1 <-> 0 (strength 0.7): Inferred cross-community bridge: ansi_widgets.py reaches tui.py in 3 hops.
- [INFERRED] bridges community 0 <-> 1 (strength 0.7): Inferred cross-community bridge: app.py reaches server.py in 3 hops.
- [INFERRED] bridges community 1 <-> 0 (strength 0.6): Inferred cross-community bridge: ansi_widgets.py reaches app.py in 4 hops.
- [INFERRED] shares_context community 0 <-> 2 (strength 0.5): Inferred shared context (layer utility) with no import path between community 0 (root: tui) and community 2 (orphans).

## Risks

- [layer strict] [`tests/test_smoke.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tests/test_smoke.py) (testing) -> [`image_renderer.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py) (presentation)
- [dataflow UNCHECKED_ALLOC] [`identity.py:50`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L50) `load_or_create` `fd`: Result of allocator stored in `fd` is never checked against NULL.

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`tests/test_smoke.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tests/test_smoke.py))? What purpose do they serve?
- What would break if the most connected file in root: tui changed?
- Should root: tui be split, given cohesion 0.60?

## Sources

- [`app.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/app.py)
- [`client.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py)
- [`identity.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py)
- [`tests/test_smoke.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tests/test_smoke.py)
- [`tui.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py)
