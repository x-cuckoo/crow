# JavaScript and TypeScript

- In TypeScript, check that finite sets of business options use `enum` and member references; flag magic strings or string-literal unions used in their place. When the project disallows `enum` (for example, `erasableSyntaxOnly`, Node.js native type stripping, or repository lint/style rules), expect a `const` object with `as const` and a derived union type instead of bare magic strings. Do not require enums for ordinary text.
- Check that declaration documentation uses JSDoc (`/** ... */`) immediately before the documented code.
- Check that descriptions and tags add useful information and match the declaration; flag mechanical or redundant tags.
- Check relevant JSDoc types in JavaScript for consistency. In TypeScript, flag types repeated in comments instead of relying on code declarations.
- Accept ordinary comments for local implementation explanations. Do not treat undocumented declarations as violations solely because JSDoc is the required documentation format.
