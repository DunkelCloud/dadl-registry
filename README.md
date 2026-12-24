# DADL Registry

Community registry for [DADL](https://dadl.ai/spec) (Dunkel API Description Language) files — declarative API descriptions for [ToolMesh](https://github.com/DunkelCloud/ToolMesh).

## Links

- **[Browse DADLs](https://dadl.ai/browse)** — interactive browser with full tool details
- **[DADL Spec](https://dadl.ai/spec)** — the format specification
- **[How to create a DADL](https://www.dadl.ai/howto/write-a-dadl/)** — step-by-step guide
- **[Paper](https://arxiv.org/abs/2605.05247)** — "DADL: A Declarative Description Language for Enterprise Tool Libraries in LLM Agent Systems"
- **[ToolMesh](https://github.com/DunkelCloud/ToolMesh)** — the secure MCP gateway that runs these DADLs

## Contributing

Want to add a DADL for an API? Fork this repo, add your `.dadl` file, and open a PR. See the [creation guide](https://www.dadl.ai/howto/write-a-dadl/) for the format and the [publishing guide](https://www.dadl.ai/howto/publish-to-registry/) for the steps up to the PR.

Run the same checks CI runs:

```bash
npm run validate
```

It also takes a directory, which is worth pointing at a DADL folder that never
reaches this repo — a deployment's working copies, say. Those files are checked
by nothing otherwise, since CI only ever sees what is published here:

```bash
npm run validate -- /path/to/dadl
```

## License

Apache 2.0 — see [LICENSE](LICENSE).
