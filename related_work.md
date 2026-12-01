# Related Work

This was created by claude.

## 0. The niche

We look for systems that meet **all** of the following:

1. **Dynamically typed source language** from the JS / Python / Lua family. PHP and Ruby count too: they are scripting languages with the same value model of dynamic values, tables/dicts/objects and first-class functions.
2. **Compiled ahead of time** (AOT) for performance. That means no runtime profiling, no JIT and no deoptimization.
3. **No static subset required.** Every program that is valid in the language compiles. A *closed world* is an acceptable restriction: no `eval`, no runtime code loading, the whole program is available. That is what makes whole-program analysis possible.
4. **Pay-as-you-go performance.** Code whose types are "obvious" should compile to roughly what a C programmer would write: unboxed ints, direct calls, flat data. Only code that actually uses dynamic features (polymorphic values, heterogeneous containers, dynamic keys, …) pays for tags, boxing and dispatch.

Criterion 4 is the hard part. Most systems satisfy 1–3 by compiling *everything* to boxed values and runtime calls. Others satisfy 1, 2 and 4 by *rejecting* anything that is not statically typable. Very few systems satisfy all four. Where they do, they reach criterion 4 in one of four ways:

| Mechanism | Idea | Sound? | Examples |
|---|---|---|---|
| **(I) Inference → representation** | whole-program analysis proves a location is monomorphic, so it gets an unboxed layout | yes | HPHPc, Starkiller, Mascarenhas' Lua→CLR, Stalin/Bigloo (Lisp) |
| **(S) Speculation + guards** | emit a best-guess fast path guarded by a type check, with a generic slow path | yes (the guards make it so) | Hopc, Luau native codegen, Ye et al. 2023 |
| **(A) Annotations** | the programmer's types unlock the fast path, and untyped code stays generic | yes if the annotations are checked | Static Hermes, mypyc, Cython, Sorbet Compiler |
| **(N) None** | everything is a boxed value; only interpreter dispatch is removed | — | Nuitka, LuaAOT, Natalie |

Only (I) and (S) truly satisfy criterion 4, because (A) makes the programmer pay with annotations. (A) is still relevant, because it solves the same *boundary* problem: converting between specialized and boxed representations.

(For reference: gradu is a small Lua-like language with no `eval`. Its current prototype is of type (I). The comparison below is about the niche, not about the details of that prototype.)

Legend used in the tables: **✅** fits the criterion, **◐** partially, **❌** no.

---

## Overview: comparison matrix

The columns are the four criteria from §0:

- **C1** dynamic language from the JS/Python/Lua family;
- **C2** AOT;
- **C3** accepts the full language (a closed world is OK);
- **C4** fast where the types are obvious, *without* annotations.

The mechanisms are **I** (inference), **S** (speculation + guards), **A** (annotations) and **N** (none) from §0. A system belongs to the niche only if it has ✅ (or a near-✅) in every column.

