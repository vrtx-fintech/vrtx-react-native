# Dependency maintenance

The SDK and the Expo example have independent npm lockfiles. Update both when a
fix affects their shared Expo tooling, and keep React and React Native on the
versions selected by Expo SDK 58.

Prefer `npm update <package>` over an override. An override also blocks later
fixes, so add one only when a parent's version range excludes the fixed release:

- `@expo/fingerprint` → `minimatch` 11: it still asks for `^10.2.6`.
- `glob@13` → `glob` 14: `expo-module-scripts` still asks for `^13.0.0`. Jest
  stays on `glob` 7.

Remove each override once its parent accepts the fixed version.

`parse5` 7 comes from Jest's jsdom 20 and is test-only. Its fix is in
`parse5` 8, which jsdom 20 does not accept.

To validate, run the checks in `AGENTS.md`, then `npm audit` in the root and in
`example/`.
