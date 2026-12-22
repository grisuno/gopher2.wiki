# Gotchas

## God Nodes (high connectivity)

These files have the most connections. Changes here have high blast radius.

- [`tui.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py) (score: 16.40)
- [`client.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py) (score: 11.40, imported by 2 files)
- [`identity.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py) (score: 10.10, imported by 4 files)
- [`server.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py) (score: 9.50)
- [`image_renderer.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py) (score: 8.90, imported by 4 files)
- [`ansi_widgets.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py) (score: 2.70, imported by 1 files)
- [`app.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/app.py) (score: 2.00, imported by 1 files)
- [`install.sh`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/install.sh) (score: 0.20)

## Blast Radius (change impact)

Editing these files can break the listed number of dependents. Run their tests after any change.

- [`identity.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py) -- 4 direct, 4 total dependents
- [`image_renderer.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py) -- 4 direct, 4 total dependents
- [`client.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py) -- 2 direct, 2 total dependents
- [`ansi_widgets.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py) -- 1 direct, 1 total dependents
- [`app.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/app.py) -- 1 direct, 1 total dependents

## Hotspots (complexity + centrality)

- [`server.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py) -- complexity: 0.4, centrality: 1.0, combined: 0.8
- [`tui.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tui.py) -- complexity: 1.0, centrality: 0.6, combined: 0.8
- [`client.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/client.py) -- complexity: 0.4, centrality: 0.7, combined: 0.6
- [`image_renderer.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py) -- complexity: 0.1, centrality: 0.4, combined: 0.3
- [`identity.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py) -- complexity: 0.2, centrality: 0.3, combined: 0.3
- [`ansi_widgets.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/ansi_widgets.py) -- complexity: 0.1, centrality: 0.1, combined: 0.1
- [`app.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/app.py) -- complexity: 0.0, centrality: 0.1, combined: 0.0
- [`install.sh`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/install.sh) -- complexity: 0.0, centrality: 0.0, combined: 0.0

## Layer Violations

- [`tests/test_smoke.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/tests/test_smoke.py) (testing) -> [`image_renderer.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py) (presentation): testing must not import presentation

## Dataflow Issues (INFERRED, review each lead)

- [`identity.py:50`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/identity.py#L50) `load_or_create` [UNCHECKED_ALLOC] `fd`: Result of allocator stored in `fd` is never checked against NULL.
- [`server.py:103`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L103) `load_server_key` [UNCHECKED_ALLOC] `fd`: Result of allocator stored in `fd` is never checked against NULL.
- [`server.py:719`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py#L719) `main` [UNCHECKED_ALLOC] `sock`: Result of allocator stored in `sock` is never checked against NULL.
