# API

## ansi_widgets.py
Imported by: [`server.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py)
- `bar_chart` (function) [`ansi_widgets.py:20`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L20) `def bar_chart(data, width, max_bar_width, color_map)`
- `bordered_panel` (function) [`ansi_widgets.py:75`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L75) `def bordered_panel(title, content, style)`
- `progress_bar` (function) [`ansi_widgets.py:101`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L101) `def progress_bar(value, max_val, width)`
- `ansi_time_theme` (function) [`ansi_widgets.py:111`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L111) `def ansi_time_theme()`

## client.py
Depends on: [`identity.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py), [`image_renderer.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py)
Imported by: [`tests/test_smoke.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tests/test_smoke.py), [`tui.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py)
- `SecureSession.__init__` (method) [`client.py:34`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L34) `def __init__(self)`
- `SecureSession.get_public_key_fingerprint` (method) [`client.py:40`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L40) `def get_public_key_fingerprint(self)` -- Return the SHA256 fingerprint of the public key.
- `SecureSession.get_public_key_bytes` (method) [`client.py:49`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L49) `def get_public_key_bytes(self)` -- Return the serialized public key (32 bytes).
- `SecureSession.derive_shared_key` (method) [`client.py:56`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L56) `def derive_shared_key(self, peer_public_key_bytes)` -- Deriva la clave compartida usando ECDH + HKDF.
- `SecureSession.encrypt` (method) [`client.py:77`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L77) `def encrypt(self, plaintext)` -- Encrypt plaintext -> nonce (12) + ciphertext + tag (16).
- `SecureSession.decrypt` (method) [`client.py:87`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L87) `def decrypt(self, data)` -- Decrypt nonce + ciphertext -> plaintext.
- `decrypt_response` (function) [`client.py:103`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L103) `def decrypt_response(b64_data)`
- `get_known_hosts_path` (function) [`client.py:119`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L119) `def get_known_hosts_path()`
- `save_server_fingerprint` (function) [`client.py:122`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L122) `def save_server_fingerprint(host, port, fingerprint)`
- `get_saved_fingerprint` (function) [`client.py:127`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L127) `def get_saved_fingerprint(host, port)`
- `forget_server_fingerprint` (function) [`client.py:141`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L141) `def forget_server_fingerprint(host, port)`
- `recv_exact` (function) [`client.py:163`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L163) `def recv_exact(sock, n)`
- `socks5_connect` (function) [`client.py:173`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L173) `def socks5_connect(proxy, host, port, timeout)` -- Open a SOCKS5 tunnel (Tor: 127.0.0.1:9050) to host:port.
- `get_identity` (function) [`client.py:208`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L208) `def get_identity()`
- `Gopher2Connection.__init__` (method) [`client.py:220`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L220) `def __init__(self, host, port, socks, trust_prompt, timeout)`
- `Gopher2Connection.connect` (method) [`client.py:236`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L236) `def connect(self)`
- `Gopher2Connection.fetch` (method) [`client.py:304`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L304) `def fetch(self, selector, width, sign)`
- `Gopher2Connection.close` (method) [`client.py:319`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L319) `def close(self)`
- `fetch_frames` (function) [`client.py:329`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L329) `def fetch_frames(conn, base_selector, max_frames)`
- `fetch_gopher2` (function) [`client.py:341`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L341) `def fetch_gopher2(url, socks, trust_prompt)` -- Return (content, host, port, connection) so animation can follow.
- `play_animation_if_needed` (function) [`client.py:364`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L364) `def play_animation_if_needed(base_selector, host, port, session)` -- Play the animation if base_selector == '/anim'.
- `extract_links` (function) [`client.py:467`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L467) `def extract_links(content)` -- Split machine block LINKS:a|b -> (clean text, [urls]).
- `extract_forms` (function) [`client.py:477`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L477) `def extract_forms(content)` -- Separa bloques FORM:{json} -> (texto limpio, [forms]).
- `build_query` (function) [`client.py:494`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L494) `def build_query(action, answers)` -- action + dict -> '/base?k=v&...' con quote.
- `display_content` (function) [`client.py:503`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L503) `def display_content(content)` -- Display content.
- `browse` (function) [`client.py:569`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L569) `def browse(start_url, socks)` -- Browser mode (no trackers): back/forward history, go N, reload.
- `main` (function) [`client.py:669`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L669) `def main()`

## identity.py
Imported by: [`client.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py), [`server.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py), [`tests/test_smoke.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tests/test_smoke.py), [`tui.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py)
- `gopher2_home` (function) [`identity.py:13`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L13) `def gopher2_home()`
- `identity_path` (function) [`identity.py:17`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L17) `def identity_path()`
- `trust_path` (function) [`identity.py:21`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L21) `def trust_path()`
- `fingerprint` (function) [`identity.py:25`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L25) `def fingerprint(pub_hex)`
- `Identity.__init__` (method) [`identity.py:33`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L33) `def __init__(self, private_key)`
- `Identity.load_or_create` (method) [`identity.py:37`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L37) `def load_or_create(cls, path)`
- `Identity.public_hex` (method) [`identity.py:56`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L56) `def public_hex(self)`
- `Identity.fingerprint` (method) [`identity.py:62`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L62) `def fingerprint(self)`
- `Identity.sign` (method) [`identity.py:65`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L65) `def sign(self, data)`
- `Identity.verify` (method) [`identity.py:69`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L69) `def verify(pub_hex, data, sig_hex)`
- `TrustStore.__init__` (method) [`identity.py:79`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L79) `def __init__(self, path)`
- `TrustStore.get` (method) [`identity.py:98`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L98) `def get(self, peer)`
- `TrustStore.set_level` (method) [`identity.py:106`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L106) `def set_level(self, peer, level, notes)`
- `TrustStore.attest` (method) [`identity.py:114`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L114) `def attest(self, peer, identity)`
- `TrustStore.verify_attestation` (method) [`identity.py:130`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L130) `def verify_attestation(att)`
- `TrustStore.score` (method) [`identity.py:137`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L137) `def score(self, peer)`
- `main` (function) [`identity.py:150`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L150) `def main(argv)`

## image_renderer.py
Imported by: [`client.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py), [`server.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py), [`tests/test_smoke.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tests/test_smoke.py), [`tui.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py)
- `terminal_width` (function) [`image_renderer.py:32`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L32) `def terminal_width(default)`
- `resolve_public_path` (function) [`image_renderer.py:37`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L37) `def resolve_public_path(image_path, base_dir)` -- Validate and resolve the path.
- `render_image` (function) [`image_renderer.py:132`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L132) `def render_image(image_path, width, max_frames, base_dir)` -- Main API. width=0 -> auto (terminal width).
- `split_animation` (function) [`image_renderer.py:154`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L154) `def split_animation(payload)` -- Inverse: split a multi-frame payload -> (frames, duration_ms).
- `split_inline_animation` (function) [`image_renderer.py:184`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L184) `def split_inline_animation(payload)` -- Locate an inline animation region -> (prefix, frames, suffix, dur_ms).
- `parse_img_tag` (function) [`image_renderer.py:201`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L201) `def parse_img_tag(tag_body, default_width)` -- Accepts: '/public/a.png' | '/public/a.png width=80' | 'width=80 /public/a.png'.

## install.sh
- `log` (function) [`install.sh:9`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/install.sh#L9)
- `error` (function) [`install.sh:13`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/install.sh#L13)

## server.py
Depends on: [`ansi_widgets.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py), [`identity.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py), [`image_renderer.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py)
- `SecureSession.__init__` (method) [`server.py:34`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L34) `def __init__(self, private_key)`
- `SecureSession.get_public_key_bytes` (method) [`server.py:41`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L41) `def get_public_key_bytes(self)`
- `SecureSession.derive_shared_key` (method) [`server.py:47`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L47) `def derive_shared_key(self, peer_public_key_bytes)`
- `SecureSession.encrypt` (method) [`server.py:64`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L64) `def encrypt(self, plaintext)`
- `SecureSession.decrypt` (method) [`server.py:72`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L72) `def decrypt(self, data)`
- `load_server_key` (function) [`server.py:97`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L97) `def load_server_key()`
- `recv_exact` (function) [`server.py:128`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L128) `def recv_exact(conn, n)`
- `load_authorized_keys` (function) [`server.py:154`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L154) `def load_authorized_keys()`
- `split_request` (function) [`server.py:162`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L162) `def split_request(selector)` -- Separa 'selector\x1fW=NN\x1fPK=..\x1fTS=..\x1fSIG=..' en (selector, campos).
- `verify_auth` (function) [`server.py:176`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L176) `def verify_auth(base_selector, fields)` -- Ed25519 signature over 'selector|ts[|nonce]'.
- `deny` (function) [`server.py:182`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L182) `def deny(reason)`
- `markdown_to_ansi` (function) [`server.py:218`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L218) `def markdown_to_ansi(md_text)` -- Markdown -> ANSI.
- `escape_ansi` (function) [`server.py:224`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L224) `def escape_ansi(text)`
- `load_selectors` (function) [`server.py:302`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L302) `def load_selectors()`
- `safe_print` (function) [`server.py:330`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L330) `def safe_print()`
- `restricted_exec` (function) [`server.py:334`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L334) `def restricted_exec(code, context_vars)`
- `target` (function) [`server.py:368`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L368) `def target()`
- `image_to_ansi` (function) [`server.py:392`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L392) `def image_to_ansi(image_path, width)` -- Thin wrapper over image_renderer (fast + GIF + cache). width=0 -> auto from terminal.
- `parse_query` (function) [`server.py:407`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L407) `def parse_query(selector)` -- Parte '/base?nombre=Juan&edad=22' -> ('/base', {'nombre':'Juan',...}).
- `sanitize_text` (function) [`server.py:427`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L427) `def sanitize_text(s, maxlen)` -- Strip ANSI, newlines and control chars for guestbook/user vars.
- `guestbook_load` (function) [`server.py:438`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L438) `def guestbook_load()`
- `guestbook_add` (function) [`server.py:446`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L446) `def guestbook_add(nick, msg)`
- `render_form_block` (function) [`server.py:457`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L457) `def render_form_block(action, inner)` -- Turn <form action> + <input ...> into ANSI text + a machine block \x1fFORM:{json}\x1f so the client knows what to...
- `render_selector` (function) [`server.py:490`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L490) `def render_selector(selector, selectors_db, img_width, auth)`
- `handle_client` (function) [`server.py:667`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L667) `def handle_client(conn, addr, selectors_db)`
- `main` (function) [`server.py:712`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L712) `def main()`

