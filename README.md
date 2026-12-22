# furb-memory

The memory files of a project for [furb](https://github.com/uael/furb). It tells a chain each `AGENTS.md` or
`CLAUDE.md` that applies to the files that it reads, so the model follows the rules of each folder.

furb carries this kit and turns it on by default, so you install nothing to use it.

- A chain starts with your memory in `~/.agents` and in your config folder, then that of each folder down to its working directory.
- When the chain reads or writes a file in a folder below, it reads the memory of each folder on the way.
- A memory file comes whole the first time. After a change, only the lines that changed come.
- `AGENTS.local.md` or `CLAUDE.local.md` holds what is true on one machine alone. Keep it out of git.
- `memory(path)` tells the memory of one path.

[`memory.pyi`](memory.pyi) is the contract: it says what each function does.

To turn the kit off, give `{ "skills": { "memory": false } }` in `.furb/config.json` of your project.

## Run another version

Clone this repository, change it, and give its folder in `.furb/config.json` of your project. It then plays in place of
the one that furb carries:

```json
{ "skills": { "memory": "path/to/furb-memory" } }
```

## Test a change

The suite runs in a clone of furb, on the engine and the helpers of furb. Commit your change, then run these commands
in the clone of furb:

```sh
rm -r .agents/skills/memory && mkdir .agents/skills/memory
git -C path/to/furb-memory archive HEAD | tar -x -C .agents/skills/memory
cargo xtask test python -- .agents/skills/memory --no-cov
```

Each sentence of `memory.pyi` has one test in `test/`, whose docstring is that sentence. The workflow of this
repository runs the same suite on the commit of furb that `FURB` names there.

## Give a change to furb

furb carries a copy of this repository at one commit. After a change lands here, name its commit in
[`.agents/skills/pins.toml`](https://github.com/uael/furb/blob/main/.agents/skills/pins.toml) of furb, and run
`cargo xtask pins --fetch` there.

## License

[AGPL-3.0-only](LICENSE), as furb.
