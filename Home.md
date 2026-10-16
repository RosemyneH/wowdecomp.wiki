# WASM addons

Sandboxed `wasm32` packages for the wowdecomp 3.3.5a client. They run beside FrameXML in their own Wasmtime instance. Install a package by copying its folder into `Interface/WasmAddOns/`.

| Page | What it covers |
|---|---|
| [Writing addons](Writing-Addons) | Build, `addon.toml`, permissions, frames, inspect |
| [Lua to WASM](Lua-to-WASM) | 3.3.5 calls mapped onto the host ABI |
| [Architecture](Architecture) | Where the runtime sits in the client |

The same text lives in the repo as `Addons/Wasm/README.md`, `docs/lua-wasm.md`, and `docs/wasm-addon-architecture.md`.

## Ports

Clean-room layouts, not the upstream Lua sources.

| Port | Id | Draws |
|---|---|---|
| ElvUI | `port.elvui` | Player, target, target-of-target, focus, party, and a top data bar |
| WIM | `port.wim` | Per-person whisper windows, history, enter to send |

```text
wasmgrant port.elvui units.read
wasmgrant port.wim chat.read
wasmgrant port.wim chat.send
wasmgrant port.wim storage.read
wasmgrant port.wim storage.write
```

Until those grants, the panels still show and the sensitive payloads stay redacted.

`port.elvui` and `port.wim` load the real Lua addons. Declare `lua.full` and call `lua_exec`, `lua_load`, or `lua_load_addon`. Drop `ElvUI.toc` into the package, or install `Interface/AddOns/ElvUI` and `Interface/AddOns/WIM`.
