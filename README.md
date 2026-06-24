# COCOA EFI Store

Staging catalog for **cocoapatcher EFI Marketplace**. Community EFI fragments are indexed in `staging.json` and loaded via GitHub raw URLs.

## Layout (per entry)

```
entries/<id>/
  Kext/<macos>/manifest.json      # macos: 10.x | 11 | 12 | 13 | 14 | 15 | 26
  Config/<macos>/manifest.json
  CustomPatch/<macos>/manifest.json
```

- **Kext** — kext bundles or partial kext list for the target macOS folder.
- **Config** — `config.partial.plist` (merge keys) or `config.plist` (full replace).
- **CustomPatch** — `patches.json` array merged or replaced.

## Device matching

Entries declare `match` using manufacturer, motherboard substring, optional serial, and pure device IDs (PCI/USB). cocoapatcher scores the closest entry against a Hardware Sniffer `Report.json` and auto-selects when a match exists.

## Raw URL

```
https://raw.githubusercontent.com/NiSeullent/COCOA-EFI-STORE/main/staging.json
```

## Contributing

1. Add an entry block to `staging.json`.
2. Create `entries/<id>/` with versioned `Kext`, `Config`, `CustomPatch` folders.
3. Open a PR.
