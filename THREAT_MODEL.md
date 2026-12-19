# Velvet & VelvetTerm Threat Model and Trusted Computing Base (TCB)

Inspired by transparent systems-verification practice, this document states **exactly** what Velvet proves, what is verified at the machine-code byte level, and what remains in the Trusted Computing Base (TCB).

---

## 1. What Is Proved vs. What Is Trusted

### Formally Verified (Wall 1 — Compile-Time SMT)
- Pure `def` / `op` contracts (`requires`, `ensures`, `forbid`, `refines <ref_fn>` equivalence proofs, and `modifier` laws) over bounded domains (`in lo..hi`).
- Array index bounds (`0 <= idx < arr.len`) and checked integer arithmetic overflow freedom in pure Wall-1 functions.
- Constant-time dataflow isolation (`.secret` types cannot influence branch conditions or memory indices).
- **Proof-driven DCE:** branches proved unreachable by Wall 1 are automatically stripped before codegen.

### Verified at the Raw ELF64 / x86-64 Machine-Code Level (`vlv_x86_verify`)
Independently of `vlv_x86_backend`, our Pure-Velvet binary validator (`vlv_x86_verify`, itself Wall-1 bounds-proved) inspects the final emitted ELF64 bytes and checks:
- Valid ELF64 `EM_X86_64` header and entry point strictly inside executable `.text`.
- **Strict W^X:** zero program headers are simultaneously writable and executable (`PF_W | PF_X`).
- **Stack frame alignment:** Velvet function prologues (`push rbp; mov rbp, rsp` + callee-saved pushes + `sub rsp, imm32`) maintain 16-byte SysV AMD64 alignment.
- **C-ABI callback trampolines (`fn_cb_ptr`):** preserve `r12` across foreign calls and target valid function prologues inside `.text`.
- **Wall-2 pure-binary syscall proof (strict mode):** verifies **zero user `syscall` (`0F 05`) instructions** exist anywhere in `.text` outside `_start`'s single `exit_group(231)` stub.
- **Hardware portability guard check:** verifies `CPUID` (`0F A2`) + `XGETBV` (`0F 01 D0`) guards are present in binaries containing AVX2 fast paths.

### Machine-Auditable Trust Receipts (`velvetc --axioms`)
Every program can emit a `.velvet.axioms` manifest (see [`velvet_term.velvet.axioms`](velvet_term.velvet.axioms)) enumerating:
- Every Wall-1 proved `MODIFIER`, `FORBID`, `REFINES`, and `ENSURES` theorem.
- Every Wall-2 `cap(io)` function.
- Every unverified `FFI_AXIOM` (`ffi_dlopen`, `ffi_dlsym`, `ffi_invoke`, `fn_cb_ptr`) and `RAW_PTR` (`ptr_read_*`, `ptr_write_*`, `ptr_of`) call site.

For a 100% pure Wall-2 program, `velvetc --axioms` reports `verdict: ZERO_UNVERIFIED_AXIOMS`.

---

## 2. Trusted Computing Base (TCB)

To trust a compiled Velvet binary without manually auditing every line, you currently trust:

1. **The frontend (`vlv_frontend`) & driver (`velvetc`):** Parsing `.vlv` source into AST, lowering to Math IR JSON, and emitting VIR4 IR are **not** formally proved equivalent to a formal surface grammar semantics. (The frontend and backend do self-host to a bit-identical fixed point.)
2. **The SMT solver (`prove-cli`):** Wall-1 verdicts depend on `prove-cli`'s soundness.
3. **The x86-64 / Wasm backends (`vlv_x86_backend`, `vlv_wasm_backend`):** `vlv_x86_verify` checks structural, W^X, alignment, trampoline, and syscall invariants on the raw ELF bytes, but does **not** yet prove full instruction-by-instruction functional refinement from VIR4 to an x86-64 ISA model (unlike CompCert or Anthropic's Rattle `x86-model/`).
4. **Foreign code (`cap(io)` + FFI):** In `velvet_term`, calls into Linux syscalls and dynamically loaded system libraries (`libvulkan.so.1`, `libfreetype.so.6`, `libwayland-client.so.0`, `libxkbcommon.so.0`, `libX11.so.6`, `libc.so.6`) are **trusted axioms**, not verified. Likewise, SIMD/raw-pointer fast paths inside `cap(io)` functions in `vt_core.vlv` are tested by the Ghostty-parity correctness suite rather than formally proved equivalent to the scalar path.
5. **Hardware & Linux kernel:** Correct CPU execution (x86-64), GPU Vulkan drivers (`ANV`, `HasVK`, `RADV`), and Linux kernel syscall/PTY semantics.

---

## 3. Public Compiler API Security Boundary (`velvetcuriosity.com/api/code/*`)

- Enforces **Wall-2 strict mode** unconditionally: any `cap(io)`, `sys_*`, FFI, or filesystem `include` is rejected before compilation.
- Outputs are compiled without executing untrusted user binaries on the server.
- Bounded input size, sliding-window rate limits, and isolated least-privileged service execution.