| System | Lang | C1 | C2 | C3 | C4 | Mech. | Where it falls short |
|---|---|---|---|---|---|---|---|
| **— in the niche —** | | | | | | | |
| **Hopc** | JS | ✅ | ✅ | ✅ | ✅ | S | proof-free: guards remain everywhere; research only |
| **Ye et al. 2023** | Python | ✅ | ✅ | ✅ | ✅ | S | heuristic (ML) inference; research prototype |
| **Lua → CLR** (Mascarenhas) | Lua | ✅ | ✅¹ | ✅ | ✅ | I | targets CIL rather than native code; research (2005–09) |
| **HPHPc** | PHP | ✅ | ✅ | ◐ | ✅ | I | imprecise on large code; abandoned for a JIT |
| **Starkiller** | Python | ✅ | ✅ | ◐ | ✅ | I | never finished |
| **phc** | PHP | ✅ | ✅ | ✅ | ◐ | I (weak) | most values stay Zend values |
| **PeachPie** | PHP | ✅ | ✅¹ | ◐ | ◐ | I + A | inference is shallow, relies on type hints |
| **Luau native codegen** | Luau | ✅ | ◐² | ✅ | ◐ | S + A-hints | only local guessing, no whole-program inference |
| **Aigner & Marr** | Python | ✅ | ✅ | ✅ | ✅ | I + S | position paper, no system yet |
| **— typical contenders —** | | | | | | | |
| **Cython** | Python | ✅ | ✅ | ✅ | ❌ | A | fast only with `cdef` / C types; plain Python ≈ Nuitka speed |
| **mypyc** | Python | ✅ | ✅ | ◐ | ❌ | A | needs PEP 484 types; restrictions on native classes |
| **Nuitka** | Python | ✅ | ✅ | ✅ | ❌ | N | everything is a `PyObject*` |
| **RPython** | Python 2 subset | ✅ | ✅ | ❌ | ✅ | I | rejects programs that don't type; dynamism only at import time |
| **Shed Skin** | Python subset | ✅ | ✅ | ❌ | ✅ | I | rejects (no union types at all) |
| **Codon** | Python-like | ◐ | ✅ | ❌ | ✅ | I | static semantics with Python syntax; a variable can't change type |
| **Mojo** | Python-like | ◐ | ✅ | ❌ | ❌ | A | its own static language; dynamic code is delegated to CPython |
| **Pythran** | Python/NumPy subset | ✅ | ✅ | ❌ | ✅ | I | numeric kernels only; entry-point signatures required |
| **Numba** | Python/NumPy subset | ✅ | ❌³ | ❌ | ✅ | I | JIT; nopython subset only |
| **Julia** | Julia | ◐⁴ | ❌⁵ | ✅ | ✅ | I (per specialization) | JIT at first call; static AOT (`juliac --trim`) needs a static subset |
| **PyPy** | Python | ✅ | ❌ | ✅ | ✅ | tracing JIT | JIT; warm-up, memory |
| **LuaJIT** | Lua | ✅ | ❌ | ✅ | ✅ | tracing JIT | JIT; not available on JIT-forbidding platforms |
| **V8 / SpiderMonkey / JSC** | JS | ✅ | ❌ | ✅ | ✅ | JIT + IC + deopt | JIT |
| **HHVM** | PHP / Hack | ✅ | ❌ | ✅ | ✅ | JIT | JIT (HPHPc's successor) |
| **Static Hermes** | JS / TS / Flow | ✅ | ✅ | ✅ | ❌ | A | untyped JS stays generic |
| **Porffor** | JS / TS | ✅ | ✅ | ◐ | ❌ | unchecked A | wrong hints can crash; incomplete |
| **SJS** | JS subset | ✅ | ✅ | ❌ | ✅ | I | rejects; fixed object layouts |
| **AssemblyScript** | TS-like | ◐ | ✅ | ❌ | ❌ | A | fully static language |
| **LuaAOT** | Lua | ✅ | ✅ | ✅ | ❌ | N | only removes interpreter dispatch |
| **Pallene** | typed Lua | ◐ | ✅ | ❌ | ❌ | A | typed companion language; untyped code stays in Lua |
| **Nelua** | Lua-like | ❌ | ✅ | ❌ | ◐ | A + I | statically typed language |
| **Sorbet Compiler** | Ruby | ✅ | ✅ | ✅ | ❌ | A | needs Sorbet sigs |
| **Spinel** | Ruby subset | ✅ | ✅ | ❌ | ✅ | I | rejects untypable code |
| **Crystal** | Ruby-like | ◐ | ✅ | ❌ | ✅ | I | static language; unions must type-check |
| **KPHP** | PHP | ✅ | ✅ | ◐ | ✅ | I | incompatible class types are errors |
| **— Lisp relatives —** | | | | | | | |
| **Stalin** | Scheme | ❌ | ✅ | ◐ | ✅ | I | closed world; very slow compiles |
| **SBCL** | Common Lisp | ❌ | ✅ | ✅ | ◐ | I + A | best code needs declarations |
| **Bigloo** | Scheme | ❌ | ✅ | ✅ | ◐ | I + A | — |

¹ Compiles to .NET IL, which the CLR then JIT-compiles. The *source* compilation is ahead of time and uses no runtime feedback.
² Compiled at load time, without profiling.
³ AOT via `numba.pycc` existed but is deprecated.
⁴ Dynamically typed, but outside the JS/Python/Lua family. Multiple dispatch is central to the language.
⁵ PackageCompiler caches JIT output in a sysimage. `juliac --trim` produces true AOT binaries, but only for statically resolvable code.

Reading the matrix: the **C3 ❌** rows (RPython, Shed Skin, Codon, Spinel, SJS, …) have the right analysis and the wrong contract. The **C4 ❌** rows (Cython, mypyc, Static Hermes, Mojo, Sorbet, …) have the right contract, but make the programmer pay with annotations. The **C2 ❌** rows (Julia, PyPy, LuaJIT, V8) show that C3 + C4 together are achievable, but with runtime feedback.

---

## 1. Systems that occupy the niche

See the top block of the matrix. The details:

### 1.1 Hopc / Hop.js (Manuel Serrano, Inria): JavaScript

- JS → Scheme → C, built on Bigloo. It targets **full ECMAScript**, not a subset.
- **Mechanism (S).** Hopc "generates its best-case code and protects it with guards". It infers or guesses likely types (e.g. that a variable is a small integer or an array index), generates **type-specialized function versions** plus a generic version, and uses **property caches** with statically predicted hidden classes for object accesses. Proofs are not required, because guards keep everything correct.
- This is the most complete, best-evaluated AOT system for a JS-family language. Its evaluation is against V8 / SpiderMonkey / JavaScriptCore, and it gets within reach of the JITs on many benchmarks.
- Papers:
  - M. Serrano. *JavaScript AOT Compilation.* DLS 2018.
  - M. Serrano, M. Feeley. *Property Caches Revisited.* CC 2019.
  - M. Serrano. *Of JavaScript AOT Compilation Performance.* ICFP 2021 (PACMPL 5, art. 70).
  - A. Poirier, E. Rohou, M. Serrano. *An Attempt to Catch Up with JIT Compilers: The False Lead of Optimizing Inline Caches.* Programming 2025 (arXiv:2502.20547). This asks what remains of the AOT–JIT gap and finds that optimizing ICs is not where the gap is.
- **Takeaway:** the strongest evidence that the niche is viable for JS. It also maps out where AOT without proofs loses: polymorphic sites and numbers whose int/float status cannot be decided.

### 1.2 HipHop for PHP (HPHPc), Facebook, 2010–2013

- PHP → C++. **Mechanism (I):** whole-program type inference. Variables with a single inferred type became native C++ types (`int64`, `String`, `Array`, object pointers). Everything else became a boxed `Variant`. This is the clearest industrial instance of "typed-looking code is fast, the rest is boxed".
- ◐: some dynamic features (`eval`, parts of `create_function`, some variable-variable patterns) were unsupported or degraded. That is effectively the closed-world restriction.
- H. Zhao, I. Proctor, M. Yang, X. Qi, M. Williams, Q. Gao, G. Ottoni, A. Paroski, S. MacVicar, J. Evans, S. Tu. *The HipHop Compiler for PHP.* OOPSLA 2012.
- **The historical lesson matters.** Facebook replaced HPHPc with the **HHVM JIT**. Two reasons were given. First, on a huge, organically grown PHP codebase, too many locations inferred to `Variant`, so the "pay-as-you-go" promise degraded to "pay everywhere". Second, the multi-hour builds and huge binaries hurt deployment. G. Ottoni. *HHVM JIT: A Profile-Guided, Region-Based Compiler for PHP and Hack.* PLDI 2018 discusses the comparison. Any work in this niche should explain why that outcome need not repeat, e.g. through more precise analysis (context / allocation-site sensitivity), a language designed to make inference easy, or a different program scale.

### 1.3 phc (Biggar, de Vries, Gregg, Trinity College Dublin)

- PHP → C. It links against the Zend engine and **reuses the interpreter's value representation and runtime** for anything dynamic, and adds SSA-based analyses (type inference, alias analysis, constant propagation) on top.
- P. Biggar, E. de Vries, D. Gregg. *A Practical Solution for Scripting Language Compilers.* SAC 2009.
- P. Biggar. *Design and Implementation of an Ahead-of-Time Compiler for PHP.* PhD thesis, TCD, 2010.
- **Takeaway:** the thesis contains a detailed discussion of *which language features defeat static analysis*: references, `$$var`, `extract`, dynamic includes. This is useful when deciding what a new language in the niche should simply leave out.

### 1.4 PeachPie (successor of Phalanger)

- PHP → .NET IL via Roslyn. Type analysis selects native CLR types (`long`, `double`, `string`, classes) where possible, and falls back to a boxed `PhpValue` otherwise. PHPDoc and type hints refine the analysis.
- Phalanger: T. Matoušek, L. Prošek, J. Míšek et al., Charles University, mid-2000s.
- Roadsend PHP (PHP → Scheme → C via Bigloo) is an older relative.

### 1.5 Starkiller (Michael Salib, MIT, 2004): Python

- Python → C++ with **(I)** whole-program type inference based on Agesen's **Cartesian Product Algorithm** (one specialization per tuple of argument types). It explicitly aimed at *nearly all* of Python, excluding only dynamic code generation (`eval`, `exec`). That is exactly the closed-world restriction.
- M. Salib. *Starkiller: A Static Type Inferencer and Compiler for Python.* MEng thesis, MIT, 2004.
- It was never released in finished form. Its analysis lineage continued in **Shed Skin**, which chose to *reject* untypable programs instead (see §2.1).
- **Takeaway:** the closest Python ancestor to the niche. CPA-style function cloning is the main tool for keeping polymorphic *callers* from poisoning monomorphic *callees*.

### 1.6 Concrete type inference via ML + SMT (Ye, Zhao, Shirako, Sarkar): Python

- F. Ye, J. Zhao, J. Shirako, V. Sarkar. *Concrete Type Inference for Code Optimization using Machine Learning with SMT Solving.* OOPSLA 2023.
- It infers **concrete** types for unannotated Python, with ML proposing types and SMT checking them for consistency, and then compiles to C++. The generated code also contains a **fallback to the original Python code** in case runtime types don't match the inferred ones. That makes it (S), and it accepts any program.
- **Takeaway:** a modern Python point in the niche. The inference is heuristic, but correctness comes from guards and a dynamic fallback.

### 1.7 Lua on the CLR with type inference (Fabio Mascarenhas, PUC-Rio)

- F. Mascarenhas, R. Ierusalimschy. *Running Lua Scripts on the CLR through Bytecode Translation.* JUCS 11(7), 2005.
- F. Mascarenhas, R. Ierusalimschy. *Efficient Compilation of Lua for the CLR.* SAC 2008, pp. 217–221.
- F. Mascarenhas de Queiroz. PhD thesis, PUC-Rio, 2009 (advisor: R. Ierusalimschy). It describes a constraint-based type inference for Lua.
- **Mechanism (I)** for **full Lua**. Inferred types let the compiler use native CLR types and avoid boxing. The thesis reports that the type-inference-driven optimizations had by far the largest impact, and that the best configuration beat the Lua interpreter and LuaJIT 1.1.5 on most benchmarks. It also notes that inference degrades across module boundaries, which argues for closed-world, whole-program compilation.
- **Takeaway:** the closest direct prior work for a *Lua-like* language in this niche, and largely overlooked.

### 1.8 Luau native code generation (Roblox)

- Luau is a gradually typed Lua dialect. Native codegen compiles marked functions to machine code at load time, with no profiling. **Mechanism (S)**: it guesses likely types (e.g. `a + b` is numeric), emits fast path plus generic fallback, and uses **function-argument type annotations as checked hints** (e.g. `Vector3`) to pick better fast paths. Wrong annotations only cost speed, never correctness.
- Docs: *Native code generation*, create.roblox.com/docs/luau/native-code-gen. *Luau Recap: July 2024*.
- **Takeaway:** an industrial Lua-family system with exactly the "never reject, only get slower" contract. The difference is that it relies on local guessing rather than whole-program inference.

### 1.9 Static Hermes (Meta), untyped mode

- `shermes` compiles JS to C / native. **Untyped JS is accepted** and compiled to generic native code. Code with **sound** Flow / TypeScript annotations gets typed, unboxed code. It ships as part of Hermes V1 in React Native.
- Its author, T. Mikov, earlier wrote **jscomp**, an AOT JS → C++ compiler that listed whole-program type inference as a planned optimization. It was never finished and was archived in 2025.
- **Takeaway:** the best industrial example of "same compiler; typed is fast; untyped still works". On criterion 4 it is type (A), not (I): the fast path depends on the programmer writing types.

### 1.10 Porffor

- An experimental AOT JS/TS → Wasm / C compiler written from scratch. It accepts plain JS (coverage is still incomplete). Its `--opt-types` flag uses TS annotations as **unchecked** hints, and its author notes that without deoptimization wrong hints can crash. This is the clearest illustration of why the niche needs either *sound* inference (I) or *guards* (S).
- https://github.com/CanadaHonk/porffor ; https://goose.icu/porffor-types

### 1.11 AOT meta-compilation (Aigner & Marr)

- *Towards Ahead-of-Time Meta-Compilation of Dynamic Languages with an Extensible Type Analysis.* ICOOOLPS 2026 (position paper).
- It derives an AOT compiler from an interpreter. It argues that AOT compilation of dynamic languages needs a robust, extensible type analysis, inserts guarded speculative results, and keeps a **general interpreter as fallback** for highly dynamic or megamorphic code. Its stated goal is very close to the niche.

---

## 2. Near misses, grouped by the criterion they violate

### 2.0 The usual suspects, briefly

These are the systems people name first when "fast Python/JS/Lua" comes up, and the reason each one misses the niche.

- **Julia** comes closest in spirit. It has full dynamic typing with `eval`, and type inference runs per method specialization. Type-stable code compiles to unboxed native code, and unstable code gets boxes and dynamic dispatch. That is exactly the pay-as-you-go contract. But compilation happens *at runtime* (when a method is first called with a new tuple of argument types), so it is a JIT without speculation. Julia does not need deoptimization, because it specializes on the *actual* argument types, which it knows at call time. AOT options: PackageCompiler caches compiled specializations in a sysimage, and the JIT remains for everything else. `juliac --trim` (1.12) produces small standalone binaries, but only for code whose dispatch resolves statically. That shows how hard C2 + C3 + C4 together are, even for Julia. Bezanson, Chen, Chung, Karpinski, Shah, Vitek, Zoubritzky, *Julia: Dynamism and Performance Reconciled by Design*, OOPSLA 2018. Also Pelenitsyn et al., *Type Stability in Julia*, OOPSLA 2021, which formalizes "type-stable ⇒ fast". That is a useful notion for describing which programs in the niche get C-like code.
- **RPython** is fully static *after* import time. Arbitrary Python (metaclasses, code generation, `exec`) runs while modules load, and then the annotator infers types over the resulting object graph. Programs that need unions it cannot represent are rejected. Its "dynamic at load time, static afterwards" split is an interesting alternative closed-world design. Rigo & Pedroni, DLS 2006; Ancona, Ancona, Cuni, Matsakis, *RPython: a Step towards Reconciling Dynamically and Statically Typed OO Languages*, DLS 2007.
- **Cython** accepts plain Python, but compiles it to CPython API calls, which gives only a modest speedup. C speed requires `cdef` declarations or pure-Python-mode annotations with C types. Its local inference is deliberately conservative: it doesn't turn Python `int` into C `long`, because overflow semantics would change. Behnel, Bradshaw, Citro, Dalcin, Seljebotn, Smith, *Cython: The Best of Both Worlds*, CiSE 2011.
- **Mojo** (Modular, 2023–) has Python-like syntax but is its own statically typed systems language: `struct`s, `fn` with typed signatures, ownership, compiled via MLIR. Early marketing promised a "Python superset", but in practice arbitrary Python runs in **CPython** through an interop layer, and the boundary is explicit. That makes C3 ❌ and C4 ❌: speed comes from writing Mojo types.
- **Codon** (Shajii et al., CC 2023) has Python syntax with static semantics. It uses bidirectional inference and monomorphization, a variable cannot change type, and `int` is 64-bit. It is extremely fast when a program is accepted. Fallback is a manual `@python` escape hatch into CPython.
- **Numba** gives type inference from the *runtime* argument types at the first call, i.e. a JIT, for a NumPy-centric subset. Its old "object mode" fallback (accept anything, run slowly) is deprecated, so it now rejects.
- **PyPy / LuaJIT / V8 / HHVM** meet C1, C3 and C4 through tracing or method JITs with speculation and deoptimization. They are the speed bar an AOT system in the niche is measured against. They cannot be used where JITs are forbidden (iOS, some consoles, some embedded targets), and they pay in warm-up and memory. Those are classic arguments for AOT.

### 2.1 They violate criterion 3: only a static subset is accepted ("the Shed Skin category")

These often have **analysis machinery very similar to what the niche needs**, but they reject programs instead of falling back.

| System | Lang | Types from | Notes |
|---|---|---|---|
| **Shed Skin** | Python ("implicitly statically typed" subset) | inference (iterative, CPA-like) | → C++. M. Dufour, MSc thesis, TU Delft, 2006. **Per-allocation-site container typing.** Starkiller's heir. |
| **RPython** | Python subset | flow-graph annotator | Rigo & Pedroni, DLS 2006; Ancona et al., DLS 2007. |
| **Codon** | Python-like | bidirectional inference, monomorphization | Shajii et al., CC 2023. Has a manual `@python` escape hatch into CPython, i.e. a coarse, programmer-chosen fallback. |
| **Pythran**, **LPython**, **Pyccel**, **Numba nopython** | Python / NumPy subsets | inference / annotations | numeric kernels. Numba used to have an "object mode" fallback; it has been deprecated. |
| **SJS** (Samsung) | JS subset | inference with **fixed object layouts** | Choi et al., SAS 2015; Chandra et al., *Type Inference for Static Compilation of JavaScript*, OOPSLA 2016. The paper says explicitly: "AOT compilation of unrestricted JavaScript is not our goal". Its object-layout inference is the most relevant part. |
| **Static TypeScript**, **AssemblyScript** | TS subsets | annotations | microcontrollers / Wasm. |
| **Pallene** (successor of Titan) | typed Lua companion | annotations | Gualandi & Ierusalimschy, SCP 2020. → C operating **directly on Lua's data structures**, so interop with plain Lua costs nothing. The "untyped part" is plain Lua running in the interpreter, so the fallback is at the module level. |
| **Nelua** | Lua-like | annotations + inference | statically typed, → C. |
| **Spinel** (Matz, 2026) | Ruby subset | whole-program fixpoint inference → C | excludes `eval`, threads, metaprogramming, and reportedly refuses code whose types it cannot determine. |
| **Crystal** | Ruby-like | global inference with **union types** | unions compile to tagged unions of exactly the possible variants, a restricted form of "boxed fallback". |
| **KPHP** (VK) | PHP | inference + PHPDoc | in between: mixing primitives falls back to `mixed`, but incompatible class types are an error. |
| **juliac --trim** | Julia | inference | a trimmed binary requires statically resolvable dispatch. |

**What the niche can learn from this category:** allocation-site–sensitive container abstraction (Shed Skin), object-layout inference for records/objects (SJS), and tagged unions of *exactly* the possible variants as a middle ground between "monomorphic" and "fully boxed" (Crystal).

### 2.2 They violate criterion 4 without annotations: types come from the programmer

Untyped code is accepted, but only annotated code gets fast. These are relevant for the **boundary** problem (coercions between typed and boxed representations) and for how they measure its cost.

- **Static Hermes** (§1.9), **mypyc** (PEP 484 Python → C ext; used for mypy and Black), **Cython** (`cdef` / pure-Python mode). Cython's default local inference only infers types that *don't change semantics*. For example, it never silently turns a Python `int` into a C `long`, because of overflow. Any language in the niche must make the same int-width decision explicitly.
- **Sorbet Compiler** (Stripe, 2021): Ruby with Sorbet sigs → LLVM → Ruby native extensions, per file.
- **Cinder Static Python** (Meta): Lu, Greenman, Meyer, Viehland, Panse, Krishnamurthi, *Gradual Soundness: Lessons from Static Python*, Programming 2023.
- **Ravi** (Lua 5.3 dialect): optional `integer`/`number`/typed-array annotations enforced at runtime. Its newer ravi-compiler works from source and adds type inference so that annotations are rarely needed. That moves it towards (I), but it is JIT/AOT and its status is unclear.
- **Wasmnizer-ts** (TS → WasmGC: static types become structs, `any` goes through a `libdyntype` runtime). **asm.js / OdinMonkey**: a module that validates is AOT-compiled, otherwise it runs as plain JS. Module-granular pay-as-you-go.
- Older optional-typing designs: **ActionScript 3 / Tamarin**, **JScript .NET**, **Dart 1** (dart2js used global inference), **Groovy `@CompileStatic`**, **Dylan** (sealing), **StaDyn** (hybrid static/dynamic `var` with inference, for .NET).
- Gradual typing performance: Takikawa et al., *Is Sound Gradual Typing Dead?*, POPL 2016; Muehlboeck & Tate, *Sound Gradual Typing is Nominally Alive and Well*, OOPSLA 2017; Kuhlenschmidt, Almahallawi, Siek, *Toward Efficient Gradual Typing for Structural Types via Coercions* (Grift, AOT), PLDI 2019; Vitousek et al., *Reticulated Python*, DLS 2014; Wrigstad et al., *like types* (Thorn), POPL 2010; Richards et al., *StrongScript*, ECOOP 2015.

### 2.3 They violate criterion 2: JIT instead of AOT

Same goal, solved with runtime feedback. These are the performance baseline to beat, and several techniques transfer to AOT.

- **Julia** is philosophically the closest. Type inference runs per method specialization; "type-stable" code becomes unboxed native code, and unstable code gets boxes and dynamic dispatch. Bezanson et al., *Julia: Dynamism and Performance Reconciled by Design*, OOPSLA 2018.
- **Psyco** (Rigo, PEPM 2004): *representation-based* specialization, i.e. choosing unboxed versus object representations. It is the JIT version of per-location representation selection.
- **Lazy Basic Block Versioning** (Chevalier-Boisvert & Feeley, ECOOP 2015, ECOOP 2016; now in YJIT). **SpiderMonkey TI** (Hackett & Guo, PLDI 2012) combines cheap unsound static inference with dynamic checks. **Kedlaya et al.**, DLS 2013, combine static inference with JIT feedback.
- **Self** (Chambers & Ungar; Hölzle & Ungar), **HHVM**, **PyPy**, **Truffle/Graal**, **LuaJIT**, **V8**, CPython's specializing interpreter (PEP 659).

### 2.4 They violate criterion 1: Lisp/Scheme family

Technically these are often the **closest designs**. Lisp compilers have pursued exactly criterion 3 + 4 for decades. They fall outside the niche only by language family.

- **Stalin** (Siskind): whole-program polyvariant flow analysis. **Per-location representations**: unboxed when the type set is a singleton, otherwise a tagged union. Flow-directed lightweight closure conversion. Closed world.
- **Bigloo** (Serrano): CFA + *storage use analysis* for unboxing. Serrano & Feeley, ICFP 1996.
- **SBCL / CMUCL "Python" compiler**: type inference + optional declarations, with **representation selection** (boxed vs. unboxed per variable, with coercions inserted at boundaries). MacLachlan, LFP 1992.
- **CHICKEN** scrutinizer: rewrites generic calls into specialized ones where it can prove types.
- **Static Basic Block Versioning** (Melançon, Feeley, Serrano, ECOOP 2024): brings BBV to AOT in Bigloo and Gambit, with termination guarantees and no profiling. It specializes *code* per type context rather than *data layout* per location. It is complementary to inference → representation.

### 2.5 Full language and AOT, but no criterion 4 (the "everything boxed" baseline)

Useful as lower bounds ("how much does removing interpreter dispatch alone buy?") and for runtime design.

- **Nuitka** (Python → C via the CPython API; typically 1–3× over CPython).
- **LuaAOT** (Gualandi & Ierusalimschy, *A Surprisingly Simple Lua Compiler*, SBLP 2021; extended version in JCL 2022). Lua bytecode → C as partial evaluation of the interpreter, with **explicitly no type-based optimizations**. That makes it a clean baseline for "what do types add?" in Lua.
- **LLVM-Lua**, **lua2c**, **Grumpy** (Python → Go), **Cannoli** (Python → Rust), **Natalie** (Ruby → C++), **QuickJS `qjsc`**, **Javy**.

---

## 3. Recurring lessons from prior work

1. **Precision is everything.** Under (I) one polymorphic use can push a location, and every location that flows into it, into the boxed representation. HPHPc's decline came from this on large code. The analyses that work well use **context sensitivity** (CPA: Starkiller, Shed Skin), **allocation-site sensitivity** for containers (Shed Skin), and **polyvariance** (Stalin). Cannon's thesis (*Localized Type Inference of Atomic Types in Python*, Cal Poly 2005) found that *local* inference alone yields little speedup, which is an argument for whole-program analysis.
2. **The closed world is the enabler.** Every (I) system above either excludes `eval` and dynamic loading or degrades across module boundaries (Mascarenhas). Making the closed world a language property rather than a compiler restriction is a legitimate design choice.
3. **Numbers are the classic trap.** JS's number type (Hopc, RATA: Logozzo & Venter, CC 2010), Python's bignums (Cython's refusal to infer `long`), and Lua 5.3's int/float split all show that "obvious" numeric types are often not obvious semantically. Pay-as-you-go needs a numeric semantics in which fixed-width ints are actually provable.
4. **Fallback granularity varies widely**: per program (reject), per module (asm.js, Pallene), per function (Hopc, Luau, Ye et al.), per basic block (BBV), per location (HPHPc, Stalin, SBCL). Finer granularity means that dynamic features cost only locally.
5. **Speculation (S) and proof (I) are complementary.** Hopc and SBBV get far with guards and no proofs. (I) systems produce guard-free code where a proof succeeds. No system in the JS/Python/Lua family seems to systematically combine sound whole-program representation selection with guarded specialization for the rest.
6. **The AOT–JIT gap** is studied directly by Serrano (ICFP 2021) and Poirier, Rohou & Serrano (2025). These are the right papers to frame an evaluation against.

---

## 4. Foundations

**Soft typing.** This is the theoretical home of "accept everything, check only where needed".
- R. Cartwright, M. Fagan. *Soft Typing.* PLDI 1991.
- A. Wright, R. Cartwright. *A Practical Soft Type System for Scheme.* TOPLAS 1997.
- A. Aiken, E. Wimmers, T. K. Lakshman. *Soft Typing with Conditional Types.* POPL 1994.

**Tagging and boxing elimination.** This is the theory behind criterion 4.
- F. Henglein. *Global Tagging Optimization by Type Inference.* LFP 1992. This computes where tags can be omitted in a dynamically typed program, which is essentially criterion 4 stated formally.
- F. Henglein. *Dynamic Typing: Syntax and Proof Theory.* SCP 1994 (minimal coercion insertion).
- F. Henglein, J. Jørgensen. *Formally Optimal Boxing.* POPL 1994.
- X. Leroy. *Unboxed Objects and Polymorphic Typing.* POPL 1992. P. Thiemann, FPCA 1995.
- Set-theoretic typing of dynamic languages with explicit tagging of boxed values: *Type Inference for Functional and Imperative Dynamic Languages*, ACM, doi:10.1145/3798220 (to verify: authors and venue).

**Flow and type inference for dynamic languages.**
- O. Shivers. *Control-Flow Analysis in Scheme*, PLDI 1988; k-CFA, PhD thesis, CMU, 1991.
- O. Agesen. *The Cartesian Product Algorithm.* ECOOP 1995.
- J. Palsberg, M. Schwartzbach. *Object-Oriented Type Inference.* OOPSLA 1991. J. Plevyak, A. Chien, OOPSLA 1994.
- A. Wright, S. Jagannathan. *Polymorphic Splitting.* TOPLAS 1998.
- J. Aycock. *Aggressive Type Inference.* IPC 2000.
- S. H. Jensen, A. Møller, P. Thiemann. *Type Analysis for JavaScript* (TAJS). SAS 2009.
- Typed Lua (Maidl, Mascarenhas, Ierusalimschy, DLS 2014) and Teal: type checkers rather than compilers, but they catalogue which Lua idioms are hard to type.

**Function and closure representation** (direct calls instead of dynamic dispatch for first-class functions).
- M. Wand, P. Steckler. *Selective and Lightweight Closure Conversion.* POPL 1994.
- H. Cejtin, S. Jagannathan, S. Weeks. *Flow-Directed Closure Conversion for Typed Languages.* ESOP 2000 (MLton).
- J. M. Siskind. *Flow-Directed Lightweight Closure Conversion.* NEC TR, 1999 (Stalin).

**Other dynamically typed languages with the same AOT story**: MATLAB (FALCON: De Rose & Padua, TOPLAS 1999; McLab / Mc2For; MaJIC: Almási & Padua, PLDI 2002, a JIT plus speculative AOT).

---

## 5. Positioning summary

| | Accepts the full language (closed world OK) | Requires a static subset |
|---|---|---|
| **Fast path from inference / speculation** (criterion 4) | Hopc, HPHPc, phc, PeachPie, Starkiller, Ye et al., Mascarenhas Lua→CLR, Luau native, Aigner & Marr — *(Lisp: Stalin, Bigloo, SBCL, CHICKEN, SBBV)* | Shed Skin, RPython, Codon, Pythran, SJS, Spinel, Crystal, KPHP, Nelua |
| **Fast path from annotations** | Static Hermes, mypyc, Cython, Sorbet Compiler, Static Python, Ravi, Wasmnizer-ts, Porffor (unchecked) | Pallene, Mojo, AssemblyScript, Static TypeScript, LPython, Pyccel |
| **No fast path** | Nuitka, LuaAOT, LLVM-Lua, Natalie, Grumpy, qjsc | — |
| **Fast path via JIT** (not AOT) | Julia, PyPy, LuaJIT, V8, HHVM | Numba, `juliac --trim` (AOT) |

The top-left cell is the niche, and it is thin. For each language family it holds:

- **JS:** essentially only **Hopc** (speculative, research). Static Hermes reaches criterion 4 only through annotations.
- **Python:** **Starkiller** (2004, unreleased) and **Ye et al.** (2023, research). Everything production-grade needs annotations (mypyc, Cython) or is unspecialized (Nuitka).
- **Lua:** **Mascarenhas' Lua→CLR** (2005–2009, research) and **Luau native codegen** (local speculation, industrial). The Lua-to-C compilers are either unspecialized (LuaAOT) or require typed subsets (Pallene, Nelua).
- **PHP:** **HPHPc** was the one large industrial attempt, and it was abandoned for a JIT.
- **Ruby:** nothing fits exactly. Sorbet Compiler needs annotations, and Spinel rejects.

No system in the JS/Python/Lua family combines **sound whole-program inference, per-location representation selection, a guarded fallback for the rest, and a language designed so that the closed world is a given**. The Lisp systems (Stalin, Bigloo, SBCL) and Henglein's tagging optimization show that the combination is technically sound. HPHPc shows the main risk: insufficient precision on real code.

---

## Online sources consulted

- Hopc, ICFP 2021: https://icfp21.sigplan.org/details/icfp-2021-papers/9/Of-JavaScript-AOT-Compilation-Performance ; PDF: https://www.cs.tufts.edu/~nr/cs257/archive/manuel-serrano/aot-js.pdf
- *An Attempt to Catch Up with JIT Compilers*: https://arxiv.org/abs/2502.20547
- Static Basic Block Versioning: https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ECOOP.2024.28
- Static Hermes: https://raw.githubusercontent.com/meta/hermes/static_h/README.md ; jscomp: https://github.com/tmikov/jscomp
- Porffor: https://github.com/CanadaHonk/porffor ; https://goose.icu/porffor-types
- Luau native codegen: https://create.roblox.com/docs/luau/native-code-gen
- Mascarenhas, JUCS 2005: https://www.jucs.org/jucs_11_7/running_lua_scripts_on/jucs_11_7_1275_1290_mascarenhas.pdf ; PhD thesis (PUC-Rio, 2009): https://www.maxwell.vrac.puc-rio.br/29074/29074_1.PDF
- LuaAOT: https://www.inf.puc-rio.br/~roberto/docs/paper-aot-preprint.pdf ; https://github.com/hugomg/lua-aot-5.4
- Ravi compiler: https://lua-users.org/lists/lua-l/2020-12/msg00004.html ; https://www.lua.org/wshop22/Mujamdar.pdf
- Ye et al., OOPSLA 2023: https://dl.acm.org/doi/10.1145/3622825
- Aigner & Marr, ICOOOLPS 2026: https://stefan-marr.de/downloads/icooolps26-aigner-marr-towards-ahead-of-time-meta-compilation-of-dynamic-languages-with-an-extensible-type-analysis.pdf
- SJS: https://arxiv.org/abs/1608.07261
- Spinel: https://github.com/matz/spinel ; Natalie: https://github.com/natalie-lang/natalie
- Sorbet Compiler: https://sorbet.org/blog/2021/07/30/open-sourcing-sorbet-compiler
- KPHP: https://vkcom.github.io/kphp/kphp-language/static-type-system/type-inferring.html
- Set-theoretic inference for dynamic languages: https://dl.acm.org/doi/pdf/10.1145/3798220

**Verify before citing.** Many bibliographic details come from memory and were not re-checked online. In particular, check the exact title of Mascarenhas' PhD thesis, the author list for HPHPc, the venue and year of Gualandi's LuaAOT paper, Starkiller, Cannon, Aycock, Siskind's TR, Phalanger's authors, and the authors and venue of doi:10.1145/3798220. Claims about HPHPc's reasons for abandonment are paraphrased from Ottoni (PLDI 2018) and public talks.
