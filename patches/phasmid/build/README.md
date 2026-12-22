# Build fixes

Patches needed to build Chromium outside Google's infrastructure on Linux:
system esbuild and node, no hermetic Python, reverts of generated-code steps
that need internal tooling, arm64 compile fixes.

Vendored from
[ungoogled-chromium-portablelinux](https://github.com/ungoogled-software/ungoogled-chromium-portablelinux)
(`patches/ungoogled-chromium/portablelinux/`, BSD-3-Clause), commit
`9f85463bc82abc0b3565214e30af0e8483317e22`, which pins ungoogled-chromium
`643d2e4` (158.0.8127.107-1). They change nothing a page can observe and are
refreshed from that repository on every Chromium update.

Differences from that set at 158.0.8127.107:

- `chromium-158-isolated-declarations.patch` is new and takes over the
  `DispatchHttpRequestClient.ts` hunk of `chromium-155-use-system-esbuild.patch`.
- Not taken, because this build uses Chromium's own Rust toolchain and the GN
  bootstrapped from the source tree: `chromium-147-rust-1.95-bytemuck.patch`
  and `chromium-158-revert-gn-check-includes.patch`. The patches removing
  Private Verification Tokens and reverting the Crubit changes are left out
  for the same reason since 157: Chromium's Rust toolchain package ships
  `cc_bindings_from_rs` and `rs_bindings_from_cc`.
