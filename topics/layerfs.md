# LayerFS for agent workspaces

LayerFS gives each agent a writable workspace over shared committed filesystem history. Agents can work in separate workspaces and commit their changes to a project branch. LayerFS 2.0 supports SQLite for local stores and PostgreSQL for stores shared across machines.

This complements [TimeTravelContainer](timetravelcontainer.md): LayerFS focuses on workspace files and committed history, while TimeTravelContainer branches a live session including process state.

The README identifies 2.0.0-rc.2 as a prerelease and 1.1.0 as the latest stable release. It warns that 2.0 cannot convert existing 1.1.0 stores and that the default SQLite profile has no claimed power-loss durability.

- [MIT-licensed repository](https://github.com/Ephemeral-AI-Lab/layerfs)
- [Documentation](https://layerfs.ai/docs/)
