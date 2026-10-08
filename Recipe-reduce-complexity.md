# Recipe: Reduce File Complexity

Target hotspot: [`server.py`](https://github.com/grisuno/gopher2/blob/b79b10a184c0371856df05d62e45e999fb330af5/server.py)
(complexity 1.0, centrality 1.0)

1. Read dependents: `grep -n 'server.py' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
