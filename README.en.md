[简体中文](README.md) | English

# Assets

This repository stores public downloadable artifacts used by the documentation
and simulator tools.

## Plugin packages

- `smart_wheelchair_web_plugin.zip` — downloadable plugin package
- Stable URL:
  `https://raw.githubusercontent.com/wutiange/assets/master/smart_wheelchair_web_plugin.zip`

## Updating an artifact

1. Build and test the package in its source project.
2. Verify the archive with `unzip -t`.
3. Record its SHA-256 checksum.
4. Copy the verified ZIP to the repository root and commit it.
5. Push the commit and verify the public Raw URL.

Do not commit keystores, passwords, tokens, signing configuration or source
credentials to this repository.
