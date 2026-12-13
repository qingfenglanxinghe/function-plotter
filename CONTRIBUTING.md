# Contributing

Thanks for considering a contribution. This is a small, single-purpose project:
it plots functions and analyses them numerically. Keeping it small is a design
decision, not a stage of development.

## Before you start

- Read the [scope](README.md#scope). Requests outside it are unlikely to be
  implemented, and the same applies to pull requests that expand the surface
  area.
- The project is maintained in spare time. Issues are read; replies may take a
  while.

## Reporting a bug

Use the [bug report form](.github/ISSUE_TEMPLATE/bug_report.yml). Three fields
decide whether a report can be acted on:

1. the exact expression entered, copied rather than retyped;
2. the expected result;
3. the actual result, and where on the canvas it appeared.

`1/x` being reported as a root at the origin, and the branches of `tan(x)` being
joined by a vertical line, are known failure modes that the test suite guards
against. If either reproduces, it is a regression and worth reporting.

## Suggesting a feature

Use the [feature request form](.github/ISSUE_TEMPLATE/feature_request.yml).
Describe the problem rather than only the proposed control; a request that
explains the classroom or work situation is more likely to be understood.

## Development

There is no build step and no dependency. Open `index.html` in a browser.

```bash
node tests/engine.test.js
```

114 assertions cover expression parsing, notation normalisation, viewport
transforms, discontinuity detection, root finding, extrema, intersections, and
numerical differentiation. The suite uses only the Node standard library.

The macOS shell is built from the command line. Both scripts read
`macos/version.env` and never require Xcode to be opened.

```bash
bash macos/build.sh        # universal binary (arm64 + x86_64)
bash macos/package.sh      # DMG, PKG, SHA256SUMS
```

## Where to make a change

- **A new mathematical function**: one line in the `FUNCS` table. Matching is
  longest-first and implicit multiplication applies, so `2csch(x)` resolves
  without further work.
- **A new analysis feature**: `Numeric`, the `App.analysis` flags, the marking
  pass in `draw()`, and `bindUi()`. The walkthrough is in
  [Extending](README.md#extending).
- **The engine itself**: `Expr`, `Viewport` and `Numeric` have no DOM
  dependency and are exported as `window.FunctionPlot`, so they can be used or
  copied standalone.

## Pull requests

Accepted for bug fixes, documentation, additional mathematical functions, and
test cases. A pull request should:

- keep `index.html` a single self-contained file;
- add no dependency, build step, or network request;
- include a test for the behaviour it changes;
- leave the visual language unchanged unless the change is about the interface.

Small, focused commits are easier to review than one large change.

## Release process

`macos/version.env` is the single source of truth for `APP_VERSION` and
`BUILD_NUMBER`. The build scripts read it, and `Info.plist` is generated — it is
never edited by hand.

```bash
bash macos/package.sh
git tag -a v<version> -m "v<version>"
git push && git push origin v<version>
```

Attach the DMG, the PKG, and `SHA256SUMS.txt` to the GitHub release. The DMG is
the recommended distribution format; the PKG installs to `/Applications`.

## Code of conduct

Participation is covered by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
