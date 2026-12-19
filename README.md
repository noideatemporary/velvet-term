# VelvetTerm

A **213 KB** Vulkan 1.3 GPU terminal emulator written in **100% pure Velvet (`.vlv`)** — zero C, zero Zig, zero Rust, zero LLVM, zero GLSL.

Includes its own pure-Velvet SPIR-V 1.3 shader bytecode emitter, AVX2/SWAR VT500/xterm parser with compile-time SMT proofs, native Wayland (`xdg-shell` + `xkbcommon`) and X11 windowing, FreeType2 4,096-slot Unicode glyph atlas, and decoupled PTY I/O thread.

---

## Download & Run (Linux `x86_64`)

Grab the prebuilt static executables from the **[v0.1.0 Release](https://github.com/noideatemporary/velvet-term/releases/tag/v0.1.0)**:

```bash
# Download both binaries (~335 KB total)
curl -fLO https://github.com/noideatemporary/velvet-term/releases/download/v0.1.0/velvet_term
curl -fLO https://github.com/noideatemporary/velvet-term/releases/download/v0.1.0/bench_vt
chmod +x velvet_term bench_vt

# 1. Run the full Ghostty-parity correctness + VT throughput suite (2.3 GB across 6 workloads):
./bench_vt

# 2. Run real Linux kernel PTY end-to-end throughput benchmarks:
./velvet_term --bench-pty

# 3. Measure cold startup -> first rendered Vulkan 1.3 frame (auto-detects Wayland or X11):
./velvet_term --bench-startup

# 4. Run 2,000 real Vulkan 1.3 frames (120x40 TrueColor + Bold + CJK + Unicode, 1 draw call/frame):
./velvet_term --bench-gpu

# 5. Launch interactive terminal (or force native Wayland with --wayland):
./velvet_term
./velvet_term --wayland
```

*Runtime shared libraries loaded dynamically via `dlopen` only when needed: `libvulkan.so.1`, `libfreetype.so.6`, and either `libwayland-client.so.0` + `libxkbcommon.so.0` (Wayland) or `libX11.so.6` (X11). `--bench-pty`, `--headless`, and `bench_vt` require no display server or GPU.*

---

## Benchmarks (Exact Same 213 KB Single Binary Across 3 Machines)

Every benchmark runs with the full terminal state active (no shortcuts): **10 MB 4,096-row scrollback ring**, live soft-wrap tracking & reflow, **UAX #29 grapheme clusters** (ZWJ emoji, regional-indicator flags, combining marks, East Asian wide CJK), DECSTBM scroll regions, SGR TrueColor, Kitty keyboard protocol, and `?2026` synchronized output.

| Machine | CPU / GPU / Display | `bench_vt` VT Core | Real Linux PTY (`--bench-pty`) | Vulkan 1.3 GPU (`velvet_term`) |
|---|---|---|---|---|
| **Desktop** | Intel i5-13600K (AVX2), UHD 770 (ANV), XWayland & Mutter | **13.5–14.5 GB/s** ASCII, **4.44 GB/s** scroll, **3.92 GB/s** TrueColor SGR, **4.44 GB/s** cursor motion, **2.61 GB/s** mixed UTF-8, **1.61 GB/s** CJK/ZWJ (**5.54 IPC**) | **544 MB/s** raw TrueColor, **526 MB/s** raw ASCII, **200 MB/s** cooked (`OPOST\|ONLCR`) | **25 ms** X11 / **40 ms** Wayland to 1st frame, **2,249 FPS** (444 µs/frame) |
| **Server** | AMD Ryzen 7 PRO 8700GE (Zen 4 AVX2), Debian 12 | **14.9 GB/s** ASCII, **4.88 GB/s** scroll, **3.85 GB/s** cursor motion | **494 MB/s** raw TrueColor, **396 MB/s** raw ASCII, **221 MB/s** cooked | `--headless` PASS |
| **2012 Laptop** | Intel i5-3340M (Ivy Bridge, **no AVX2**), HD 4000 (**`hasvk`**), **Pure Wayland Sway** | **611 MB/s** ASCII (64-bit SWAR fallback), **584 MB/s** TrueColor, Ghostty suite PASS (zero `SIGILL`) | **270 MB/s** raw ASCII, **216 MB/s** raw TrueColor | **18 ms** native Sway Wayland to 1st frame, **1,011 FPS** (988 µs/frame) |

---

## Repository Layout

- [`src/vt_core.vlv`](src/vt_core.vlv) — Wall-1 proved VT500/xterm/Ghostty-parity state machine, 4,096-row scrollback ring + soft-wrap reflow, UAX #29 graphemes, AVX2 + 64-bit SWAR fast paths.
- [`src/velvet_term.vlv`](src/velvet_term.vlv) — Vulkan 1.3 renderer (1 instanced draw call/frame, pre-recorded static command buffers, 4,096-slot FreeType2 atlas), decoupled PTY reader thread, mouse selection, clipboard, live zoom/resize.
- [`src/bench_vt.vlv`](src/bench_vt.vlv) — Correctness suite + 2.3 GB 6-workload VT throughput benchmark harness.
- [`shaders/vlv_spirv_backend.vlv`](shaders/vlv_spirv_backend.vlv) — Pure-Velvet Khronos SPIR-V 1.3 bytecode emitter + static validator (zero GLSL / `glslang`).
- [`platform/hw_cpu.vlv`](platform/hw_cpu.vlv) — `modifier CpuPortable`: runtime `CPUID` AVX2+BMI1 detection (`cpu_has_avx2()`) + portable 64-bit SWAR fallback, with Wall-1 `forbid` laws.
- [`platform/hw_gpu.vlv`](platform/hw_gpu.vlv) — `modifier GpuPortable`: PCI vendor/device ID auto-ICD routing (Intel Gen7/8 `intel_hasvk_icd.json` vs Gen9+ `intel_icd.json` vs AMD `radeon_icd.json`) + zero-device auto-fallback.
- [`platform/os_window.vlv`](platform/os_window.vlv) — `modifier OsWindow`: unified native Wayland (`libwayland-client` + `xdg-shell` + `libxkbcommon` + `VK_KHR_wayland_surface`) and X11 (`libX11` + `VK_KHR_xlib_surface`) using Velvet's `fn_cb_ptr()` C-ABI callback trampolines.
- [`SKILL.md`](SKILL.md) — Drop-in Velvet language guide for AI coding agents & humans (exact syntax, `refines`, `modifier`, `forbid`, API curls).
- [`THREAT_MODEL.md`](THREAT_MODEL.md) — Explicit Trusted Computing Base (TCB), Wall-1/Wall-2/Wall-3 boundaries, and `vlv_x86_verify` binary checks.
- [`velvet_term.velvet.axioms`](velvet_term.velvet.axioms) — Machine-generated trust-boundary receipt listing every proved law and every `cap(io)` / FFI axiom in `velvet_term`.

### Machine-Checked Binary Verification (`vlv_x86_verify`)

The published `velvet_term` binary passes our independent Pure-Velvet ELF64/x86-64 binary verifier:

```text
VERIFIED [x86_64:ok] elf_bytes=213680 text_bytes=200640 funcs=424 align16_frames=121 c_trampolines=12 user_syscalls=120 w_xor_x=OK cpuid_xgetbv=OK
```

---

## Try Velvet via the Live Compiler API (<200 ms, No Login)

Velvet is a self-hosted systems language with built-in compile-time SMT verification (**Wall 1** `ensures`/`forbid`), explicit capability boundaries (**Wall 2** — pure code has zero syscalls unless granted `cap(io)`), and composable verified **`modifier`** wrappers (`with ModA, ModB`).

Docs & syntax cheatsheet: **[https://velvetcuriosity.com/docs](https://velvetcuriosity.com/docs)** *(the main site [velvetcuriosity.com](https://velvetcuriosity.com) is an early playground for publishing and remixing proved Velvet software).*

```bash
# Prove a modifier + forbid invariant and compile to a standalone Linux x86_64 ELF64 binary (~100-180 ms):
curl -sS -X POST https://velvetcuriosity.com/api/code/x86 \
  -H 'Content-Type: application/json' \
  -d '{"code":"modifier Cap100(a: u32, b: u32) -> u32 =\n  let v: u32 = proceed(a, b)\n  if v > 100 then 100 else v\n\ndef safe_add(a: u32 in 0..200, b: u32 in 0..200) with Cap100 -> u32\n  ensures result <= 100\n=\n  a + b\n\nforbid exceeds_cap(a: u32 in 0..200, b: u32 in 0..200):\n  safe_add(a, b) > 100\n\ndef main() -> i64 = i64(safe_add(80, 90))\n"}' \
  -o mod_test.elf && chmod +x mod_test.elf && ./mod_test.elf; echo "exit=$?"

# Violate an invariant -> instant counterexample witness (~80 ms):
curl -sS -X POST https://velvetcuriosity.com/api/code/verify \
  -H 'Content-Type: application/json' \
  -d '{"code":"def bad_add(a: u32 in 0..200, b: u32 in 0..200) -> u32\n  ensures result <= 100\n=\n  a + b\n"}'
```

*(The public API enforces strict Wall-2 pure-compute sandboxing: `cap(io)`, FFI, and filesystem includes are denied publicly. `.wasm` compilation is also available at `POST /api/code/wasm`.)*
