# Changelog

## [v2.1.3](https://github.com/miketronice/MT-OPF-Releases/releases/tag/v2.1.3) - 2026-12-12

- Expanded Finder to 413 searchable projects with 18 additions from ODIS 25 and the Amarok search alias `VWN81X`.
- Added German, Portuguese, French, Polish and Italian. Integrated Tools uses Finder's selected language.
- Integrated ODIS Service and Engineering database detection, folder comparison and comparison against Finder's catalogue.
- Added selective copying of missing or newer projects with progress, pause and resume, and a change log.
- Obfuscated the Finder executable and encrypted the interface, catalogue and embedded Tools module.

## [v2.1.0] - 2026-12-07

### Protected Windows build

- Encrypted and compressed the embedded HTML, JavaScript and project database.
- Added in-memory decryption and an integrity check before the application starts.
- Obfuscated the .NET application code.
- Disabled WebView2 developer tools, browser accelerator shortcuts and context menus.
- Kept the portable single-file distribution and the existing update-check flow.

### Validation

- Automated protected-build self-test passed.
- Confirmed that representative HTML and project records are not present as readable text in the executable.
- SHA-256: `9E2AC0CD3F800F874A1508626AE7E9ABA77612143C38635D10FE11C522D06F58`

## [v2.0.8] - 2026-12-06

- Added manual update checking against the public GitHub Releases repository.
- Added a compact Ko-fi donation link.

## Earlier versions

See the [release history](https://github.com/miketronice/MT-OPF-Releases/releases) for earlier builds.

