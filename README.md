# blood-textoutput

Terminal labels and columns for Blood 0.0.26. The import namespace is `textoutput`. Licensed under UPL 1.0.

## Usage

```blood
textoutput.cell("Status",24)
```

label strips terminal escape sequences, trims the value and uses <unnamed> for empty content. Supply the second argument to customize the fallback. Labels are capped at 80 code points. cell applies a second budget in display cells with a right-side ellipsis, using official ui.tokens grapheme handling.

## Boundaries

Keep identifiers separate from labels. Sanitization and truncation may make different inputs look identical. This adapter handles single cells, not table pagination.

## Reproduce the contract

Use the official [Blood toolchain](https://github.com/anomalyco/blood/releases/tag/v0.0.26).
From an isolated checkout run the following commands.

```sh
blood pkg fetch
blood check
blood lint
blood test --engine vm
blood test
```

In a disposable copy, copy `probe.blood.txt` to `probe.blood`, then run
`blood build textoutput.main -o probe` and
`./probe`.
The expected output is `ready`. The probe checks one shared behavior, not complete cross-language equivalence.

For consumers pin the reviewed Git commit of [blood-textoutput](https://github.com/marcuoli/blood-textoutput).
Inspect the capability and FFI declarations in package.blood and the transitive lock before granting access.
Review the compiler release notes, bundled documentation, upstream security advisories and lockfile changes together before upgrading.
