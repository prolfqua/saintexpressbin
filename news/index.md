# Changelog

## saintexpressbin 0.0.2

- The macOS (arm64) SAINTexpress executables are rebuilt from the 3.6.3
  sources with Boost linked statically, so they no longer break when
  Homebrew upgrades Boost (they aborted with a missing
  `boost::program_options` symbol under Boost 1.92). They still load
  nlopt from Homebrew (`/opt/homebrew/opt/nlopt`). TIP49 output is
  identical to the previous build.

## saintexpressbin 0.0.1

- The vignette refers to the pure-R package by its new name,
  SAINTexpress.

- Licence changed from MIT to GPL (\>= 3). The bundled SAINTexpress
  executables are GPL-3-or-later, so the package inherits those terms;
  Hyungwon Choi and Damian Fermin are now credited as authors and
  copyright holders.

- Added `inst/COPYRIGHTS` and a README licence section recording the
  upstream copyright, the GPL-3 notice, and where to obtain the
  corresponding source for the bundled binaries.

- Initial package release with platform-specific SAINTexpress
  executables and an R runner for prepared SAINT input tables.
