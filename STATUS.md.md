# 現状分析

**最終更新**: 2026-01-21 (Base exports alignment - Issue #1322)

> - 実装済みの機能は [DONE.md](./DONE.md) を参照してください。
> - 未実装の機能は [UNIMPLEMENTED.md](./UNIMPLEMENTED.md) を参照してください。

---

## 設計方針

### Pure Julia 優先

**Rust 依存を最小化し、可能な限り Pure Julia で実装する**

- 新規配列操作の約 80% は Pure Julia で実装可能
- Rust は最小限のプリミティブ (zeros, length, push!) と HOF (map, filter) のみ
- VM コア変更なしで新機能追加が可能

---

## 最近の実装

### 2026-01-21

- **Base exports alignment (Issue #1322)**:
  - `subset_julia_vm/src/julia/base/exports.jl` を upstream `julia/base/exports.jl` に合わせて整理
  - 非互換な export を削除し、テストを `Iterators` / `Base` / `Base.MathConstants` へ明示的に切替
  - `Printf` stdlib を追加し `@printf` / `@sprintf` を提供
  - 逸脱防止テスト追加: `subset_julia_vm/tests/base_exports_consistency_tests.rs`
- **Abstract interp: Const handling強化**:
  - リテラルの `Const` を tuple/array 推論と `element_type` に反映
  - `compile::abstract_interp::engine` のテスト期待値を `Const` に合わせて更新

- **@goto/@label control flow macros (Issue #462)**:
  - `@label name` - Define a jump target for @goto
  - `@goto name` - Unconditionally jump to the specified @label
  - Supports forward and backward jumps within the same function scope
  - Cannot jump across function boundaries
  - Implementation:
    - IR: `subset_julia_vm/src/ir/core.rs` - New `Stmt::Label` and `Stmt::Goto` variants
    - Lowering: `subset_julia_vm/src/lowering/stmt/macros.rs` - Built-in compiler macros
    - Compiler: `subset_julia_vm/src/compile/mod.rs` - Label position tracking and goto patching
    - Compiler: `subset_julia_vm/src/compile/stmt.rs` - Stmt::Label and Stmt::Goto compilation
  - Tests: `tests/fixtures/control_flow/goto_label_basic.jl` - forward/backward jumps, multiple labels, nested control flow

### 2026-01-19

- **sqrt() throws DomainError for negative real arguments (PR #1278)**:
  - Fixed: `sqrt(-1)` now throws `DomainError` instead of returning `NaN`
  - Matches official Julia behavior for negative real arguments
  - Uses `self.raise()` pattern to make the error catchable by Julia's `try-catch`
  - Enables `@test_throws DomainError sqrt(-1)` to work correctly in test code
  - Implementation:
    - `subset_julia_vm/src/vm/exec/arithmetic.rs` - Main execution path with `ArithmeticResult::Continue`
    - `subset_julia_vm/src/vm/mod.rs` - Synchronous execution path
  - Tests: `integration_tests.rs` - `test_sqrt_positive`, `test_sqrt_negative_domain_error`, `test_sqrt_negative_float_domain_error`

- **isa() with primitive type identifiers (Issue #1267)**:
  - Fixed: `isa(x, Float64)`, `isa(x, Int64)` and similar type checks now work correctly
  - Previously, using bare type identifiers like `Float64` in isa() was believed to cause struct_ops errors
  - Investigation revealed the issue was already working in the VM, but workaround code remained in io.jl
  - Updated `_write_with_context()` in `io.jl` to use natural Julia `isa(x, Float64)` instead of string-based type checking
  - Tests: `tests/fixtures/io/isa_primitive_types.jl` - comprehensive tests for isa with all primitive types

- **BigFloat precision control functions (Issue #345)**:
  - `precision(::Type{BigFloat})` - Get default precision for new BigFloats (default: 256 bits)
  - `precision(x::BigFloat)` - Get precision of a specific BigFloat value
  - `setprecision(BigFloat, n)` - Set default precision for new BigFloats
  - `setprecision(n)` - Convenience form (same as setprecision(BigFloat, n))
  - `rounding(::Type{BigFloat})` - Get current rounding mode (returns RoundingMode struct)
  - `setrounding(::Type{BigFloat}, mode)` - Set rounding mode (RoundNearest, RoundToZero, RoundUp, RoundDown, RoundFromZero)
  - Implementation:
    - Builtins: `subset_julia_vm/src/builtins.rs` - 5 new builtin IDs
    - VM: `subset_julia_vm/src/vm/value/mod.rs` - Global precision/rounding state with AtomicUsize/AtomicU8
    - Compiler: `subset_julia_vm/src/compile/expr/builtin_types.rs` - Builtin dispatch
    - Pure Julia: `subset_julia_vm/src/julia/base/bigint.jl` - Wrapper functions
    - Bug fix: `subset_julia_vm/src/compile/type_helpers.rs:187` - Fixed BigFloat→ValueType::BigFloat mapping
  - Tests: `tests/fixtures/bigfloat/precision_basic.jl`, `setprecision.jl`, `rounding.jl`

- **@kwdef fixture tests (Issue #450)**:
  - Added comprehensive fixture tests for the `@kwdef` macro
  - Tests: `kwdef/basic.jl` - Default values for all fields
  - Tests: `kwdef/required.jl` - Required fields (no default)
  - Tests: `kwdef/mutable.jl` - Mutable struct support
  - Updated UNIMPLEMENTED.md to reflect current implementation status
    - `macroexpand`, `macroexpand!`, `parse` moved to implemented section
    - Only `@macroexpand1` remains unimplemented in metaprogramming section

- **IOContext support for sprint (Issue #334)**:
  - `sprint(f, args...; context=:compact => true)` now respects IOContext properties
  - `:compact => true` reduces decimal places for floats (rounds to 4 digits)
  - When context kwarg is provided, the compiler routes to `sprint_context(f, args, context)`
  - The `sprint_context` function creates an IOContext wrapper and formats output accordingly
  - Implementation:
    - Compiler: `subset_julia_vm/src/compile/expr/call.rs` - detect context kwarg and route to sprint_context
    - Pure Julia: `subset_julia_vm/src/julia/base/io.jl` - sprint_context and _write_with_context functions
  - Tests: `iocontext/test_sprint_context.jl`

- **Literal syntax improvements (Issue #461)**:
  - `v"1.2.3"` - Version string literals now create `VersionNumber` structs
    - Parses major.minor.patch from string
    - Supports partial versions: `v"1.2"` (patch=0), `v"1"` (minor=0, patch=0)
  - `b"data"` - Byte string literals now create `Vector{Int64}` arrays
    - Each character converted to its ASCII byte value
    - Example: `b"hello"` -> `[104, 101, 108, 108, 111]`
  - Implementation: `subset_julia_vm/src/lowering/expr/mod.rs`
  - Tests: `literals/test_version_literal.jl`, `literals/test_byte_string_literal.jl`
  - Note: `r"pattern"` (regex) and `raw"..."` already implemented

- **findmax!/findmin! in-place functions (Issue #434)**:
  - `findmax!(rval, rind, arr)` - Find maximum and store in pre-allocated arrays
  - `findmin!(rval, rind, arr)` - Find minimum and store in pre-allocated arrays
  - Returns tuple of (rval, rind) after storing results
  - Simplified implementation for 1D arrays (stores result in first element)
  - Based on Julia's `base/reducedim.jl` interface
  - Implementation: `subset_julia_vm/src/julia/base/reduce.jl`
  - Tests: `reduce/test_findmax_bang.jl`, `reduce/test_findmin_bang.jl`

- **IOContext improvements (Issue #403)**:
  - Improved `iocontext()` function to properly handle properties
  - Properties stored as Array of Tuples (key => value pairs)
  - `ioget(ctx, key, default)` - Retrieve property value
  - `iohaskey(ctx, key)` - Check if property exists
  - `iokeys(ctx)` - Get all property keys
  - `pipe_reader(ctx)` / `pipe_writer(ctx)` - Access underlying IO
  - Note: In SubsetJuliaVM, `=>` creates Tuples (not Pairs), and the VM's
    builtin `get`/`haskey` functions are intercepted for Dict operations.
    Use `ioget`/`iohaskey` instead for IOContext property access.
  - Implementation: `subset_julia_vm/src/julia/base/io.jl`

### 2026-01-18

- **macroexpand() and macroexpand!() functions (Issue #300, #296)**:
  - `macroexpand(m::Module, x)` - Return expanded form of macro call expression
  - `macroexpand!(m::Module, x)` - Destructively expand macro call (same behavior in SubsetJuliaVM)
  - Note: In SubsetJuliaVM, macro expansion occurs at compile time during lowering.
    These functions return the expression as-is at runtime since expressions are
    already expanded. The module parameter is accepted for API compatibility but
    ignored (only Main module is supported).
  - Tests: 1 fixture test with comprehensive assertions

- **gensym Pure Julia implementation (Issue #294)**:
  - Migrated `gensym()` from Rust builtin to Pure Julia
  - `gensym()` - Generate unique symbol like `##1`
  - `gensym(tag::String)` - Generate unique symbol like `##tag#1`
  - `gensym(tag::Symbol)` - Generate unique symbol like `##tag#1`
  - Uses global array counter for state (since arrays are mutable)
  - Aligns with project principle #4: "Avoid New Rust Intrinsics Unnecessarily"
  - Implementation: `subset_julia_vm/src/julia/base/meta.jl`
  - Exports: `gensym`, `esc`, `QuoteNode` now in exports.jl

- **Filesystem manipulation functions (Issue #457)**:
  - `mkdir(path)` - Create directory (returns path)
  - `mkpath(path)` - Create directory and all parents (returns path)
  - `rm(path)` - Remove file or empty directory
  - `tempdir()` - Get system temp directory
  - `tempname()` - Generate unique temp filename
  - `touch(path)` - Create empty file or update mtime (returns path)
  - `cd(path)` / `cd()` - Change current directory (cd() goes to home)
  - `islink(path)` - Check if path is a symbolic link
  - All implemented as Rust builtins using `std::fs` and `std::env`
  - Tests: `filesystem/mkdir_rm.jl` added

- **pwd() and readdir() functions (Issue #457)**:
  - `pwd()` - Get current working directory
  - `readdir()` / `readdir(path)` - List directory contents as Vector{String}
  - Results sorted alphabetically (matching Julia behavior)
  - Rust builtins using `std::env::current_dir` and `std::fs::read_dir`
  - Tests: `filesystem/pwd_readdir.jl` added

- **@views macro (Issue #466)**:
  - `@views expression` - Transform all array slicing to views within expression
  - Converts `A[i:j]` to `view(A, i:j)` for range indices
  - Scalar indices remain as regular getindex
  - Rust lowering implementation in expr/macros.rs
  - Tests: `subarray/views_macro.jl` added

- **summary function (Issue #439)**:
  - `summary(x)` - Returns string description of a value's type
  - `summary(io, x)` - Write summary to IO stream
  - Specialized for arrays: "N-element Vector{T}" or "M×N Matrix{T}" format
  - Pure Julia implementation using typeof() and string()
  - Tests: `io/summary.jl` added

- **Basic File I/O Operations (Issue #347)**:
  - `isfile(path)` - Check if path is a regular file
  - `isdir(path)` - Check if path is a directory
  - `ispath(path)` - Check if path exists (file or directory)
  - `filesize(path)` - Get file size in bytes
  - `read(filename, String)` - Read entire file contents as String
  - `readlines(filename)` - Read all lines as Vector{String}
  - Implementation: Rust builtins using `std::fs` for file system access
  - Tests: `filesystem/file_io.jl` added

- **File Handle Operations (Issue #347)**:
  - `open(filename)` - Open file for reading, returns IO handle
  - `open(filename, mode)` - Open file with mode ("r", "w", "a", "r+", "w+", "a+")
  - `close(io)` - Close file handle
  - `isopen(io)` - Check if IO stream is open
  - `eof(io)` - Check if at end of file
  - `readline(io)` - Read single line from IO handle (strips newline)
  - Mode strings follow Julia's fopen-style:
    - "r" = read only
    - "w" = write only, create, truncate
    - "a" = write only, create, append
    - "r+" = read/write existing
    - "w+" = read/write, create, truncate
    - "a+" = read/write, create, append
  - Implementation: Rust builtins with `FileState` managing open file handles
  - Tests: `io/file_io_open_close.jl` added

- **Display Stack for multimedia.jl (Issue #376)**:
  - `AbstractDisplay` - Abstract base type for display backends
  - `TextDisplay <: AbstractDisplay` - Text-based display backend with IO stream
  - `displays` constant - Global array for display stack (API compatibility)
  - `pushdisplay(d)` - Push display backend onto stack
  - `popdisplay()` / `popdisplay(d)` - Remove display from stack
  - `display(x)` - Display value using best available backend (uses stdout)
  - `display(d, x)` - Display value on specific backend
  - `display(m::MIME, x)` - Display with specific MIME type
  - Exported: AbstractDisplay, TextDisplay, displays, pushdisplay, popdisplay, display
  - Note: Due to VM limitation with global mutable state accessed from functions,
    the display stack mechanism is provided for API compatibility but stack-based
    display selection is not yet functional. display(x) always uses stdout.
  - Tests: 3 fixture tests added

- **Regex Support (Issue #343)**:
  - `Regex` 型と `RegexMatch` 型を追加
  - `r"..."` リテラル構文のサポート
  - `match(regex, string)` - 最初のマッチを返す (RegexMatch または nothing)
  - `occursin(regex, string)` - マッチが存在するか確認 (Bool)
  - `eachmatch(regex, string)` - 全てのマッチを配列で返す
  - フラグサポート: `i` (case-insensitive), `m` (multiline), `s` (dotall), `x` (extended)
  - Rust の `regex` クレートを使用
  - フィクスチャテスト: 4件追加

- **SubArray and view function support (Issue #320)**:
  - `SubArray` struct - Lightweight view into parent arrays without copying
    - Stores parent array reference, offset, and length
    - Supports 1D Float64 arrays (Vector{Float64})
  - `view(A, indices)` function - Create SubArray from array and range
    - `view(arr, 2:4)` creates a view of elements 2, 3, 4
    - Single integer index returns element directly (no view)
  - SubArray interface methods:
    - `getindex(v, i)` - Read element from view
    - `setindex!(v, x, i)` - Write element through view (limited support)
    - `length(v)` - Number of elements in view
    - `size(v)`, `size(v, dim)` - Shape of view
    - `firstindex(v)`, `lastindex(v)` - Index bounds
    - `ndims(v)` - Number of dimensions (always 1)
    - `collect(v)` - Convert view to regular array (copy)
    - `parent(v)` - Get parent array
    - `parentindices(v)` - Get indices into parent
  - `@view` macro - Transforms `@view A[i:j]` to `view(A, i:j)` (Rust lowering implementation)
  - Tests: 4 new fixture tests for view operations
  - Known limitation: Write through views (`v[i] = x`) requires VM support for custom setindex! on structs

### 2026-01-17

- **Bytecode Binary File Support for AoT (Issue #1140)**:
  - `bytecode` モジュール - Core IR のバイナリシリアライズ/デシリアライズ
    - `.sjbc` ファイル形式 (SubsetJuliaVM Bytecode)
    - Magic bytes: "SJBC"
    - バージョン管理 (互換性チェック)
    - フラグ (debug info, spans)
    - JSON シリアライズされた Core IR
  - `sjulia --compile` - Julia ソースからバイトコードファイルへ変換
    - `sjulia --compile input.jl -o output.sjbc`
  - `aot --bytecode` - バイトコードファイルから Rust コード生成
    - `aot --bytecode program.sjbc -o output.rs`
  - `analyze.rs` 拡張 - バイトコードファイル読み込みと AoT IR 変換
    - `load_bytecode_file()` - ファイルから Program 読み込み
    - `load_bytecode_bytes()` - バイト配列から Program 読み込み
    - `bytecode_file_to_aot_ir()` - バイトコードから AoT IR への直接変換
  - テスト: 13 件のテスト追加
    - bytecode モジュールユニットテスト (5件)
    - bytecode_aot_tests 統合テスト (8件)

- **AoT: Constant Folding & Dead Code Elimination 実装 (Issue #1022)**:
  - `AotConstantFolder` - コンパイル時の定数畳み込み
    - 整数演算 (i64, i32): 加減乗除、モジュロ、ビット演算
    - 浮動小数点演算 (f64, f32): 加減乗除、累乗
    - 比較演算: <, >, <=, >=, ==, !=
    - 論理演算: &&, ||
    - 単項演算: 否定 (-), 論理NOT (!), ビットNOT (~)
    - 文字列結合: "hello" + " world" → "hello world"
    - ネストした式の再帰的畳み込み
    - ゼロ除算は畳み込まず実行時エラーを保持
  - `AotDeadCodeEliminator` - 到達不能コードの除去
    - `if true ... else ... end` → then分岐のみ保持
    - `if false ... else ... end` → else分岐のみ保持 (なければ削除)
    - `while false ... end` → 完全削除
  - `optimize_aot_program_full()` - 全最適化を推奨順序で実行
    1. 定数畳み込み (式の単純化)
    2. デッドコード除去 (到達不能コード削除)
    3. ループ最適化 (展開可能ループの検出)
    4. インライン展開 (小関数の展開)
    5. 再度の定数畳み込み・DCE (インライン後の最適化)
  - テスト: 16件の新規テスト追加
    - 定数畳み込み: i64演算、f64演算、比較、論理、単項、ネスト
    - DCE: true条件、false条件、else無しfalse条件、while false
    - 統合パイプライン: full pipeline テスト

- **AoT: Loop Optimization 実装 (Issue #1020)**:
  - `AotLoopOptimizer` - AoT IR のループ最適化パス
  - **Loop Unrolling**: 定数範囲のforループを展開
    - `for i in 1:4` → 4回の展開されたステートメント
    - ループ変数を定数値で置換
    - 設定可能な最大展開回数 (デフォルト: 8回)
    - 設定可能な最大ボディサイズ (デフォルト: 10ステートメント)
    - 空ループの完全除去 (反復回数0の場合)
  - **Loop Invariant Code Motion (LICM)**: ループ不変式の外出し
    - ループ内で値が変わらない式を検出
    - 不変な `let` ステートメントをループ外に移動
    - 純粋なビルトイン関数 (sqrt, sin, cos, length等) をサポート
    - 変更される変数の追跡と除外
  - **ネストループの最適化**: 内側から外側へ再帰的に最適化
  - テスト: 12件の新規テスト追加
    - `test_loop_unrolling_simple`, `test_loop_unrolling_with_step`
    - `test_loop_unrolling_empty_loop`, `test_loop_unrolling_too_many_iterations`
    - `test_loop_invariant_detection`, `test_licm_hoists_invariant`
    - `test_collect_modified_vars`, `test_substitute_var_in_expr`
    - `test_optimize_nested_loops`, 等

### 2026-01-15

- **Type Inference Engine v2 - Full Integration**:
  - ✅ Integrated `infer_function_return_type_v2()` into main compiler pipeline
  - ✅ New lattice-based type system with `LatticeType` (Bottom, Concrete, Union, Conditional, Top)
  - ✅ Abstract interpretation engine with fixed-point iteration
  - ✅ Transfer functions for built-in operations (arithmetic, arrays, strings, collections)
  - ✅ Bridge module for `ValueType` ↔ `LatticeType` conversion
  - ✅ Range, Dict, Set type support for loop variable inference
  - ✅ Conditional type narrowing (isa checks, === nothing)
  - ✅ Union type inference from conditional branches
  - ✅ Comprehensive fixture tests in `type_inference/` directory:
    - Loop variable type inference (arrays, tuples, ranges, dicts, sets)
    - Conditional narrowing (isa, === nothing)
    - Union type inference
    - Array element type inference
  - ✅ User-facing documentation (`TYPE_INFERENCE_COMPLETE.md`)
  - All existing tests continue to pass

### 2026-01-14

- **LinearAlgebra: eigen 実装**:
  - `eigen(A)` - 実固有値を持つ対角化可能な正方行列の固有値・固有ベクトルを返す
  - 返却値は `values` と `vectors` を持つ NamedTuple
  - 非正方行列や複素固有値の場合は `TypeError`
  - テスト: `linalg_eigen_basic` 追加

- **Base.inv fallback と LinearAlgebra inv の接続**:
  - `Base.inv(x::Number)` を `one(x) / x` で追加
  - `LinearAlgebra.inv(A::AbstractMatrix)` が `Base.LinearAlgebra.inv` を使用

- **Rational と Float64 の混合乗算**:
  - `*(Rational, Float64)` / `*(Float64, Rational)` を追加

- **Base.LinearAlgebra.inv のビルトイン接続**:
  - `Base.LinearAlgebra.inv` を `BuiltinId::Inv` にルーティング

- **Base.inv のモジュール呼び出し対応**:
  - `Base.inv(...)` を通常の `inv` ディスパッチにフォワード

- **Base.LinearAlgebra 関数のビルトイン接続**:
  - `svd/qr/eigen/eigvals/cholesky/rank/cond/lu/det` を `BuiltinId` にルーティング

- **Base.LinearAlgebra ModuleCall の型推論**:
  - `svd/qr/eigen/eigvals/cholesky/rank/cond/lu/det/inv` を返り値型で推論

- **NamedTuple のフィールドアクセス**:
  - `GetFieldByName` が NamedTuple も受け付けるように拡張

- **NamedTuple のインデックスアクセス**:
  - `IndexLoad` が NamedTuple を 1-based で処理

- **fma and muladd 実装 (Issue #489)**:
  - `fma(x, y, z)` - fused multiply-add: `x*y+z`
  - `muladd(x, y, z)` - multiply-add: `x*y+z`
  - Int64, Float64 など任意の数値型に対応
  - 現在は単純な実装（ハードウェアFMAは未使用）
  - Pure Julia 実装（`math.jl`）
  - テスト: `math_fma_muladd` 追加

- **MathConstants module 実装 (Issue #761)**:
  - `Base.MathConstants` モジュール - 数学定数へのアクセス
  - 全定数をエクスポート: `π`, `pi`, `ℯ`, `e`, `γ`, `eulergamma`, `φ`, `golden`, `catalan`
  - `Base.MathConstants.π` のようなモジュールアクセスをサポート
  - トップレベル定数も利用可能: `π`, `ℯ`, `γ`, `φ`, `catalan`
  - テスト: `math_mathconstants_basic`, `_module` 追加

- **peel function 実装 (Issue #759)**:
  - `peel(itr)` - イテレータを最初の要素と残りに分割
  - 非空のイテレータ: `peel([1,2,3])` → `(1, Rest([1,2,3], state))`
  - 空のイテレータ: `peel([])` は Issue #777 の影響で正しく動作しない
  - `Rest` イテレータ型と組み合わせて使用
  - Pure Julia 実装（`iteration.jl`）
  - テスト: `iteration_peel_basic`, `_empty` 追加

- **OneTo type and oneto function 実装 (Issue #490)**:
  - `OneTo(n)` - 1:n を表す AbstractUnitRange
  - `oneto(n)` - OneTo(n) のコンビニエンスコンストラクタ
  - lower limit が 1 であることが型システムで保証される
  - 配列インデックスに使用される標準的な型
  - Pure Julia 実装（`range.jl`）
  - テスト: `iteration_oneto_basic`, `_empty`, `_function` 追加

### 2026-01-13

- **Logging macros 実装 (Issue #339)**:
  - `@debug`, `@info`, `@warn`, `@error` - ロギングマクロ
  - Julia 標準のロギング出力フォーマット（┌ / │ / └）
  - 簡易版: メッセージのみ対応（key=value 引数は未サポート）
  - 文字列補間でコンテキスト情報を含める: `@info "Value: $x"`
  - Pure Julia 実装（`macros.jl`）
  - テスト: `logging_info_basic`, `_info_kwargs`, `_warn_basic`, `_debug_basic`, `_error_basic` 追加

- **Array popat! 実装 (Issue #436)**:
  - `popat!(a, i)` - 指定位置の要素を削除して返す
  - `popat!(a, i, default)` - 範囲外の場合はデフォルト値を返す
  - 既存の `deleteat!` builtin を利用
  - Pure Julia 実装（`array.jl`）
  - テスト: `array_popat_basic`, `_with_default` 追加

- **Tuple first/last 実装 (Issue #496)**:
  - `first(t::Tuple)` - タプルの最初の要素を返す
  - `last(t::Tuple)` - タプルの最後の要素を返す
  - 空タプルの場合は `ArgumentError` をスロー
  - Pure Julia 実装（`tuple.jl`）
  - テスト: `tuple_first_basic`, `_single`, `tuple_last_basic`, `_single` 追加

- **Tuple front 実装 (Issue #496)**:
  - `front(t::Tuple)` - タプルの最後の要素を除いた全要素を返す
  - Julia 互換: `front((1,2,3))` → `(1,2)` (配列ではなくタプルを返す)
  - 0〜8 要素のタプルに対応（9要素以上は配列にフォールバック）
  - Pure Julia 実装（`tuple.jl`）
  - テスト: `tuple_front_basic`, `_single` 追加

- **Tuple tail/safe_tail 実装 (Issue #490)**:
  - `tail(t::Tuple)` - タプルの最初の要素を除いた全要素を返す
  - `safe_tail(t::Tuple)` - 空タプルでも例外を投げない版
  - Julia 互換: `tail((1,2,3))` → `(2,3)` (配列ではなくタプルを返す)
  - front の逆操作: front は末尾を除く、tail は先頭を除く
  - 0〜8 要素のタプルに対応（9要素以上は配列にフォールバック）
  - Pure Julia 実装（`tuple.jl`）
  - テスト: `tuple_tail_basic`, `_single`, `safe_tail` 追加

- **Tuple reverse 実装 (Issue #496)**:
  - `reverse(t::Tuple)` - タプルの要素を逆順に並べ替え
  - Julia 互換: `reverse((1,2,3))` → `(3,2,1)` (配列ではなくタプルを返す)
  - 0〜8 要素のタプルに対応（9要素以上は配列にフォールバック）
  - Pure Julia 実装（`tuple.jl`）
  - テスト: `tuple_reverse_basic`, `_empty`, `_single` 追加

- **Iterator wrapper types: Count (countfrom) 実装 (Issue #530)**:
  - `countfrom()` - 1 から始まるカウンタ（デフォルト step=1）
  - `countfrom(start)` - 指定した開始値からカウント
  - `countfrom(start, step)` - 開始値と増分を指定してカウント
  - 無限イテレータ: `take()` や `break` と組み合わせて使用
  - Pure Julia 実装（`iteration.jl`）
  - テスト: `iterators_countfrom_basic`, `_with_start`, `_with_step` 追加

### 2026-01-12

- **LinearAlgebra: Kronecker product 実装 (Issue #349)**:
  - `kron(A, B)` - 2つの行列またはベクトルのクロネッカー積を計算
  - ベクトル × ベクトル: `kron([1, 2], [3, 4])` → `[3.0, 4.0, 6.0, 8.0]`
  - 行列 × 行列: `kron([1 2; 3 4], [1 0; 0 1])` → 4×4 行列
  - 行列 × ベクトル、ベクトル × 行列もサポート
  - Pure Julia 実装（`LinearAlgebra.jl`）
  - 関連 Issue: #586 (faer ライブラリ調査), #587 (ndims 未実装)
  - テスト: `linalg_kron_basic` 追加

### 2026-01-11

- **Base 未実装型/例外の Issue 分割 (Issue #498)**:
  - P0 例外型: [#534](https://github.com/AtelierArith/ailujsoi/issues/534)〜[#553](https://github.com/AtelierArith/ailujsoi/issues/553)
  - P1 具象型: [#527](https://github.com/AtelierArith/ailujsoi/issues/527), [#528](https://github.com/AtelierArith/ailujsoi/issues/528), [#529](https://github.com/AtelierArith/ailujsoi/issues/529), [#530](https://github.com/AtelierArith/ailujsoi/issues/530), [#531](https://github.com/AtelierArith/ailujsoi/issues/531), [#532](https://github.com/AtelierArith/ailujsoi/issues/532), [#533](https://github.com/AtelierArith/ailujsoi/issues/533)

- **sprint(f, args...) with user-defined functions (Issue #379)**:
  - `sprint(f, args...)` でユーザー定義関数 `f(io, args...)` を呼び出し、IOBuffer の内容を文字列として返す
  - 新しい VM 命令: `SprintFunc(usize, usize)` - (func_index, arg_count)
  - 新しい VM 状態: `SprintState` - IOBuffer とフレーム深度を追跡
  - `start_sprint_call` - 関数呼び出しを開始し IOBuffer を第一引数にバインド
  - `handle_sprint_return` - 関数リターン時に IOBuffer から文字列を抽出
  - HOF コンパイラ: `resolve_function_ref` でユーザー定義関数を解決
  - テスト: `io/sprint_function.jl`, `io/sprint_varargs.jl`

- **グローバル定数 VERSION, ARGS, PROGRAM_FILE, ENV 等の実装 (Issue #340)**:
  - `VERSION` - SubsetJuliaVM のバージョン（VersionNumber 構造体、Pure Julia 実装）
  - `ARGS` - 空の文字列配列（コマンドライン引数、現時点では常に空）
  - `PROGRAM_FILE` - 空文字列（実行中スクリプトのパス、組み込みモードでは空）
  - `ENV` - 環境変数辞書（Dict{String,String}、実行時にOSから取得）
  - `LOAD_PATH` - モジュールロードパス（空の文字列配列）
  - `DEPOT_PATH` - パッケージデポパス（空の文字列配列）
  - コンパイル時に定数として解決（`pi`, `Inf` 等と同様）
  - テスト: `reflection/version_constant.jl`, `reflection/args_constant.jl`, `reflection/program_file_constant.jl`, `reflection/env_constant.jl`

- **isperm/invperm/permute!/invpermute! 順列関数の実装 (Issue #353)**:
  - `isperm(v)` - 配列が有効な順列かどうかをチェック
  - `invperm(v)` - 逆順列を計算
  - `permute!(v, p)` - 配列を順列に従って並べ替え（破壊的）
  - `invpermute!(v, p)` - 配列を逆順列に従って並べ替え（破壊的）
  - Pure Julia で実装（`combinatorics.jl`）
  - テスト: `combinatorics/isperm.jl`, `combinatorics/invperm.jl`, `combinatorics/permute.jl`, `combinatorics/invpermute.jl`

- **コレクション操作関数の追加 (Issue #351)**:
  - `mapfoldl(f, op, arr [, init])` - 要素に f を適用し、左畳み込み (mapreduce のエイリアス)
  - `mapfoldr(f, op, arr [, init])` - 要素に f を適用し、右畳み込み
  - `map!(f, dest, src)` - インプレース map 操作
  - `filter!(f, arr)` - インプレース filter 操作
  - 新しい VM 命令: `MapFoldrFunc`, `MapFoldrFuncWithInit`, `MapFuncInPlace`, `FilterFuncInPlace`
  - 新しい HofOpKind: `MapFoldr`, `MapInPlace`, `FilterInPlace`
  - テスト: `hof/test_mapfoldl.jl`, `hof/test_mapfoldr.jl`, `hof/test_map_inplace.jl`, `hof/test_filter_inplace.jl`

- **連鎖比較演算子の修正 (Issue #368)**:
  - `1 <= 0 <= 5` が `true` を返すバグを修正
  - Julia では `a < b < c` は `(a < b) && (b < c)` に展開される
  - Lowering 段階で連鎖比較を検出し、`&&` 演算子で結合された比較に展開
  - 対応演算子: `<`, `>`, `<=`, `>=`, `==`, `!=`, `===`, `!==`
  - 任意の長さの連鎖比較に対応（例: `1 <= 2 <= 3 <= 4`）
  - 修正箇所: `subset_julia_vm/src/lowering/expr/binary.rs`, `subset_julia_vm/src/lowering/expr/mod.rs`
  - テスト: `comparison/chained_comparison.jl`

- **dump 関数の Julia 互換出力フォーマット改善 (Issue #338)**:
  - 配列出力: `Array{Int64}((3,)) [1, 2, 3]` 形式（Julia と同一）
  - タプル出力: `Tuple{Int64, Float64, String}` 形式でネスト表示
  - Expr 出力: head, args をツリー構造で表示
  - Symbol 出力: `Symbol mySymbol` 形式
  - 各型 (Bool, Int8-Int64, UInt8-UInt64, Float32/64, String, Char, Nothing) を適切にフォーマット
  - 実装方法: Any 型パラメータでのディスパッチ制約のため、explicit `isa()` チェックを使用
  - 制約: 構造体のフィールド展開は簡略版（Issue #370）
  - テスト: `io/dump.jl`

- **catch ブロックで例外構造体フィールドにアクセス可能 (Issue #362)**:
  - `throw(DimensionMismatch("msg"))` で投げられた例外を `catch e` で捕捉し、`e.msg` でフィールドアクセス可能
  - 新しい VM 命令: `ThrowValue` (構造体を保持したまま throw), `PushExceptionValue` (例外値をスタックに push)
  - VM に `pending_exception_value` フィールドを追加し、例外構造体を保持
  - コンパイラ: `throw` で構造体の場合は `ThrowValue`、catch 変数は `Any` 型で `PushExceptionValue` を使用
  - テスト: `exceptions/test_exception_field_access.jl`

- **untyped struct field String アクセス修正 (Issue #361)**:
  - 型指定なしの struct フィールドに String を格納した場合のコンパイルエラーを修正
  - 原因: `compile_expr_as` で Str -> Any の変換ケースが欠落していた
  - 修正: `Str`, `Char`, `Tuple`, `NamedTuple`, `Dict`, `Range`, `Rng`, `Nothing`, `Missing`, `Symbol`, `Expr`, `Module` -> Any の変換ケースを追加
  - テスト: `struct/untyped_string_field.jl`

- **global compound assignment 構文サポート (Issue #357)**:
  - `global x += expr`, `global x -= expr`, `global x *= expr` 等の構文をサポート
  - Parser: `parse_var_declaration_item` で compound assignment を認識
  - Lowering: `lower_global_statement` で compound assignment を適切に処理
  - テスト: `scope/global_compound_assignment.jl`, `scope/global_compound_assignment_sub.jl`, `scope/global_compound_assignment_mul.jl`

- **baremodule 構文サポート (Issue #324)**:
  - `baremodule Name ... end` 構文を完全サポート
  - パーサー: `BaremoduleDefinition` ノードタイプの認識
  - IR: `Module` 構造体に `is_bare` フラグを追加
  - Lowering: `baremodule` を `is_bare=true` でモジュール変換
  - テスト: `module/baremodule_basic.jl`
  - 注: 現時点では `module` と同じ動作（Base は自動インポート）

- **リフレクション関数群の実装 (Issue #303)**:
  - `hasmethod(f, Tuple{T1, T2, ...})` - メソッドの存在確認
  - `methods(f)` - 関数の全メソッドを取得
  - `which(f, Tuple{T1, T2, ...})` - 特定シグネチャのメソッドを取得
  - `Method` 構造体を Julia で定義（`name`, `sig`, `nargs` フィールド）
  - 既存の `FunctionInfo` から実行時にメソッドテーブルを構築
  - テスト: `reflection/hasmethod.jl`, `reflection/which.jl`, `reflection/methods.jl`

- **for arg in ex.args イテレーション修正 (Issue #286)**:
  - `for arg in ex.args` が `type error: expected struct, got "Array"` になる問題を修正
  - `emit_iterate_call_1/2` で適切なメソッドが見つからない場合に VM 命令にフォールバック
  - 修正箇所: `subset_julia_vm/src/compile/stmt.rs`
  - テスト追加: `metaprogramming/iter_expr_args.jl`

- **Expr 型の isequal 比較修正 (Issue #287)**:
  - `isequal(ex1, ex2)` で Expr オブジェクトを構造的に比較できるよう修正
  - `Isequal` ビルトイン関数に `Value::Expr` ケースを追加
  - 修正箇所: `subset_julia_vm/src/vm/builtins_equality.rs`
  - テスト追加: `metaprogramming/expr_equality.jl`

- **関数内での文字列連結修正 (Issue #289)**:
  - 関数内で `s = s * " "` が型エラーになる問題を修正
  - 型推論で変数のデフォルト型を `I64` から `Any` に変更
  - `Mul` 演算子の型推論で文字列連結を考慮
  - 修正箇所: `src/compile/expr/infer.rs`, `src/compile/expr/mod.rs`, `src/compile/inference.rs`, `src/compile/expr/binary.rs`
  - テスト追加: `strings/string_concat_in_function.jl`

- **マクロ生成コード内での ! 演算子修正 (Issue #290)**:
  - マクロの quote ブロック内で `!(cond)` が `Unknown function: !` エラーになる問題を修正
  - `compile_call` 関数に `!` 演算子のハンドリングを追加
  - 修正箇所: `subset_julia_vm/src/compile/expr/call.rs`
  - テスト追加: `macro/not_in_macro.jl`

- **Bool == Bool 比較の修正 (Issue #292)**:
  - Bool 値同士の `==`, `!=` 比較が `MethodError` を発生させる問題を修正
  - `CallDynamicBinaryBoth` 命令に Bool 比較のハンドリングを追加
  - 修正箇所: `subset_julia_vm/src/vm/exec/call_dynamic.rs`
  - テスト追加: `comparison/bool_equality.jl`

- **REPL でブロックコメント (`#= ... =#`) を正しく処理するよう修正**:
  - `split_expressions` 関数でブロックコメントを正しく認識
  - ネストされたブロックコメントのサポート
  - ブロックコメント内のコンテンツが誤って式として認識される問題を修正
  - 修正箇所: `subset_julia_vm/src/repl.rs`
  - テスト追加: `test_split_with_block_comments`, `test_split_with_nested_block_comments`, `test_block_comment_eval`

- **Set 組み込み関数の完全実装**:
  - Set 演算: `union`, `intersect`, `setdiff`, `symdiff`
  - Set 述語: `issubset` (Arrays にも対応)
  - Set 変更操作: `push!`, `delete!` (Set 対応)
  - vm/builtins_sets.rs: Set 専用組み込み関数モジュール
  - compile/expr/builtin.rs: Set 演算のコンパイル対応
  - テスト: `collections/set_operations.jl`, `collections/set_basic.jl`, `collections/set_union_simple.jl`, `collections/set_delete_test.jl`

- **Dict/Set 内包表記サポート**:
  - Dict 内包表記: `Dict(k => v for k in iter [if cond])`
  - Set 内包表記: `Set(x for x in iter [if cond])`
  - Set 型の追加: `SetValue` 構造体、`Value::Set`, `ValueType::Set`
  - Set 命令: `NewSet`, `SetAdd`, `StoreSet`, `LoadSet`, `ReturnSet`
  - Set 操作: `union`, `intersect`, `setdiff`, `length`
  - Pair 式 (`=>`) のジェネレータ内での正しい解析
  - テスト: `collections/dict_comprehension.jl`, `collections/set_comprehension.jl`

- **キーワード引数スラープ `kwargs...` を Julia 本家準拠の `Base.Pairs` 型に変更**:
  - `function f(; kwargs...)` でキーワード引数を可変長で受け取り可能
  - `kwargs` は `Base.Pairs` 型として Julia 本家と同じ挙動を実現
  - `kwargs[:a]` のシンボルインデックスでアクセス（Julia 本家と同じ）
  - `length(kwargs)` で受け取ったキーワード引数の数を取得可能
  - 名前付きキーワード引数との組み合わせ: `function h(; x=0, kwargs...)`
  - 位置引数との組み合わせ: `function p(x, y; kwargs...)`
  - 修正箇所: `vm/exec/call.rs` で `NamedTuple` から `Pairs` に変更、関連する型システム全体を更新
  - テスト: `kwargs_splat/collecting_kwargs.jl`, `kwargs_splat/mixed_with_named.jl`, `kwargs_splat/with_positional.jl`, `kwargs_splat/symbol_index.jl`

### 2026-01-10

- **タプルブロードキャスト完全サポート（型推論付き）**:
  - 二項タプルブロードキャスト: `(1, 2, 3) .+ (4, 5, 6)` → `(5, 7, 9)` (Int64 保持)
  - 型昇格: `(1, 2) .+ (1.0, 2.0)` → `(2.0, 4.0)` (Float64)
  - 除算: `(4, 6) ./ (2, 3)` → `(2.0, 3.0)` (Julia と同様に Float64)
  - 配列とタプルの混合: `[1, 2, 3] .+ (1, 2, 3)` → `[2.0, 4.0, 6.0]` (配列を返す)
  - シングルトンブロードキャスト: `(1,) .+ (1, 2, 3)` → `(2, 3, 4)` (Int64 保持)
  - 実装:
    - `get_broadcast_binop_i64` で Int64 用演算子を追加
    - `tuple_binary_broadcast` で型に基づいて結果型を決定
    - `value_to_broadcastable` でタプルを配列に変換（配列混合時）
  - テスト: `broadcast/array_tuple_broadcast.jl`, `broadcast/tuple_type_preserve.jl`

- **論理インデックス (Logical Indexing)**:
  - `arr[arr .> 0]` - Bool 配列によるインデックス
  - `arr[[true, false, true]]` - 直接 Bool リテラル配列でのインデックス
  - 実装:
    - compile フェーズ: 配列インデックスを `IndexSlice` 命令としてコンパイル
    - VM: `IndexSlice` で Bool 配列を検出し、true の位置を抽出
    - 型推論: ブロードキャスト演算 (`.>`, `.<` 等) の結果を `Array` 型として推論
  - テスト: `arrays/logical_indexing.jl`

- **配列インデックスの `begin`/`end` キーワード**:
  - `arr[end]` → `arr[lastindex(arr)]` に変換
  - `arr[begin]` → `arr[firstindex(arr)]` に変換
  - 式内での使用もサポート: `arr[end-1]`, `arr[begin+1:end-1]`
  - 実装: lowering フェーズで識別子を関数呼び出しに変換
  - テスト: REPL で動作確認済み

- **@kwdef マクロの実装**:
  - 構造体にキーワード引数コンストラクタを自動生成するマクロ
  - `@kwdef struct Point; x::Float64 = 0.0; y::Float64 = 0.0; end`
  - `Point()`, `Point(x=1.0)`, `Point(y=2.0)` などの呼び出しが可能
  - mutable struct もサポート
  - 必須フィールド (デフォルト値なし) をサポート - 未提供時は `UndefKeywordError` を発生
  - 実装方法: Rust lowering (Julia 公式実装は複雑な AST 操作が必要なため)
  - パーサー修正: マクロ引数として struct 定義を受け入れるよう拡張
  - テスト: `kwdef/basic.jl`, `kwdef/mutable.jl`, `kwdef/required.jl`

- **Unicode 同値演算子 (`≡`) のサポート**:
  - `≡` を `===` (オブジェクト同値) の Unicode エイリアスとして実装
  - `1 ≡ 1` → `true`, `1 ≡ 2` → `false`
  - 既存の `≢` (`!==`) と一緒に使用可能
  - lowering/expr/binary.rs に `BinaryOp::Egal` へのマッピングを追加
  - テスト: `operators/unicode_identity.jl` 追加

- **Stdlib マクロ展開基盤の確認** ✅:
  - **調査結果**: 既に完全に実装済み
  - **実装アーキテクチャ**:
    - `stdlib_loader.rs`: `STDLIB_MACROS` グローバルレジストリ
    - `ensure_stdlib_macros_loaded()`: lowering 時に stdlib マクロを早期ロード
    - 三層マクロ検索: user macros → Base macros → stdlib macros
  - **Test モジュールの Pure Julia 実装**:
    - `Test.jl` で `@test`/`@testset` マクロを Pure Julia で定義
    - `using Test` 後にマクロが利用可能
    - VM builtins: `_test_record!`, `_testset_begin!`, `_testset_end!`
  - **動作フロー**:
    ```
    using Test → ensure_stdlib_macros_loaded("Test")
              → load_stdlib_module("Test") → Test.jl パース
              → STDLIB_MACROS に登録 ("Test::test", "Test::testset")
              → @test 呼び出し時に展開
    ```
  - テスト: `macro/test_macro_basic.jl` ✅

- **大きな整数リテラル (Int128/BigInt) のサポート**:
  - Int64 の範囲 (`i64::MAX = 9223372036854775807`) を超える整数リテラルを自動的に Int128 として解析
  - Int128 の範囲 (`i128::MAX = 170141183460469231731687303715884105727`) を超える整数リテラルを BigInt として解析
  - IR に `Literal::Int128(i128)` と `Literal::BigInt(String)` variant を追加
  - VM に `Instr::PushI128(i128)` と `Instr::PushBigInt(String)` 命令を追加
  - Int128/BigInt と Int64 間の比較演算をサポート (BigInt intrinsics を使用)
  - `typeof()` で正しい型が返される
  - テスト: `literals/large_int.jl` 追加

- **Meta.isidentifier/isoperator family の実装**:
  - `Meta.isidentifier(s)` - 文字列/シンボルが有効な識別子かチェック
  - `Meta.isoperator(s)` - シンボルが演算子として使用可能かチェック
  - `Meta.isunaryoperator(s)` - シンボルが単項演算子かチェック
  - `Meta.isbinaryoperator(s)` - シンボルが二項演算子かチェック
  - `Meta.ispostfixoperator(s)` - シンボルが後置演算子かチェック
  - Rust builtins として実装 (高速化)
  - Julia キーワードリスト、演算子テーブルを内蔵
  - Unicode 識別子サポート (ギリシャ文字など)
  - テスト: `metaprogramming/meta_isidentifier`, `metaprogramming/meta_isoperator` 追加

- **GlobalRef コンストラクタおよびフィールドアクセスの実装** (Issue #470):
  - `GlobalRef(mod, name)` - モジュールとシンボル名でグローバル参照を作成
  - `.mod` フィールドアクセス - Module を返す
  - `.name` フィールドアクセス - Symbol を返す
  - BuiltinOp::GlobalRefNew を追加
  - テスト: `metaprogramming/globalref`, `metaprogramming/globalref_callable` 追加

- **数値リテラルの完全サポート**:
  - 16進数整数リテラル: `0xff`, `0xFF`, `0x1a2b`, `0xff_ff` (アンダースコア区切り対応)
  - 2進数整数リテラル: `0b1010`, `0b1111_0000` (アンダースコア区切り対応)
  - 8進数整数リテラル: `0o17`, `0o777`, `0o7_77` (アンダースコア区切り対応)
  - Float32 リテラル: `1.0f0`, `1f0`, `1.5f-1`, `1f2` (f/F サフィックス)
  - 16進数浮動小数点リテラル: `0x1p0`, `0x1.8p3` (p/P 2のべき乗指数)
  - `parse_int()` を修正して 0x/0b/0o プレフィックスを処理
  - `parse_float()` を修正して Float32 と hex float を処理
  - IR に `Literal::Float32(f32)` variant を追加
  - VM に `Instr::PushF32(f32)` 命令を追加
  - テスト: `literals/hex_int`, `literals/binary_int`, `literals/octal_int`, `literals/hex_float` 追加
  - 注: Julia は `0B` と `0O` (大文字プレフィックス) をサポートしていないため、小文字のみ対応

- **`@assert` と `@show` の Pure Julia 化**:
  - Rust ローリングハンドラを削除し、Pure Julia マクロを使用
  - `@assert ex` - 条件が false の場合 AssertionError を発生
  - `@assert ex msg` - カスタムメッセージ付き assert
  - `@show ex` - 式と値を表示し、値を返す
  - `_do_assert` / `_do_show` ヘルパー関数を使用
  - テスト: `macro/assert_pure_julia`, `macro/show_pure_julia` 追加

- **`LineNumberNode` コンストラクタおよびフィールドアクセスの実装**:
  - `LineNumberNode(line)` - 行番号のみで作成 (file = nothing)
  - `LineNumberNode(line, file)` - 行番号とファイル名で作成
  - `.line` フィールドアクセス - Int64 を返す
  - `.file` フィールドアクセス - Symbol または nothing を返す
  - BuiltinOp::LineNumberNodeNew を追加
  - Instr::GetLineNumberNodeField を追加
  - テスト: `metaprogramming/linenumbernode_fields` 追加

- **Test モジュールの検証とテスト追加**:
  - `@test expr` - 式が true か検証 ✅
  - `@testset "name" begin ... end` - テストグループ化 ✅
  - `@test_throws ExceptionType expr` - 例外検査 ✅
  - テスト: `macro/test_macro_basic.jl` 追加

- **`dump` 関数の改善**:
  - 汎用構造体サポート: `getfield` と `isdefined` を使用したフィールドイントロスペクション
  - `LineNumberNode` ハンドラ追加: ファイル:行情報を表示
  - `QuoteNode` ハンドラ追加: ラップされた値を表示
  - 大きな配列の出力制限: 10要素超の場合は最初5と最後4のみ表示
  - テスト: `metaprogramming/dump_struct` 追加

- **`getfield` / `isdefined` 組み込み関数の実装**:
  - `getfield(x, idx)` - 1-based インデックスで構造体フィールドを取得
  - `isdefined(x, idx)` - フィールドが定義されているか確認
  - サポート型: Struct, Tuple, NamedTuple, Expr, QuoteNode
  - テスト: `metaprogramming/dump_struct`, `metaprogramming/quotenode_field` 追加

- **`eval(Module, expr)` モジュールスコープの実装**:
  - 2引数形式 `eval(Module, expr)` をサポート
  - `ModuleValue` に `namespace_id` フィールド追加
  - `ModuleNamespace` 構造体でモジュールシンボルテーブルを管理
  - モジュールスコープでのシンボル解決を実装

- **`@macroexpand` / `@macroexpand1` マクロの実装**:
  - `@macroexpand @macro(args)` - マクロを展開し、展開結果を Expr として返す
  - `@macroexpand1 @macro(args)` - マクロを1レベルだけ展開し、Expr として返す
  - 展開されたコードを実行せず、Expr オブジェクトとして返す
  - IR Expr から Expr constructor への変換関数 `ir_expr_to_constructor` を追加
  - テスト: `metaprogramming/macroexpand` 追加

- **`@gensym` マクロの実装**:
  - `@gensym x y z` - 複数のユニークシンボルを一度に生成
  - 各シンボル名に対して `name = gensym("name")` の代入を生成
  - Rust lowering で特別処理 (`lowering/stmt/macros.rs`)
  - テスト: `metaprogramming/gensym_macro` 追加

- **`QuoteNode` コンストラクタとフィールドアクセスの実装**:
  - `QuoteNode(value)` - 値を評価から保護するラッパー
  - `qn.value` フィールドアクセス - ラップされた値を取得
  - `BuiltinOp::QuoteNodeNew` を追加
  - `Instr::GetQuoteNodeValue` VM命令を追加
  - `eval()` で QuoteNode を unwrap して値を返す
  - テスト: `metaprogramming/expr_quotenode`, `metaprogramming/dump_quotenode` 追加

- **try/finally 内での return 対応**:
  - `return` 時に pending finally ブロックを実行してから返す
  - `finally_stack` で保留中の finally ブロックを追跡
  - 戻り値を一時変数に保存し、finally 実行後に return
  - Julia の仕様に準拠した動作

- **`Expr` コンストラクタの確認**:
  - `Expr(:head, args...)` - 任意の head と args で AST ノードを構築
  - `e.head`, `e.args` フィールドアクセス動作確認
  - ネストした Expr の構築をサポート

- **位置情報マクロの実装**:
  - `@__LINE__` - 現在の行番号を返す（整数）
  - `@__FILE__` - 現在のファイル名を返す（文字列、現在は "<unknown>"）
  - `@__MODULE__` - 現在のモジュールを返す（Module 値、現在は Main）
  - テスト: `metaprogramming/location_macros` 追加

### 2026-01-07

- **型関連関数の追加**:
  - `supertype(T)` - 親型を取得（Int64 → Signed → Integer → Real → Number → Any）
  - `fieldcount(T)` - 型のフィールド数を取得
  - `hasfield(T, name)` - 型が指定フィールドを持つか確認
  - `isconcretetype(T)` - 具体型（インスタンス化可能な型）かどうか判定
  - Rust builtin 実装
  - テスト: `types_supertype`, `types_fieldcount`, `types_hasfield`, `types_isconcretetype` 追加（283テスト合格）

- **タイミングマクロ `@elapsed` / `@timed` の実装**:
  - `@elapsed expr` - 実行時間を秒で返す
  - `@timed expr` - `(result, elapsed_seconds)` タプルを返す
  - Pure Julia 実装（`macros.jl`）
  - テスト: `timing_elapsed_basic`, `timing_timed_basic` 追加（265テスト合格）

- **行列イテレータ `eachcol` / `eachrow` の実装**:
  - `eachcol(mat)` - 行列の列を順にイテレート
  - `eachrow(mat)` - 行列の行を順にイテレート
  - Pure Julia 実装（`iteration.jl`）
  - テスト: `iteration_eachcol_basic`, `iteration_eachrow_basic` 追加

- **`skipmissing` イテレータの実装**:
  - `skipmissing(itr)` - `missing` 値をスキップするイテレータラッパー
  - Pure Julia 実装（`iteration.jl`）
  - テスト: `types_missing_basic` 更新（261テスト合格）

- **関数合成演算子のネスト対応** (PR #201):
  - `a ∘ b ∘ c` の左右結合を正しく評価
  - `ComposedFunction` の再帰展開と pending スタックで外側関数を処理
  - テスト: `operators/compose_operator` 更新

- **関数合成演算子 `∘` の実装** (PR #200):
  - `f ∘ g` を `compose(f, g)` に lowering
  - ComposedFunctionValue の導入と VM 実行の実装
  - テスト: `operators/compose_operator` 追加

- **文字列検索関数 `findnext` / `findprev` の追加** (PR #198):
  - `findnext(pattern, s, i)` / `findprev(pattern, s, i)`（Char/String 対応）
  - UTF-8 対応、1-based byte index または `nothing` を返す
  - テスト: `string_findnext_findprev` 追加

- **`tryparse` の実装** (PR #197):
  - `tryparse(Int64|Int, s)` / `tryparse(Float64|Float, s)` をサポート
  - 失敗時は例外ではなく `nothing` を返す
  - テスト: `string_tryparse` 追加

- **文字列関数の拡張** (PR #196):
  - `unescape_string(s)` - エスケープシーケンスをアンエスケープ（Rust builtin）
  - `isnumeric(c)` - Unicode 数字判定（Rust builtin）
  - `isvalid(s, i)` - 文字境界の有効性チェック（Rust builtin）
  - テスト: `strings_unescape`, `strings_isnumeric`, `strings_isvalid` 追加（258テスト合格）

- **追加の文字列関数の実装** (PR #195):
  - `bytes2hex(a)` - バイト配列を16進文字列に変換（Rust builtin）
  - `hex2bytes(s)` - 16進文字列をバイト配列に変換（Rust builtin）
  - `thisind(s, i)` - バイトインデックス i を含む文字の開始位置（Rust builtin）
  - `reverseind(s, i)` - reverse(s) のインデックスを元の文字列のインデックスに変換（Rust builtin）
  - テスト: `strings_bytes2hex`, `strings_hex2bytes`, `strings_thisind_reverseind` 追加（255テスト合格）

- **文字列インデックス関数の実装** (PR #194):
  - `rsplit(s, delim)` - 文字列を後ろから分割（Rust builtin）
  - `bitstring(x)` - 値の2進数表現を文字列で返す（Int64, Float64, Bool, Char 対応）
  - `ascii(s)` - 文字列が ASCII のみか検証（非 ASCII があればエラー）
  - `nextind(s, i)` - 次の有効な文字列インデックス（UTF-8 対応）
  - `prevind(s, i)` - 前の有効な文字列インデックス（UTF-8 対応）
  - テスト: `strings_rsplit`, `strings_bitstring`, `strings_ascii`, `strings_nextind_prevind` 追加（252テスト合格）

- **文字列関数と空配列リテラルのサポート** (PR #193):
  - `lowercasefirst(s)` - 先頭文字を小文字に変換（Pure Julia）
  - `uppercasefirst(s)` - 先頭文字を大文字に変換（Pure Julia）
  - `escape_string(s)` - 特殊文字をエスケープ（Pure Julia）
  - 空配列リテラル `[]` のサポート
  - 型付き空配列 `Int64[]`, `Float64[]`, `Bool[]`, `String[]` のサポート
  - 文字列関数の型推論を修正し `==` 演算子が正しく動作
  - テスト: `strings_case_escape`, `array_empty_literal` 追加（248テスト合格）

- **Unicode 数学演算子の実装** (PR #188):
  - `√(x)` - 平方根（`sqrt` のエイリアス）
  - `∛(x)` - 立方根（`cbrt` のエイリアス）
  - `∜(x)` - 4乗根（`fourthroot` Rust builtin）
  - `≈(a, b)` - 近似等価（`isapprox` のエイリアス）
  - `≉(a, b)` - 近似非等価（`!isapprox` のエイリアス）
  - テスト: `operators_unicode_math` 追加

- **ビット操作関数の実装** (PR #189):
  - `count_ones(x)` - 1ビットの数をカウント
  - `count_zeros(x)` - 0ビットの数をカウント
  - `leading_zeros(x)` - 先頭の0ビット数
  - `trailing_ones(x)` - 末尾の1ビット数
  - `bitreverse(x)` - ビット順序を反転
  - Rust ネイティブ整数 intrinsics を使用
  - テスト: `operators_bit_operations` 追加

- **追加のビット・数学関数の実装** (PR #190):
  - ビット操作: `leading_ones`, `trailing_zeros`, `bitrotate`, `bswap`
  - 浮動小数点分解: `exponent`, `significand`, `frexp`
  - 浮動小数点検査: `issubnormal`, `maxintfloat`
  - Fused 演算: `fma`, `muladd`
  - 符号判定: `isnegative`, `ispositive` (Pure Julia)
  - テスト: `operators_math_and_bit_functions` 追加（245テスト合格）

### 2026-01-06

- **メタプログラミング機能の強化** (PR #155):
  - `Symbol(str)` 関数 - 文字列からシンボルを生成
  - `@something` マクロ - 最初の non-nothing 値を返す（マクロ版）
  - モジュール値のファーストクラスサポート - モジュールを値として扱い可能に

- **`eval()` のランタイム実装** (PR #154):
  - `eval(expr)` - Expr オブジェクトをランタイムで評価
  - `eval(mod, expr)` - 指定モジュールスコープで評価（mod は現在無視）
  - マクロ展開後のコード実行に必要な基盤機能

- **REPL のモジュール永続化と式分割評価** (PR #153):
  - モジュール定義が REPL セッション間で正しく永続化されるように
  - 複数式の評価を式ごとに分割して実行

- **モジュール内 `isa` の型名正規化** (PR #152):
  - モジュール修飾型名（例: `Main.MyType`）と非修飾型名の比較が正しく動作

- **数学定数の MathConstants モジュール移動** (PR #151):
  - `ℯ` (オイラー数) を専用の `mathconstants.jl` に移動
  - モジュール構造の整理

- **引用演算子シンボルのサポート** (PR #158):
  - `:+`, `:-`, `:*` などの引用演算子シンボルをパース可能に

- **Tier 1 Pure Julia 関数の実装** (PR #149):
  - `only(x)` - コレクションの単一要素を取得（長さが1でない場合エラー）
  - `cis(x)`, `cispi(x)` - 複素指数関数 (`cos(x) + im*sin(x)`)
  - `reim(z)` - 複素数を `(real, imag)` タプルに分解
  - `something(x, y, ...)` - 最初の non-nothing 値を返す
  - `identity(x)` - 引数をそのまま返す
  - `time()` - 現在時刻を秒で取得（`time_ns() / 1e9`）
  - `lpad(s, n)`, `rpad(s, n)` - 文字列のパディング
  - `chopprefix(s, prefix)`, `chopsuffix(s, suffix)` - プレフィックス/サフィックスの除去
  - `ℯ` 定数 - オイラー数（2.718281828...）
  - テスト: 236テスト合格

- **`nextfloat` / `prevfloat` 関数の実装**:
  - `nextfloat(x)` - IEEE 754 で x より大きい最小の浮動小数点数
  - `prevfloat(x)` - IEEE 754 で x より小さい最大の浮動小数点数
  - IEEE 754 ビット操作で実装（Rust builtin: `NextFloat`, `PrevFloat`）
  - 特殊ケース: NaN、Inf、-Inf、0 を適切に処理
  - テスト: `floatprops_nextfloat_prevfloat` 追加

- **`codeunits` 関数の実装**:
  - `codeunits(s)` - 文字列の UTF-8 バイト列を `Vector{UInt8}` として取得
  - Rust builtin: `CodeUnits`
  - 既存の `ncodeunits(s)` (バイト数) と `codeunit(s, i)` (i番目のバイト) を補完
  - テスト: `string_codeunits` 追加（218テスト合格）

- **文字列トリミング関数の Pure Julia 移行**:
  - `lstrip`, `rstrip`, `strip`, `chomp`, `chop` を Rust Builtin から Pure Julia に移行
  - **実装箇所**: `subset_julia_vm/src/julia/base/strings.jl`
  - **コンパイラ修正**:
    - `compile/inference.rs`: `infer_value_type` で文字列インデックスの型推論を追加
    - `compile/expr/builtin.rs`: `getindex` で未知型のスライスが `Any` を返すように修正（`Array` ではなく）
  - **VM 修正**:
    - `vm/exec.rs`: `MakeRangeLazy` 命令を実装、`IndexSlice` で `Value::Range` をサポート
    - `vm/specialize.rs`: `compile_index` でスライス操作時に `IndexSlice` を使用
  - テスト: 215件合格

- **LinearAlgebra stdlib モジュールの実装**:
  - `tr(A)` - 行列のトレース（対角要素の和）
  - `dot(x, y)` - ベクトルの内積（複素ベクトルでは第1引数を共役に）
  - `norm(x, p=2)` - ベクトルのノルム（L1, L2, Inf 対応）
  - `cross(x, y)` - 3Dベクトルの外積
  - 既存の stdlib パターン（Statistics, Dates 等）に従い実装
  - テスト: `linalg_tr_basic`, `linalg_dot_basic`, `linalg_norm_basic`, `linalg_cross_basic` 追加（216テスト合格）

- **LinearAlgebra: Diagonal 型のサポート (Issue #851)**:
  - `Diagonal` 型と `size/getindex/*` を Pure Julia 実装（`LinearAlgebra.jl`）
  - VM の `size/length/getindex` を構造体メソッドへディスパッチ
  - テスト: `linalg_diagonal_basic`, `linalg_diagonal_simple` 追加

- **LinearAlgebra: Matrix multiplication (`A * B`) の実装**:
  - `Base.:*(A::AbstractMatrix, B::AbstractMatrix)` を Pure Julia 実装（`LinearAlgebra.jl`）
  - テスト: `linalg_matmul_basic` 追加

- **`contains` 関数の実装**:
  - `contains(haystack, needle)` - 文字列に部分文字列が含まれるかチェック
  - `occursin` の引数順序を入れ替えたラッパー
  - Pure Julia 実装（`strings.jl`）
  - テスト: `string_contains` 追加（212テスト合格）

- **`modf` / `ldexp` テストの追加**:
  - `modf(x)` - (小数部, 整数部) を返す（既存実装）
  - `ldexp(x, n)` - `x * 2^n` を計算（既存実装）
  - テスト: `floatprops_modf_ldexp` 追加

- **`permutedims` 関数の実装**:
  - 2D 行列の転置（行と列の入れ替え）をサポート
  - `permutedims(mat)` - 行列転置
  - `permutedims(mat, (2, 1))` - 明示的な次元順序指定
  - `permutedims(mat, (1, 2))` - 恒等置換（コピー）
  - Pure Julia 実装（`array.jl`）
  - テスト: `arrays_permutedims` 追加（210テスト合格）

- **`display` / `dump` 関数の実装**:
  - `display(x)` - 値のフォーマット出力（println のラッパー）
  - `dump(x)` - 値の repr 表現を出力
  - Pure Julia 実装（`io.jl`）
  - テスト: `io_display_dump` 追加

- **配列型システム Phase 3/4 完了** (PR #136):
  - **Phase 3: 型情報の統合**
    - `ArrayElementType` に `to_value_type()` / `from_value_type()` メソッドを追加
    - 重複した型変換コードを統合
  - **Phase 4: isbits 構造体のインライン AoS 格納**
    - `StructInlineOf(type_id, field_count)` バリアントを追加
    - `is_isbits()` 判定関数を `ArrayElementType` と `StructDefInfo` に追加
    - `isbits_struct_array()`, `with_isbits_struct_capacity()` コンストラクタを追加
    - `get()`, `set()`, `push()`, `pop()` で `StructInlineOf` を処理
    - VM `exec.rs` で `NewArrayTyped` を更新
  - 詳細: [TYPED_ARRAY_PLAN.md](./TYPED_ARRAY_PLAN.md)

- **関数パラメータ Varargs (`args...`) の実装**:
  - `function f(args...)` で全ての引数を Tuple として受け取れるように
  - `function f(a, b, rest...)` で固定パラメータ + 可変長引数も動作
  - **実装箇所**:
    - `ir/core.rs`: `TypedParam` に `is_varargs: bool` フィールド追加
    - `parser/cst.rs`: `NodeKind::SplatParameter` を Pure Rust パーサーに追加
    - `lowering/function.rs`: `SplatParameter` のパース処理
    - `compile/mod.rs`: `MethodSig` に `vararg_param_index: Option<usize>` 追加、ディスパッチ修正
    - `compile/expr/call.rs`: 可変長引数関数呼び出し時の引数コンパイル修正
    - `vm/mod.rs`: `FunctionInfo` に `vararg_param_index` 追加
    - `vm/exec.rs`: `CallSpecialize` 等で余剰引数を Tuple にパック
  - テスト: `varargs_basic`, `varargs_debug` 追加（208テスト合格）

- **IOBuffer / sprint / @sprintf / @printf の実装**:
  - `IOBuffer()` - 新しい IOBuffer を作成（Rust builtin: `IOBufferNew`）
  - `write(io, x)` - IOBuffer に値を書き込み（新しい IOBuffer を返す、immutable スタイル）
  - `take!(io)` / `takestring!(io)` - IOBuffer から文字列を抽出
  - `sprint(x)` - 値を文字列に変換（Pure Julia 実装、`io.jl`）
  - `sprint(f, x, ...)` - 関数を使って文字列に変換（複数アリティ版を定義）
  - `@sprintf(fmt, args...)` - フォーマット文字列マクロ（1-5引数版）
  - `@printf(fmt, args...)` - フォーマット付き出力マクロ（1-5引数版）
  - **設計**: IOBuffer は immutable（関数型スタイル）- `write(io, x)` は新しい IOBuffer を返す
  - テスト: `io_iobuffer_basic` 追加
  - 型推論: `take!`, `takestring!`, `sprint`, `sprintf` を String 返却関数として登録

- **Tuple 配列サポート (Phase 2 of TYPED_ARRAY_PLAN)**:
  - `ArrayElementType` から `Copy` トレイトを削除し、`TupleOf(Vec<ArrayElementType>)` バリアントを追加
  - ヘルパーメソッド追加: `is_tuple()`, `tuple_field_types()`, `tuple_arity()`
  - `ArrayValue` にタプル配列コンストラクタを追加: `tuple_array()`, `with_tuple_capacity()`
  - `get()`, `set()`, `push()`, `pop()` をタプル配列に対応
  - コンパイラ修正: `push!`, `pushfirst!`, `setindex!` で非数値型（Tuple 等）を正しく処理
  - VM 修正: `IndexStore` 命令でタプル値を処理
  - テスト: `tuple_array_basic`, `tuple_array_pushpop`, `tuple_array_setindex` 追加（206テスト合格）
  - **Julia 互換性保証**: `[(1, 2.0), (3, 4.0)]` のようなタプル配列が動作

### 2026-01-05

- **Julia 準拠 `getindex` / `setindex!` メソッドディスパッチ**:
  - インデックスアクセス `s[i]` を `getindex(s, i)` として処理
  - 配列代入 `arr[i] = v` を `setindex!(arr, v, i)` として処理
  - `compile/expr/builtin.rs` に `getindex` / `setindex!` builtins 追加
  - `compile/expr/call.rs` で関数呼び出しを適切にルーティング
  - サポート対象: Array, String, Tuple, Dict
  - 文字列スライス: `getindex(s, 2:4)` → `"ell"`
  - テスト: 5件追加（200テスト合格）
  - **Julia 互換性保証**: 同じコードが Julia でも動作

- **文字列比較 `==` / `!=` サポートと `chomp` バグ修正**:
  - `Instr::EqStr` 命令を追加（文字列等価比較）
  - コンパイラで String 比較を早期処理（`binary.rs`）
  - `chomp`, `chop` の戻り値型推論を追加（`infer.rs`）
  - `chomp` バグ修正: Julia 準拠で末尾の `\n` または `\r\n` を **1つだけ** 削除
    - 修正前: `trim_end_matches` が連続する改行を全て削除
    - 修正後: 末尾バイトを確認して1つだけ削除
  - テスト: `string_strip_basic`, `string_chomp_basic`, `string_chop_basic` 追加（194テスト合格）

- **タプル内包表記サポート**:
  - `[(i, i^2) for i in 1:3]` のようなタプル内包表記が動作
  - `infer_expr_type` に TupleLiteral の型推論を追加
  - `compile_comprehension` で body 型を推論し、適切な配列型を選択
  - Tuple → `ArrayData::Any`、I64 → `ArrayData::I64`、その他 → `ArrayData::F64`
  - テスト: `tuple_comprehension_basic` 追加（191テスト合格）

- **`sum(f, arr)` 高階関数サポート** (PR #127):
  - `sum(x -> x^2, [1, 2, 3])` のような関数付き sum が動作
  - `compile/expr/builtin.rs` で `sum` の2引数バージョンを処理
  - 統合テストの修正も含む

- **`IterateDynamic` 命令と Pure Julia `collect()` の実装** (PR #126):
  - `IterateDynamic` - 型が `Any` の場合のランタイム iterate ディスパッチ
  - `collect()` を Pure Julia で実装（`iteration.jl`）
  - カスタムイテレータの `collect()` が動作

- **モジュール存在時のメインコードジャンプ修正** (PR #125):
  - モジュール定義後のメインコードへのジャンプが正しく動作するように修正
  - `compile/mod.rs` での `code_start` 計算を改善

- **三項演算子の型推論修正** (PR #124):
  - `a ? b : c` 式の型推論を追加
  - `expr/infer.rs` に `Ternary` パターンのマッチングを実装

- **モジュール定数サポート** (PR #123):
  - `Dates` モジュールの定数（`DAYSINMONTH` 等）が使用可能に
  - `compile/mod.rs` でモジュール定数の処理を実装

- **`take` / `drop` イテレータの実装**:
  - `take(xs, n)` - 先頭 N 要素のみイテレート ✅ 動作確認済み
  - `drop(xs, n)` - 先頭 N 要素をスキップ ✅ 動作確認済み
  - Pure Julia 実装（`iteration.jl` に `Take{I}`, `Drop{I}` 構造体を追加）
  - 型推論: `infer.rs` に `take`/`drop` の戻り値型推論を追加
  - テスト: `iteration_take_basic`, `iteration_drop_basic` 追加

- **iterate 戻り値型推論の修正**:
  - `iterate()` の戻り値型を `ValueType::Tuple` から `ValueType::Any` に変更
  - 問題: `iterate()` は `Tuple` または `Nothing` を返すが、`Tuple` 固定だと
    `return iterate(...)` が `ReturnTuple` 命令を使い、`Nothing` 返却時にエラー
  - 修正箇所: `inference.rs`, `expr/infer.rs`, `expr/call.rs`, `expr/builtin.rs`
  - `IndexLoad` 命令は実行時にタプルを正しく処理するため、`y[2]` は動作する

- **@generated マクロの Phase 3 実装**:
  - シンプルな quoted expression を「アンクォート」して直接実行
  - `result = :(x^2)` パターンを `result = x^2` に変換
  - `try_unquote_generated_block` 関数で quote 式を検出・変換
  - サポートパターン: `:(expr)` および `var = :(expr)`
  - 条件=true で変換後のコードを実行
  - テスト: `generated_phase3_unquote` 追加（計6テスト合格）
  - 注: Phase 3 テストは SubsetJuliaVM 固有（標準 Julia では動作が異なる）

- **@generated マクロの Phase 2 実装**:
  - Val{N} 型パラメータから整数値を抽出し、関数本体で使用可能に
  - コンパイラ: `val_type_params` で Val{N} パターンを追跡
  - ランタイム: Val{N} 型名から整数 N を抽出し `locals_i64` に格納
  - `for i in 1:N` のようなループで N を直接使用可能
  - テスト: `generated_val_basic`, `generated_val_loop` 追加
  - 詳細設計: `docs/vm/GENERATED_FUNCTION_PLAN.md`

### 2026-01-04

- **@generated マクロの Phase 1 実装**:
  - `if @generated ... else fallback end` パターンのサポート
  - Phase 1: フォールバック実行（else ブランチのみ実行）
  - iOS App Store 制限（JIT 禁止）に準拠しつつ Julia 互換性を維持
  - `is_generated_macro_call` でマクロ呼び出しを検出
  - `Expr::Literal(Literal::Bool(false), span)` で条件を置換
  - 詳細設計: `docs/vm/GENERATED_FUNCTION_PLAN.md`
  - テスト: `generated_fallback_basic`, `generated_fallback_tuple`, `generated_fallback_where` 追加

- **Julia iterate プロトコルの実装** (PR #107):
  - カスタムイテレータで `iterate(obj)` と `iterate(obj, state)` メソッドを定義可能
  - `enumerate` と `zip` イテレータの実装
  - テスト: `iteration_enumerate_basic`, `iteration_zip_basic`, `iteration_custom_iterator` 追加

- **HOF 戻り値型推論の改善**:
  - `map(f, arr)` がコンパイル時に `Vector{Int64}` などの型付き配列を返すように
  - `filter` は入力配列の要素型を保持
  - `reduce` は関数の戻り値型を返す
  - `get_function_return_type()` と `value_type_to_array_element_type()` ヘルパーを追加
  - テスト: `types_hof_inference` 追加（151テスト合格）

- **演算子メソッド定義と行継続のサポート** (PR #104):
  - `+(a::T, b::T) = expr` などの短縮形式をサポート
  - 配列リテラルと export 文でカンマ後の改行が可能

- **for ループでのタプル分解（tuple destructuring）** (PR #102):
  - `for (i, x) in pairs(arr)` や `for (a, b) in [(1,2), (3,4)]` が動作
  - タプルパターンを個別変数への展開として lowering
  - テスト: `tuple_destructuring_for` 追加

- **Peephole オプティマイザの Base キャッシュ統合** (PR #100):
  - `optimize_with_protected_ranges` で Base キャッシュ関数を保護しながら最適化を実行
  - キャッシュされた関数の `code_start`/`code_end`/`entry` を最適化後に正しく更新
  - 詳細: `subset_julia_vm/docs/optimization/VM_OPTIMIZATION_STATUS.md`

- **Splat 演算子（...）の一般関数呼び出しサポート** (PR #98):
  - `f(args...)` が任意の関数呼び出しで動作
  - 配列・タプルを引数として展開可能に
  - テスト: `splat_basic`, `splat_with_array` 追加

- **`axes` と `reshape` の実装**:
  - `axes(arr)` - 全次元のインデックス範囲をタプルで返す（8次元まで対応）
  - `axes(arr, d)` - 指定次元のインデックス範囲を返す
  - `reshape(arr, dims...)` - 配列の形状を変更（Rust builtin、元サイズと一致必須）
  - Pure Julia 実装: `axes`
  - Rust builtin: `reshape`（配列メタデータ変更が必要なため）
  - テスト: `axes_basic`, `axes_2d`, `reshape_basic` 追加（149テスト合格）

- **`@time` マクロの変数永続化対応** (PR #95):
  - `@time x = 42` で変数 `x` が REPL セッションに永続化されるように
  - `Expr::AssignExpr` を IR に追加（代入を式として扱う）
  - `Instr::Dup` 命令を追加（スタック値の複製）
  - `$(esc(expr))` の処理を改善し、衛生システム（hygiene）からエスケープ
  - REPL で `extract_assigned_from_expr` により `AssignExpr` 内の変数を検出
  - テスト: `test_repl_time_macro_variable_persistence` 追加（142テスト合格）

- **ネストマクロ対応** (PR #92):
  - マクロ展開内で別のマクロを呼び出し可能に
  - `cst_to_expr_constructor` で `NodeKind::MacroCall` をサポート
  - `quote_constructor_to_code_with_hygiene` で `:macrocall` 展開を実装
  - 再帰的なマクロ展開が正しく動作
  - テスト: `macro_nested` 追加（139テスト合格）

- **`@macroexpand` マクロのサポート** (PR #92):
  - マクロ展開結果を取得可能に
  - `lower_macroexpand_macro` 関数を追加
  - テスト: `macro_macroexpand` 追加

- **`@time` マクロの Pure Julia 移行** (PR #92):
  - Rust 実装から Pure Julia 実装に移行
  - `time_ns()` intrinsic を使用
  - 衛生システムにより `local t0` がユーザー変数と衝突しない
  - テスト: `time_macro_basic` 追加

- **完全な衛生システム（Hygiene）の実装**:
  - `HygieneContext` による変数追跡とリネーム
  - 2パスアルゴリズム: 変数収集 → リネーム適用
  - `esc()` 内の変数はリネームから除外
  - マクロのローカル変数がユーザー変数と衝突しない
  - テスト: `macro_hygiene` 追加（136テスト合格）

- **マクロシステムで `local` キーワードのサポート**:
  - Quote ブロック内で `local` 変数宣言が動作
  - `Expr(:local, ...)` パターンの展開を実装
  - `@time` マクロ実装に必要な `local t0 = time_ns()` 構文が可能に
  - テスト: `macro_local_in_quote` 追加

- **`gensym` マクロ hygiene の改善**:
  - `quote ... end` を式として使用可能に（パーサー修正）
  - `esc(quote ... end)` パターンをサポート
  - `gensym` で生成したシンボルを変数名として使用可能
  - テスト: `macro_gensym_in_macro` 追加（swap マクロの例）

- **Pure Julia 配列操作の実装** (PR #87):
  - `vcat`, `hcat` - 垂直/水平連結
  - `vec` - 1D 平坦化
  - `findfirst`, `findlast`, `findall`, `findnext`, `findprev` - 検索関数
  - `fill!`, `copyto!` - インプレース操作
  - テスト: 8 件追加

- **線形インデックスのサポート** (PR #88):
  - 多次元配列への線形インデックスアクセス（`A[i]`）
  - Column-major 順序で要素アクセス
  - テスト: `array_linear_indexing` 追加

- **Julia 配列実装の調査・ドキュメント化**:
  - Julia の C 層 (`jl_array_t`, `jl_genericmemory_t`) の構造を調査
  - SubsetJuliaVM での配列拡張実装プランを作成
  - Pure Julia 優先方針を策定 (約 80% の新規配列操作が Pure Julia 可能)
  - 詳細: `ARRAY_IMPLEMENTATION.md`, `ARRAY_IMPLEMENTATION_PLAN.md`, `PURE_JULIA_ARRAY_PLAN.md`

- **Base マクロ事前登録の実装** (PR #80):
  - `@assert`, `@time`, `@show` マクロを macro_expander に事前登録
  - Pure Rust での独自マクロ展開 (julia/base/essentials.jl 参照不要)

### 2026-01-01〜03

- **Power 演算子の型推論を改善**:
  - `BinaryOp::Pow` を `BinaryOp::Div` から分離して個別に処理
  - `Int^Int -> Int` 型推論を実装
  - `PowFloat` intrinsic 選択を追加
  - HOF での power 操作の型推論を修正
  - 参照: `POWER_OPERATOR_FIX_REPORT.md`

- **Arrow 関数サポートを追加**:
  - `lower_binary_expr_with_ctx` を新規作成（コンテキスト対応のバイナリ式 lowering）
  - パイプ演算子 `|>` 内の arrow function が動作
  - ラムダ関数のバイナリコンテキストでの適切な処理

- **VM 最適化インフラストラクチャを追加** (PR #68):
  - VM 命令プロファイラ (`src/vm/profiler.rs`)
  - 12 個の融合命令（Load-Op, Store-Op, Compare-Jump fusion）
  - Peephole オプティマイザ (`src/compile/peephole.rs`)
  - Parse/Lower: 28-45% 改善、Compile: 14-52% 改善
  - 詳細: `subset_julia_vm/docs/optimization/VM_OPTIMIZATION_STATUS.md`

- **HOF の型推論を修正**:
  - 配列要素のサブタイプに対する `isa` を改善
  - Rational の pow とHOF での struct 配列を処理
  - mixed numeric map で I64 配列型を保持

- **配列リテラルの有理数昇格を修正**:
  - `[1, 2, 3//2]` が `Rational{Int64}` 配列として推論・生成されるように改善
  - パラメトリック構造体の型推論でオンデマンドの型インスタンス化を追加

- **try/catch 互換の最適化修正**:
  - peephole 最適化で `PushHandler` の catch/finally 先を更新
  - `@test_throws` / try-catch 系テストでのジャンプ不整合を解消

### 2025-12-30

- **Pure Rust パーサー統一完了** ✅:
  - Pure Rust パーサー (subset_julia_vm_parser) のみを使用
  - tree-sitter-julia 依存を完全に削除
  - WASM と Native で同一のコードパスを使用
  - すべてのプラットフォームで C 依存なし

- **Pure Rust パーサーの機能拡張**:
  - `::Type{T}` パターンをサポート（匿名型パラメータ）
  - `where {T, S}` 構文をサポート（複数型変数の where 節）
  - `Base.:-` などの修飾演算子名をサポート（モジュール名.演算子シンボル）
  - マクロサポートの追加
  - アロー関数と相対インポートのサポート
  - juxtaposition 式のパース (`3.0im`, `2x`)
  - これにより Base Julia ソースのすべての構文がパース可能に

- **Bundle 機能の追加**:
  - スタンドアロン実行可能ファイル生成ツール (`cargo run --bin bundle`)
  - Julia ソースを内包した実行可能バイナリを生成

- **Base/Prelude パースエラーのパニック化**:
  - パースエラー時に黙って失敗せず、即座に panic で停止するよう変更
  - 問題の早期発見が可能に
  - 該当箇所: `src/lib.rs`, `src/base_loader.rs`

- **プリコンパイル JSON 機構の廃止**:
  - `src/precompiled/` ディレクトリを削除（base.json, statistics.json 等）
  - `base_loader` モジュールを追加し、起動時に Base Julia ソースをパース
  - ビルドプロセスの簡素化（JSON ファイル生成が不要に）
  - stdlib モジュールは `PackageLoader` で動的に読み込み

- **VM 命令セットの簡素化**:
  - `Abs` 命令を削除（Builtin 関数で代替）

- **ランタイムディスパッチの改善**:
  - `(Struct, Any)` 二項演算でランタイムディスパッチを優先
  - `Any` 型オペランドの二項演算を正しく処理
  - パラメトリック構造体型の特異度計算を改善
  - Intrinsic ラッパーの戻り値型を型推論に追加

- **Bool 型処理の修正**:
  - 比較演算・論理演算の Bool 戻り値型を修正
  - HOF、配列内包フィルタ、assert、ifelse での Bool 処理を修正
  - Bool 型の型推論を改善

- **Complex adjoint 演算の修正**:
  - 型保持を含む adjoint 演算の修正

- **iOS アプリの修正**:
  - コード補完後のカーソル位置ジャンプを修正
  - Debug ペインの出力表示を改善

- **配列スライス処理の修正**:
  - `arr[1:3]`, `arr[:]`, `mat[:, :]` のスライス処理を修正
  - `IndexSlice` 命令で Range インデックスと SliceAll を正しく処理
  - 1D/2D 配列のスライス抽出が正しく動作するように

### 2025-12-28

- **演算子ディスパッチの修正**:
  - ユーザー定義の非 Base 拡張演算子が正しくディスパッチされるように修正
  - ツリーデータ構造のコピー機能を追加
  - adjoint 関連の問題を修正

- **パラメトリック構造体への関数ディスパッチ**:
  - `function f(x::MyStruct) ... end` が `MyStruct{Int64}` インスタンスにマッチ
  - `function f(x::MyStruct{T}) where T ... end` パターンのサポート
  - フィールドアクセス時に `parametric_structs` も検索するように改善
  - 自己参照的な型変数置換（T → TypeVar("T")）の無限再帰を修正
- **Union 型サポート**: `Union{Int, Float64}` などの Union 型でサブタイプチェックが可能に
  - `Int <: Union{Int, Float64}` → true
  - `Union{Int, Float64} <: Number` → true
- **promote_rule の Julia 準拠修正**: デフォルトで `Union{}` (Bottom) を返すように修正
- **Type{T} dispatch**: `f(::Type{T}) where T` パターンで型オブジェクトを受け取り可能

---

## 目指す方向性

### VM アーキテクチャ改善

Julia 本体のソースコード（`julia/src/intrinsics.h`, `julia/src/builtin_proto.h`）の分析に基づき、3 層アーキテクチャへの移行を計画：

```
Layer 3: SubsetJulia Code     ← Julia コードで実装可能な関数
Layer 2: Builtin Functions    ← Rust 実装の組み込み関数
Layer 1: VM Intrinsics        ← 最小限の固定命令セット（約 50 命令）
```

**目標**:
- VM 命令を約 100 種類 → 約 50 種類に削減
- 新機能追加時に VM コア変更不要
- `sin`, `cos`, `map`, `filter` 等は Builtin 関数として実装

**最近の進捗**:
- `Abs` 命令を削除し Builtin 関数に移行
- プリコンパイル JSON 機構を廃止し、起動時パースに移行

詳細:
- [13_VM_ARCHITECTURE.md](./13_VM_ARCHITECTURE.md) - 改善計画
- [BUILTIN_FUNCTIONS.md](BUILTIN_FUNCTIONS.md) - Julia 組み込み関数分析

---

## 参考資料

- [DONE.md](./DONE.md) - 実装済み機能一覧
- [UNIMPLEMENTED.md](./UNIMPLEMENTED.md) - 未実装機能一覧
- [REFERENCES.md](./REFERENCES.md) - 技術リファレンス（型システム、VM命令、Builtin関数）
- [TESTING.md](./TESTING.md) - テスト戦略
- [archived/implementation_plans.md](./archived/implementation_plans.md) - 完了した実装計画アーカイブ
- [CLAUDE.md](../../CLAUDE.md) - プロジェクト概要とビルド手順
