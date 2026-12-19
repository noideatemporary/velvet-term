# Velvet & VelvetTerm Threat Model and Trusted Computing Base (TCB)

Inspired by transparent systems-verification practice, this document states **exactly** what Velvet proves, what is verified at the machine-code byte level, and what remains in the Trusted Computing Base (TCB).

---

## 1. What Is Proved vs. What Is Trusted

### Formally Verified (Wall 1 — Compile-Time SMT)
- Pure `def` / `op` contracts (`requires`, `ensures`, `forbid`, `refines <ref_fn>` equivalence proofs, and `modifier` laws) over bounded domains (`in lo..hi`).
- Array index bounds (`0 <= idx < arr.len`) and checked integer arithmetic overflow freedom in pure Wall-1 functions.
- Constant-time dataflow isolation (`.secret` types cannot influence branch conditions or memory indices).
- **Proof-driven DCE:** branches proved unreachable by Wall 1 are automatically stripped before codegen.

### Verified at the Raw ELF64 / x86-64 Machine-Code Level (`vlv_x86_verify` & `vlv_x86_tv`)
Independently of `vlv_x86_backend` (with zero trust in register allocation, peephole fusion, or instruction encoding), our Pure-Velvet binary verifiers inspect the final emitted ELF64 bytes directly:
- **Structural & Security Verification (`vlv_x86_verify`, 5.7 KB):**
  - Valid ELF64 `EM_X86_64` header and entry point strictly inside executable `.text`.
  - **Strict W^X:** zero program headers are simultaneously writable and executable (`PF_W | PF_X`).
  - **Stack frame alignment:** Velvet function prologues maintain 16-byte SysV AMD64 alignment.
  - **C-ABI callback trampolines (`fn_cb_ptr`):** preserve `r12` across foreign calls and target valid function prologues inside `.text`.
  - **Wall-2 pure-binary syscall proof (strict mode):** verifies **zero user `syscall` (`0F 05`) instructions** exist anywhere in `.text` outside `_start`'s single `exit_group(231)` stub.
  - **Hardware portability guard check:** verifies `CPUID` (`0F A2`) + `XGETBV` (`0F 01 D0`) guards are present in binaries containing AVX2 fast paths.
- **Symbolic x86-64 → SMT Translation Validation (`vlv_x86_tv`, 18.9 KB):**
  - Independently decodes and symbolically executes the **actual emitted x86-64 machine-code bytes** of pure functions in `.text` (including ALU ops, `lea`, `imul`, shifts, stack slots, conditional branches, and inter-procedural `call rel32` chains).
  - Emits SMT equivalence obligations proving `__x86_rax(rdi, rsi, ...) == velvet_spec_result(p0, p1, ...)` directly from the raw ELF64 bytes — catching even 1-byte miscompilations or immediate/opcode flips in the final binary with an exact counterexample witness.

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
3. **The x86-64 / Wasm backends (`vlv_x86_backend`, `vlv_wasm_backend`):** For pure acyclic x86-64 functions lifted by `vlv_x86_tv`, backend semantic preservation is independently proved from raw ELF64 bytes via SMT (`__x86_rax == result`) without trusting `vlv_x86_backend`, `stage74` regalloc, or `stage75` peephole optimizations. For looping/`cap(io)`/SIMD/Wasm code, `vlv_x86_verify` checks structural, W^X, alignment, trampoline, and syscall invariants while full instruction-level refinement remains in the TCB.
4. **Foreign code (`cap(io)` + FFI):** In `velvet_term`, calls into Linux syscalls and dynamically loaded system libraries (`libvulkan.so.1`, `libfreetype.so.6`, `libwayland-client.so.0`, `libxkbcommon.so.0`, `libX11.so.6`, `libc.so.6`) are **trusted axioms**, not verified. Likewise, SIMD/raw-pointer fast paths inside `cap(io)` functions in `vt_core.vlv` are tested by the Ghostty-parity correctness suite rather than formally proved equivalent to the scalar path.
5. **Hardware & Linux kernel:** Correct CPU execution (x86-64), GPU Vulkan drivers (`ANV`, `HasVK`, `RADV`), and Linux kernel syscall/PTY semantics.

---

## 3. Public Compiler API Security Boundary (`velvetcuriosity.com/api/code/*`)

- Enforces **Wall-2 strict mode** unconditionally: any `cap(io)`, `sys_*`, FFI, or filesystem `include` is rejected before compilation.
- Outputs are compiled without executing untrusted user binaries on the server.
- Bounded input size, sliding-window rate limits, and isolated least-privileged service execution.
