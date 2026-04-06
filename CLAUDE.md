# Linux Native Support

## Root Cause

Directly opening a `.dmi` file crashes at `scripts/main.lua:235` with "attempt to call nil value" because `package.loadlib()` returns nil when it cannot load `libdmi.so`.

Aseprite statically links Lua 5.4 but does **not** export those symbols from the binary. When Lua calls `package.loadlib()` internally via `dlopen(libdmi.so, RTLD_NOW)`, the dynamic linker cannot resolve the Lua C API symbols that `libdmi.so` depends on, so `dlopen` fails and returns nil.

On macOS this works because `.cargo/config.toml` already adds `-undefined dynamic_lookup`, which defers symbol resolution to runtime. Linux has no equivalent entry — that is what needs to be fixed.

## Fix

Two files need to be changed.

### 1. Export Lua symbols from the aseprite binary

**File**: `/home/reve/projects/aseprite/src/CMakeLists.txt`

After line 227 (`target_link_libraries(aseprite app-lib)`), insert:

```cmake
if(UNIX AND NOT APPLE)
  target_link_options(aseprite PRIVATE "-Wl,--export-dynamic")
endif()
```

`--export-dynamic` adds all statically-linked symbols (including the bundled Lua 5.4 implementation) to the binary's dynamic symbol table so that `dlopen`-loaded libraries can find them at runtime.

Rebuild aseprite:
```sh
ninja -C /home/reve/projects/aseprite/build aseprite
```

### 2. Allow undefined Lua symbols when building libdmi.so

**File**: `/home/reve/projects/aseprite-dmi/.cargo/config.toml`

Append a Linux target section (mirrors the existing macOS sections):

```toml
[target.x86_64-unknown-linux-gnu]
rustflags = ["-C", "link-arg=-Wl,--allow-shlib-undefined"]
```

This suppresses linker errors for the Lua API symbols that are intentionally left unresolved in `libdmi.so` at build time (they are satisfied at runtime by the aseprite binary).

Build the extension:
```sh
cd /home/reve/projects/aseprite-dmi && python3 tools/build.py
```

This produces `dist/aseprite-dmi-linux.aseprite-extension`.

## Install

Drag `dist/aseprite-dmi-linux.aseprite-extension` into Aseprite, or use Edit > Preferences > Extensions > Add Extension.

## Verification

```sh
# Confirm Lua symbols are now in the dynamic symbol table
nm -D /home/reve/projects/aseprite/build/bin/aseprite | grep lua_gettop
# Expected: something like "0000000000064af50 T lua_gettop"
```

Then restart Aseprite and open a `.dmi` file directly via File > Open. It should open without a crash. The sprite sheet dropdown path (which already worked) should continue to work.