## tui.py
Depends on: [`app.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/app.py), [`client.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py), [`identity.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py), [`image_renderer.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py)
- `parse_url` (function) [`tui.py:38`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L38) `def parse_url(url, default_host, default_port)`
- `bookmarks_path` (function) [`tui.py:49`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L49) `def bookmarks_path()`
- `load_bookmarks` (function) [`tui.py:53`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L53) `def load_bookmarks()`
- `save_bookmarks` (function) [`tui.py:62`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L62) `def save_bookmarks(items)`
- `Page.__init__` (method) [`tui.py:69`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L69) `def __init__(self, selector, raw, prefix, suffix, links, forms, frames, dur)`
- `TabState.__init__` (method) [`tui.py:85`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L85) `def __init__(self, host, port, selector)`
- `TabState.selector` (method) [`tui.py:96`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L96) `def selector(self)`
- `TrustScreen.__init__` (method) [`tui.py:107`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L107) `def __init__(self, host, port, fingerprint)`
- `TrustScreen.compose` (method) [`tui.py:113`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L113) `def compose(self)`
- `TrustScreen.on_button_pressed` (method) [`tui.py:123`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L123) `def on_button_pressed(self, event)`
- `TrustScreen.action_trust` (method) [`tui.py:126`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L126) `def action_trust(self)`
- `TrustScreen.action_reject` (method) [`tui.py:129`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L129) `def action_reject(self)`
- `FormScreen.__init__` (method) [`tui.py:136`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L136) `def __init__(self, form)`
- `FormScreen.compose` (method) [`tui.py:140`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L140) `def compose(self)`
- `FormScreen.on_button_pressed` (method) [`tui.py:152`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L152) `def on_button_pressed(self, event)`
- `FormScreen.action_cancel` (method) [`tui.py:166`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L166) `def action_cancel(self)`
- `BookmarksScreen.__init__` (method) [`tui.py:176`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L176) `def __init__(self, bookmarks)`
- `BookmarksScreen.compose` (method) [`tui.py:180`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L180) `def compose(self)`
- `BookmarksScreen.on_button_pressed` (method) [`tui.py:190`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L190) `def on_button_pressed(self, event)`
- `BookmarksScreen.on_list_view_selected` (method) [`tui.py:193`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L193) `def on_list_view_selected(self, event)`
- `BookmarksScreen.action_delete` (method) [`tui.py:198`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L198) `def action_delete(self)`
- `BookmarksScreen.action_close` (method) [`tui.py:204`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L204) `def action_close(self)`
- `GopherCommands.search` (method) [`tui.py:209`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L209) `def search(self, query)`
- `GopherCommands.discover` (method) [`tui.py:222`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L222) `def discover(self)`
- `GopherTUI.__init__` (method) [`tui.py:279`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L279) `def __init__(self, start_url, socks)`
- `GopherTUI.compose` (method) [`tui.py:302`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L302) `def compose(self)`
- `GopherTUI.on_mount` (method) [`tui.py:320`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L320) `def on_mount(self)`
- `GopherTUI.on_unmount` (method) [`tui.py:325`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L325) `def on_unmount(self)`
- `show` (function) [`tui.py:345`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L345) `def show()`
- `done` (function) [`tui.py:346`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L346) `def done(ok)`
- `GopherTUI.on_tabs_tab_activated` (method) [`tui.py:368`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L368) `def on_tabs_tab_activated(self, event)`
- `GopherTUI.action_goto_digit` (method) [`tui.py:557`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L557) `def action_goto_digit(self, digit)`
- `GopherTUI.navigate` (method) [`tui.py:585`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L585) `def navigate(self, selector, host, port)`
- `GopherTUI.open_bookmark` (method) [`tui.py:600`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L600) `def open_bookmark(self, url)`
- `GopherTUI.on_list_view_selected` (method) [`tui.py:604`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L604) `def on_list_view_selected(self, event)`
- `done` (function) [`tui.py:616`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L616) `def done(answers)`
- `GopherTUI.on_input_submitted` (method) [`tui.py:623`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L623) `def on_input_submitted(self, event)`
- `GopherTUI.action_focus_url` (method) [`tui.py:643`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L643) `def action_focus_url(self)`
- `GopherTUI.action_back` (method) [`tui.py:648`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L648) `def action_back(self)`
- `GopherTUI.action_forward` (method) [`tui.py:658`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L658) `def action_forward(self)`
- `GopherTUI.action_reload` (method) [`tui.py:668`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L668) `def action_reload(self)`
- `GopherTUI.action_new_tab` (method) [`tui.py:675`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L675) `def action_new_tab(self)`
- `GopherTUI.action_close_tab` (method) [`tui.py:678`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L678) `def action_close_tab(self)`
- `GopherTUI.action_bookmark` (method) [`tui.py:690`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L690) `def action_bookmark(self)`
- `GopherTUI.action_bookmarks` (method) [`tui.py:703`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L703) `def action_bookmarks(self)`
- `GopherTUI.action_download` (method) [`tui.py:720`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L720) `def action_download(self)`
- `GopherTUI.action_search` (method) [`tui.py:732`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L732) `def action_search(self)`
- `GopherTUI.action_copy_url` (method) [`tui.py:758`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L758) `def action_copy_url(self)`
- `GopherTUI.action_toggle_theme` (method) [`tui.py:765`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L765) `def action_toggle_theme(self)`
- `GopherTUI.palette_actions` (method) [`tui.py:772`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L772) `def palette_actions(self)`
- `main` (function) [`tui.py:789`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py#L789) `def main()`
