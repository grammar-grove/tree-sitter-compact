# tree-sitter-compact

[![CI](https://github.com/grammar-grove/tree-sitter-compact/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-compact/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Compact, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [midnightntwrk/compact-tree-sitter](https://github.com/midnightntwrk/compact-tree-sitter) (archived) and
detached from its fork network, with its open pull request 34 (Compact 0.30.0) merged. The
[polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- The grammar follows Compact 0.30. External circuit declarations (`circuit f(): Field;` at the top level) and the
  statement form of `assert`, both removed in 0.28, are errors.
- A comma sequence of exactly two expressions, such as `a, b;`, is an error.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE) for the changes made in Grammar Grove. The upstream grammar and queries, Copyright (C) Midnight
Foundation, are under [Apache-2.0](LICENSE-Apache-2.0).
