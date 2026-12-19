# Velvet Language Skill (for AI Coding Agents & Humans)

Use this guide to write **100% valid, Wall-1 formally proved Velvet (`.vlv`)** on the first try and compile it to standalone Linux `x86_64` ELF64 or WebAssembly (`.wasm`) via the live public API (<100 ms, no login required).

---

## 1. Live Public Compiler API (Zero Login, ~100 ms)

| Endpoint | Input (`application/json`) | Output |
|---|---|---|
| `POST https://velvetcuriosity.com/api/code/verify` | `{"code":"..."}` | JSON proof verdict (`proved: true` or counterexample `witness`) |
| `POST https://velvetcuriosity.com/api/code/x86` | `{"code":"..."}` | Standalone static Linux `x86_64` ELF64 binary (or JSON error) |
| `POST https://velvetcuriosity.com/api/code/wasm` | `{"code":"..."}` | WebAssembly 1.0 `.wasm` module (or JSON error) |

*Wall-2 Sandbox Rule on Public API:* Pure compute only (`def` / `op` without `cap(io)`). `cap(io)`, `sys_*`, FFI, and `include` are rejected publicly with `REJECTED [wall2:capability_denied]`.

```bash
curl -sS -X POST https://velvetcuriosity.com/api/code/x86 \
  -H 'Content-Type: application/json' \
  -d '{"code":"def main() -> i64 = 42\n"}' -o prog.elf && chmod +x prog.elf && ./prog.elf; echo "exit=$?"
```

---

## 2. Core Mental Model: The Three Walls

1. **Wall 1 (Compile-Time SMT Proofs):** Every `ensures`, `forbid`, `refines`, `requires`, array index bound, and integer overflow check is proved mathematically at compile time. Unprovable or violating code is rejected with a concrete counterexample (`witness`).
2. **Wall 2 (Capability Boundary):** Functions without `cap(io)` are guaranteed pure — zero syscalls, zero ambient I/O. Our x86-64 binary validator independently checks that pure binaries contain **zero user `syscall` (`0F 05`) bytes** outside `_start`'s `exit_group`.
3. **Wall 3 (Bounded Memory & Constant-Time Secrets):** Fixed static `state` arrays, bounded `for i in 0..N max N` loops, and `.secret` constant-time types (`u32.secret`, `u64.secret`) that forbid secret-dependent branches and array indices.

---

## 3. Exact Velvet Syntax Cheatsheet (Avoid Rust/Zig Habits!)

### Primitive Types & Domains
- Unsigned: `u8`, `u16`, `u32`, `u64`
- Signed: `i32`, `i64`
- Wrapping arithmetic (opt-in): `u32.wrap`, `u64.wrap` (default arithmetic is checked for overflow in Wall 1!)
- Constant-time secret: `u32.secret`, `u64.secret`
- Parameter domains (crucial for Wall 1!): `x: u32 in 0..1000` (inclusive `[0, 1000]`)

### Expressions vs. Statements (Important!)
- **Value-returning `if` MUST use `then` / `else`:**
  ```velvet
  let y: u32 = if x > 100 then 100 else x
  ```
- **Statement `if` uses braces `{ }` (does NOT return a value):**
  ```velvet
  if x > 100 { x = 100 }
  ```
- **Boolean operators are English words, NOT `&&` / `||`:** use `and`, `or`, `not` (`==`, `!=`, `<`, `<=`, `>`, `>=`).
- **No trailing semicolons required** (one statement per line, or `;` to separate statements on one line).
- **Explicit casts:** `u64(x)`, `u32(x)`, `i64(x)`, `u8(x)`.

### Functions (`def` / `op`), `requires`, `ensures`
```velvet
def clamp(x: u32 in 0..1000) -> u32
    requires x <= 1000
    ensures result <= 100
=
    if x > 100 then 100 else x
```
- The final expression of a function is its return value (or use `return expr`).
- `result` inside `ensures` refers to the function's return value.
- Entry point for `x86_64` executables: `def main() -> i64 = ...` (exit code is the returned `i64` mod 256).

### Compile-Time Forbidden States (`forbid`)
```velvet
forbid exceeds_cap(x: u32 in 0..1000):
    clamp(x) > 100
```
If the solver finds ANY input making the `forbid` body true, compilation fails with `{"status":"disproved","witness":{"values":{...}}}`.

### Reference-Implementation Equivalence (`refines`)
Prove an optimized function matches a simple reference implementation across its entire input domain:
```velvet
def ref_mul10(x: u32 in 0..10000) -> u32 =
    x * 10

def fast_mul10(x: u32 in 0..10000) refines ref_mul10 -> u32 =
    (x << 3) + (x << 1)
```
If `fast_mul10` disagrees with `ref_mul10` on even a single input, Wall 1 rejects compilation with the exact diverging input.

### Recursive Termination Proofs (`decreases`)
Prove recursive functions strictly decrease a well-founded measure on every recursive call path:
```velvet
def gcd(a: u32 in 1..10000, b: u32 in 0..10000) -> u32
    decreases b
=
    if b == 0 then a else gcd(b, a % b)
```
Infinite recursion (`f(n) -> f(n + 1)`) or missing base cases (`f(n) -> f(n - 1)`) are rejected at compile time with the exact non-terminating witness.

### Composable Modifiers (`modifier` / `proceed` / `with`)
Wrap functions with reusable, Wall-1 verified behavior or invariant laws:
```velvet
modifier Cap100(a: u32, b: u32) -> u32 =
    let v: u32 = proceed(a, b)
    if v > 100 then 100 else v

def safe_add(a: u32 in 0..200, b: u32 in 0..200) with Cap100 -> u32
    ensures result <= 100
=
    a + b
```
Law-only modifiers (zero runtime wrapper, attaches proved `forbid` laws to callers):
```velvet
modifier NoOverflow {
    forbid sum_oob(a: u32 in 0..100, b: u32 in 0..100):
        a + b > 200
}
```

### Bounded Loops & Static Arrays
```velvet
state table: [u32; 16]

op sum_first(n: u32 in 0..16) -> u32
    ensures result <= 1600
=
    for i in 0..n max 16
        with (acc: u32 = 0)
        invariant acc <= i * 100
    {
        acc = acc + 100
    }
    acc
```

---

## 4. Common Agent Mistakes & Instant Fixes

| Mistake | Fix |
|---|---|
| Writing `if a && b { 1 } else { 0 }` | Use `if a and b then 1 else 0` |
| Missing domain `in lo..hi` on `def` params | Always bound params (`x: u32 in 0..1000`) so Wall 1 can prove overflow freedom |
| Using `cap(io)` on the public API | Public `/api/code/*` is strictly pure Wall 2 — omit `cap(io)` and return your result from `def main() -> i64` |
| Mixing parameter types in a single pure `def` (`x: u32, y: u64`) | Keep parameters of a Wall-1 verified pure `def` in the same integer width (e.g. all `u32` or all `u64`) |
| `REJECTED [wall1:proof_failed]` | Read `witness.values` — it gives you the exact concrete input that violated your `ensures`, `forbid`, `refines`, or overflow check |
