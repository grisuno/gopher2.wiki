# Symbols

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `_clamp` | function | [`ansi_widgets.py:6`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L6) | `def _clamp(value, low, high)` |
| `_sanitize_key` | function | [`ansi_widgets.py:9`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L9) | `def _sanitize_key(key)` |
| `_sanitize_value` | function | [`ansi_widgets.py:14`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L14) | `def _sanitize_value(value)` |
| `ansi_time_theme` | function | [`ansi_widgets.py:111`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L111) | `def ansi_time_theme()` |
| `bar_chart` | function | [`ansi_widgets.py:20`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L20) | `def bar_chart(data, width, max_bar_width, color_map)` |
| `bordered_panel` | function | [`ansi_widgets.py:75`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L75) | `def bordered_panel(title, content, style)` |
| `progress_bar` | function | [`ansi_widgets.py:101`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py#L101) | `def progress_bar(value, max_val, width)` |
| `SecureSession` | class | [`client.py:24`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L24) | `class SecureSession` |
| `__init__` | method | [`client.py:32`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L32) | `def __init__(self)` |
| `_navigate` | method | [`client.py:401`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L401) | `def _navigate(dest, host0, port0, history, idx)` |
| `_submit_form` | method | [`client.py:411`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L411) | `def _submit_form(form)` |
| `_term_width` | method | [`client.py:139`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L139) | `def _term_width(default)` |
| `browse` | method | [`client.py:427`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L427) | `def browse(start_url)` |
| `build_query` | method | [`client.py:352`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L352) | `def build_query(action, answers)` |
| `decrypt` | method | [`client.py:85`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L85) | `def decrypt(self, data)` |
| `decrypt_response` | method | [`client.py:101`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L101) | `def decrypt_response(b64_data)` |
| `derive_shared_key` | method | [`client.py:54`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L54) | `def derive_shared_key(self, peer_public_key_bytes)` |
| `display_content` | method | [`client.py:361`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L361) | `def display_content(content)` |
| `encrypt` | method | [`client.py:75`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L75) | `def encrypt(self, plaintext)` |
| `extract_forms` | method | [`client.py:335`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L335) | `def extract_forms(content)` |
| `extract_links` | method | [`client.py:325`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L325) | `def extract_links(content)` |
| `fetch_gopher2` | method | [`client.py:147`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L147) | `def fetch_gopher2(url)` |
| `get_known_hosts_path` | method | [`client.py:117`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L117) | `def get_known_hosts_path()` |
| `get_public_key_bytes` | method | [`client.py:47`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L47) | `def get_public_key_bytes(self)` |
| `get_public_key_fingerprint` | method | [`client.py:38`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L38) | `def get_public_key_fingerprint(self)` |
| `get_saved_fingerprint` | method | [`client.py:126`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L126) | `def get_saved_fingerprint(host, port)` |
| `main` | method | [`client.py:527`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L527) | `def main()` |
| `play_animation_if_needed` | method | [`client.py:220`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L220) | `def play_animation_if_needed(base_selector, host, port, session)` |
| `save_server_fingerprint` | method | [`client.py:121`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py#L121) | `def save_server_fingerprint(host, port, fingerprint)` |
| `_composite` | function | [`image_renderer.py:52`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L52) | `def _composite(img)` |
| `_frame_to_halfblock` | function | [`image_renderer.py:62`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L62) | `def _frame_to_halfblock(img_rgb, width)` |
| `_render_cached` | function | [`image_renderer.py:96`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L96) | `def _render_cached(full_path, mtime, width, max_frames)` |
| `parse_img_tag` | function | [`image_renderer.py:165`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L165) | `def parse_img_tag(tag_body, default_width)` |
| `render_image` | function | [`image_renderer.py:128`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L128) | `def render_image(image_path, width, max_frames, base_dir)` |
| `resolve_public_path` | function | [`image_renderer.py:34`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L34) | `def resolve_public_path(image_path, base_dir)` |
| `split_animation` | function | [`image_renderer.py:150`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L150) | `def split_animation(payload)` |
| `terminal_width` | function | [`image_renderer.py:29`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py#L29) | `def terminal_width(default)` |
| `error` | function | [`install.sh:13`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/install.sh#L13) | `` |
| `log` | function | [`install.sh:9`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/install.sh#L9) | `` |
| `SecureSession` | class | [`server.py:24`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L24) | `class SecureSession` |
| `__init__` | method | [`server.py:28`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L28) | `def __init__(self, private_key)` |
| `_a_repl` | method | [`server.py:172`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L172) | `def _a_repl(m)` |
| `_link_repl` | method | [`server.py:114`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L114) | `def _link_repl(m)` |
| `_render_gif_block` | method | [`server.py:437`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L437) | `def _render_gif_block(m)` |
| `_render_img_block` | method | [`server.py:421`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L421) | `def _render_img_block(block)` |
| `_solo_input` | method | [`server.py:456`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L456) | `def _solo_input(m)` |
| `decrypt` | method | [`server.py:66`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L66) | `def decrypt(self, data)` |
| `derive_shared_key` | method | [`server.py:41`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L41) | `def derive_shared_key(self, peer_public_key_bytes)` |
| `encrypt` | method | [`server.py:58`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L58) | `def encrypt(self, plaintext)` |
| `escape_ansi` | method | [`server.py:110`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L110) | `def escape_ansi(text)` |
| `get_public_key_bytes` | method | [`server.py:35`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L35) | `def get_public_key_bytes(self)` |
| `guestbook_add` | method | [`server.py:332`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L332) | `def guestbook_add(nick, msg)` |
| `guestbook_load` | method | [`server.py:324`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L324) | `def guestbook_load()` |
| `handle_client` | method | [`server.py:509`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L509) | `def handle_client(conn, addr, selectors_db)` |
| `image_to_ansi` | method | [`server.py:278`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L278) | `def image_to_ansi(image_path, width)` |
| `load_selectors` | method | [`server.py:188`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L188) | `def load_selectors()` |
| `load_server_key` | method | [`server.py:78`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L78) | `def load_server_key()` |
| `main` | method | [`server.py:568`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L568) | `def main()` |
| `markdown_to_ansi` | method | [`server.py:104`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L104) | `def markdown_to_ansi(md_text)` |
| `parse_query` | method | [`server.py:293`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L293) | `def parse_query(selector)` |
| `render_form_block` | method | [`server.py:343`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L343) | `def render_form_block(action, inner)` |
| `render_selector` | method | [`server.py:376`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L376) | `def render_selector(selector, selectors_db, img_width)` |
| `restricted_exec` | method | [`server.py:220`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L220) | `def restricted_exec(code, context_vars)` |
| `safe_print` | method | [`server.py:216`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L216) | `def safe_print()` |
| `sanitize_text` | method | [`server.py:313`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L313) | `def sanitize_text(s, maxlen)` |
| `target` | method | [`server.py:254`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L254) | `def target()` |
