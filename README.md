# Repro for 1772

This repository contains a minimal repro for issue 1772 in the TypeScript-go GitHub repository.

```
cd project1
pnpm install

cd project2
pnpm install
```

- Restart IDE (VSCode) after installing dependencies.
- Go to project2/src/index.ts and select "project1" in the import. It should trigger the following error:

```
Error - 4:29:54 PM] Request textDocument/documentHighlight failed.
  Message: InternalError: panic handling request textDocument/documentHighlight: Unexpected symbol at KindStringLiteral: "/Users/demo/typescript-go-repro-1772/project2/node_modules/.pnpm/src@file+..+project1+src/node_modules/src/index"
  Code: -32603 
```