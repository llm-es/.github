# Contributing to llm-es

## Specs model the normative text

A spec describes the standard's own rule, not a simplification of it. If a rule is
not modelled yet, file a **Spec gap** issue that quotes the section and its
MUST/SHOULD/MAY text. Don't ship a shortcut.

## Changes to a spec

- Every rule you add or change needs an assertion that would fail under the old behaviour.
- If other specs depend on the one you change, check that the operations and errors they use still match.
- Every standard has its own repo, named like `rfc1950_zlib`. A spec lists files it needs from another
  spec as `../<repo>/<file>.yaml` under `dependencies:`, and names the repo in its README. Check the
  repos out side by side. Add new repos to the index in [`llm-es/specs`](https://github.com/llm-es/specs).

## Commits

Keep commits focused. A change that touches several specs needs one PR per repo;
link them to each other and merge dependencies first.

## License

By contributing, you agree that your contributions are licensed under the MIT License.
