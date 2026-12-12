# makefun-tiny-rle-20261212

Code-golf run-length encoding in TypeScript (Node built-ins only).

Reads the single `/input/*.in` file: first line `T`, then `T` uppercase strings. Writes each string run-length encoded (e.g. `AAABBC` -> `3A2B1C`), one per line, to `/output/<same-id>.out`.

## Run

```sh
node main.ts
```
