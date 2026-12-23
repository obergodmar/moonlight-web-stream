# Native NixOS Port

Upstream: MrCreativ3001/moonlight-web-stream. Port branch: nixos.
Base: v2.10.0, cd9d03cbf9a42b394f7b72a733a2f39cb5f0edd8. The upstream
master branch is newer; keep master synchronized separately and rebase this
small port series explicitly when adopting a new tested release.

Build `nix build .#moonlight-relay`, evaluate `nix flake check --no-build`, and
run `nix build .#checks.x86_64-linux.nixos-module`. The package builds both Rust
processes and TypeScript assets from source. Rust nightly 2026-02-13 matches
upstream; Cargo.lock and generated flake.lock pin dependencies. No Docker,
runtime downloads, npm install scripts or GPU on the relay are required.

Import `inputs.moonlightRelay.nixosModules.default` and explicitly enable
`services.moonlightRelay`. Defaults bind 127.0.0.1:48080, use private state under
/var/lib/moonlight-relay and a fixed trusted X-IO-Owner proxy identity. Keep the
relay behind IO; never expose this header-auth listener publicly. Settings are
non-secret immutable JSON. For secrets, use configFile as a runtime string path.
The generated config keeps pairing state independent of immutable assets and
does not overwrite existing state. The nixos branch supports only WebSocket media. Terminate TLS at the edge
for WSS. Existing role data and the IPC setup schema are preserved. The relay
reports WebRTC as disabled and sends an empty ICE list.

The wrapper supplies absolute streamer/static paths and a private umask. The
small source seam allows immutable static paths; the WebSocket transport applies to the entire branch. The optional IO client uses a WebSocket factory,
manual reconnect policy, explicit close, and in-memory ticket bootstrap. It
imports stream/codec/input code rather than the login/settings application.
Upstream GPLv3 notices remain intact. Preserve corresponding source, the applied
patches, build recipes and locked dependency sources before public distribution.

The module uses an unprivileged account and KillMode=control-group. Set bindsTo
with the owning IO systemd unit during consumer integration. Real Sunshine
pairing, browser/network streaming and active-media teardown tests are separate
from package and VM checks; see the consumer repository for recorded evidence.

For updates, preserve a recovery ref, fetch upstream, review new dependency and
runtime contracts, rebase only the port series from the recorded old base,
regenerate hashes only when inputs change and rerun the package/VM/browser gates.
Do not force-push a published branch without explicit authorization.

## Validation (2026-10-18)

The x86_64-linux native backend, generated TypeScript bindings and adapted client
build passed. Upstream workspace tests and installed-launcher checks passed.
The NixOS VM check passed actual startup, private state creation through header
auth, state preservation on restart and service stop. ARM is declared but not
built. The IO consumer has separate HTTP/WebSocket tests; live Sunshine media
and per-session active-stream teardown remain pending owner-confirmed Sunshine pairing.

## Rust dependency profile (2026-12-23)

This fork owns Cargo.toml, Cargo.lock and the fixed vendor hash in
`nix/package.nix`. Consumers can supply `backendPatches` and
`backendPostPatch` for local integration. Keep dependency changes here so
the relay and TypeScript binding generator always use the same backend.

The native build targets HTTP/1 on loopback. The optional `server-tls` compile
check also uses HTTP/1. Actix Web 4.24.2 uses the Cookie 0.18 API. WebRTC,
the legacy h2 dependency and the Venator development logger are excluded.
The client starts WebSocket media directly, with no ICE negotiation or
transport fallback. Uncompiled upstream sources and compatibility fields
do not enable WebRTC.

Run `cargo audit` on the full lock and scan both installed executables with
`cargo audit bin`. The 318 lock entries passed cargo-audit 0.22.2 against
RustSec revision `6c06395` without advisory exceptions. This observation
does not cover non-Rust OS libraries or live media behavior.

## IO Popup Bootstrap Regression (2026-10-19)

The panel owns a popup containing the IO iframe. Configuration is sent from
the panel's JavaScript realm, so MessageEvent.source is the popup opener, not
the popup itself. Accept the exact parent or its opener with the same-origin
and single-use checks preserved. Reject unrelated windows and null senders.
The handshake check executes the actual client handler without media/network
access. A local browser reproduction confirmed disabled Play before the fix
and enabled Play afterwards. This verifies bootstrap, not successful media.

```sh
nix build .#checks.x86_64-linux.io-client-handshake
```

## Historical IO Media And Privacy Fixes (2026-10-19)

The IO consumer must permit `wasm-unsafe-eval` in the Moonlight document and
worker CSP for the already-packaged Opus decoder; JavaScript unsafe-eval is not
required. Native client patches remove keyboard/clipboard and raw input-packet
console logging, skip probing the optional OpenH264 software module that this
profile does not ship, and retain native WebRTC/WebCodecs/MSE paths. Build gates
verify the absence of input logging and optional decoder probing. The adapted
HTML includes the notification container so errors do not cause fallback alerts.
Only fixed peer/ICE state messages and a native H264 capability flag are exposed
for WebRTC diagnostics; SDP and raw diagnostic payloads are not logged.
