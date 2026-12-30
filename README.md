<div align="center">

<img src="docs/banner.svg" alt="coagulant — Effects on a millisecond timeline you can tick." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-e879f9?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-e879f9?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-e879f9?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-e879f9?style=flat-square)](https://novaterraventures.digital/coagulant/)

**Effects on a millisecond timeline you can tick.**

Site: https://novaterraventures.digital/coagulant/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

A tui.View that lays out effect calls at millisecond marks and advances their bars on each tick.

![coagulant running in a terminal](docs/screenshot.png)

## What it does

- `sample()` supplies four effects: `fs.read`, `net.get`, `clock.now` and `fs.write`, each with an `at_ms` stamp.
- `draw()` renders the timeline and a `Tick 25 ms` button; a bar becomes `==` once its time has passed.
- `blood test` drives the view with `tui.TestApp` and checks that a tick moves the first bar.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build
```

## Usage

```sh
$ blood test
ok listed=0 picked=2 executed=2 passed=2 failed=0 skipped=0 refused=0
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=2 executed=2 passed=2 failed=0 skipped=0 refused=0`

## Originality

The only Blood TUI in this set that plots effect calls on a millisecond axis.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Package manifest |
| `package.lock` | Lock file |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/coagulant/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
