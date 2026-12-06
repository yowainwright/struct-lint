# struct-lint

struct-lint checks the order of code within a file.

## Why

A shared pattern for how code is written helps humans and agents read it.
When files follow a consistent order, readers know where to look.
struct-lint was made to define that pattern and check that code follows it.

## The pattern

<!-- declaration order and function ordering from src/analyzer.c -->

Top-level code follows this order:

1. Imports
2. Types
3. Constants
4. Functions

Entry points and public functions come before private helpers. Helpers go below
the functions that call them.

## Example

<!-- examples and diagnostic covered by tests/e2e/test-readme.sh -->

Here, the helper comes before the function that uses it:

```ts
function helper(): number {
  return 42;
}

export function main(): number {
  return helper();
}
```

Running `struct-lint --profile ci main.ts` reports:

```text
main.ts:1:1: error[function-order] helper must appear below caller main
```

Move the helper below `main` to fix it:

```ts
export function main(): number {
  return helper();
}

function helper(): number {
  return 42;
}
```

Now the reader sees `main` before the details of its helper.

## Languages

<!-- supported languages from src/language.c and src/languages/embedded.c -->

JavaScript, TypeScript, C, Go, Python, and Bash. Also checks JavaScript and
TypeScript scripts in Vue, Svelte, and Astro, and imports and exports in MDX.

## License

<!-- redistribution requirements from LICENSE and LICENSES/ -->

MIT. Third-party notices are in `LICENSES/`.
Keep `LICENSE` and `LICENSES/` with redistributed binaries.
