# Recipe: Change a File Safely

Riskiest file: [`image_renderer.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/image_renderer.py) (2 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
