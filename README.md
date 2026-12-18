# Wiremann native plugin template

Use this repository as the starting point for a native Wiremann plugin
repository. The included workflow builds the plugin against the exact tagged
Wiremann source, toolchain configuration, lockfile dependency graph and target
used by that Wiremann release. It packages one archive per supported target and
publishes a GitHub Release tagged for both plugin and Wiremann versions.

1. Create a new repository from this template, or copy its contents into one.
2. Replace the template plugin ID, display metadata, crate name and event list
   in `plugin/`.
3. Enable GitHub's template repository option if you want others to create
   plugins from your customized starter.
4. Run **Build plugin release** once, or wait for the daily check after a new
   stable Wiremann release. The workflow can also be triggered with
   `repository_dispatch` event `wiremann_release`.

The workflow builds inside the matching Wiremann source checkout and verifies
that all compiled plugin API fingerprints agree. Plugins must not add a direct
GPUI dependency; use the API crate's GPUI re-export for UI. If adding a crate
dependency changes the locked dependency graph used by the API, the fingerprint
changes and the build is rejected rather than publishing an incompatible
library.

Release assets are named with the Wiremann version, plugin version and Rust
target. The generated `plugin-abi.json` records the ABI/build hash and the
`SHA256SUMS` file can be copied into the registry entry. A registry entry is
still maintained separately; publishing a plugin release does not add it to
Wiremann's catalog automatically.

If your plugin manifest sets `icon = "icon.png"`, place that file in
`plugin/icon.png`. The release workflow includes it in the package archive.

This template does not make plugins sandboxed. Installed plugins are trusted
native code running inside Wiremann.
