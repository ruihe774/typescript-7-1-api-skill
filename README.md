# typescript-7-1-api

An agent skill that teaches Claude how to use the **TypeScript 7.1 programmatic JS API** (the native, Go-based compiler) without reading its source. It covers `typescript/sync`, `typescript/async`, `typescript/ast`, `typescript/ast/factory` and `typescript/fs`, and includes verified recipes, API references, migration guides, and scripts that check the API still works in your environment.

The skill targets `typescript@7.1.1-rc`. TypeScript 7 is a rewrite of the compiler in Go, and its JS API is not the old `ts.*` API (`ts.createProgram`, `ts.factory`, language-service objects). Signatures in this skill were read from the `typescript@7.1.1-rc` declarations, and every example was run against that package.

## What's in the repo

| Path | Contents |
|---|---|
| `SKILL.md` | The skill entry point: frontmatter (name and trigger description), entry points, mental model, quick start, "which API for which job" table, gotchas, and environment checks. |
| `references/api-reference.md` | Member-by-member reference for `API`, `Snapshot`, `Project`, `Program`, `Checker`, `LanguageService`, `Printer`, symbols, types, signatures, file systems, diagnostics, and async/batching behaviour. |
| `references/ast-reference.md` | The `typescript/ast` surface: node basics, traversal, guards, positions, tokens and the scanner, JSDoc, factory/visitor/clone, and differences from the old AST. |
| `references/ast-factory-and-guards-index.md` | Generated index of every `create*` / `update*` factory signature and `is*` guard. Generated from the installed typings. |
| `references/recipes.md` | Sixteen verified recipes (diagnostics, exports with signatures, hover, rename, import resolution, incremental updates, building and printing code, assignability, async and batching, real-disk projects, unused exports, parsing, programs without a tsconfig, emit and transpile). |
| `references/migrating-from-7.0.md` | Porting code from the 7.0 `typescript/unstable/*` API to 7.1. |
| `references/migrating-from-strada.md` | Porting code from the old `ts.*` API (TypeScript 6.0 and earlier) to 7.1. |
| `scripts/smoke-test.mjs` | End-to-end check of the API: diagnostics, a function's type, and the printer. |
| `scripts/verify-recipes.mjs` | Runs every `// recipe:` block in `references/recipes.md` and asserts its results. |
| `scripts/gen-factory-index.mjs` | Regenerates `references/ast-factory-and-guards-index.md` from the installed `typescript` package. |

## Installing the skill

Copy or clone this directory into a Claude skills folder, for example `~/.claude/skills/typescript-7-1-api`. Claude then loads `SKILL.md` when a task involves the imports listed above, or the user asks to parse, walk, type-check, transpile, or codemod TypeScript 7.1 code.

## Verifying your environment

The scripts resolve `typescript` from the current directory, so run them from a project where TypeScript 7.1 is installed:

```sh
cd /path/to/project            # must have typescript@7.1.x in node_modules
node <skill>/scripts/smoke-test.mjs              # hermetic in-memory project
node <skill>/scripts/smoke-test.mjs /abs/path/tsconfig.json   # a real project
node <skill>/scripts/verify-recipes.mjs         # re-run all recipes
```

Replace `<skill>` with wherever you installed the skill. A zero exit code from `smoke-test.mjs` means the API works end to end. Otherwise the error names the layer that failed. `verify-recipes.mjs` is useful after a version bump.

To regenerate the factory and guard index after a version change:

```sh
cd <dir with typescript@7.1.x in node_modules>
node <skill>/scripts/gen-factory-index.mjs > <skill>/references/ast-factory-and-guards-index.md
```

## Requirements

- Node.js 16.20 or later (Node 22 is what the recipes were verified with).
- `typescript@7.1.x`. The native binary comes from the optional dependency `@typescript/typescript-<platform>-<arch>`, so installs must not omit optional dependencies.
- On 7.0.x, use `typescript/unstable/*` and see `references/migrating-from-7.0.md`. On anything newer than 7.1.1-rc, check the claims against `node_modules/typescript/dist/**/*.d.ts`, which are authoritative.

## Using the API in brief

```js
import { API, formatDiagnostics } from "typescript/sync";
import { createFileSystemWithLib } from "typescript/fs";

const api = new API({ cwd: "/p" });
try {
  const snapshot = api.createSnapshot({
    openProjects: ["/p/tsconfig.json"],
    fileSystem: createFileSystemWithLib([
      ["/p/tsconfig.json", JSON.stringify({ compilerOptions: { strict: true } })],
      ["/p/src/user.ts", "export interface User { name: string }\n"],
    ]),
  });
  const project = snapshot.getConfiguredProject("/p/tsconfig.json");
  console.log(formatDiagnostics(project.program.getSemanticDiagnostics(), project.program) || "no errors");
} finally {
  api.close();   // always close, or the process may hang
}
```

Start with `SKILL.md`. It covers the mental model (out-of-process calls, immutable snapshots, remote read-only nodes) and the gotchas that most often cause failures. Always call `api.close()` in a `finally`.

## License

Released into the public domain under the Unlicense. See [LICENSE](LICENSE).
