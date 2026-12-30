# 9.10. `nabi`：套件 / 建置前端與工具

`nabi` 是 cargo 風格的前端。它負責清單 `nabi.nabion` 與鎖定檔 `nabi.lock`、相依套件、環境、工具鏈釘選以及指令碼的相依套件，並把編譯委派給編譯器 `nabic`（[9.1](901-nabic-cli.md)）。各工具（run、lint、REPL、Jupyter、LSP、格式化工具、文件……）是 `nabi` 本身的一部分（9.10.8）。執行環境是 `nabir`（`libnabir.a`）。

沒有相依套件的套件只憑檔案慣例就能建置，不需要清單（[0.3.4](../000-meta/003-source-units.md#034-清單nabinabion是選用的)）。此時 `nabi build` 等同於 `nabic build`。

## 9.10.1. 子指令與全域選項

| 子指令                                                                  | 動作                                                                        |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `new`、`init`                                                           | 建立套件（9.10.2）                                                          |
| `add`、`remove`、`update`、`deps`、`tree`、`outdated`、`vendor`         | 相依套件（9.10.4）                                                          |
| `search`、`compat`、`publish`、`yank`、`owner`、`login`、`logout`       | 登錄庫套件（9.10.4a）                                                       |
| `env`                                                                   | 環境（9.10.5）                                                              |
| `component`                                                             | 選用元件：官方套件，供沒有網路的建置使用，以及 LLVM 程式碼產生器（9.10.4a） |
| `toolchain`、`cache`                                                    | 工具鏈及其建置快取（9.10.6）                                                |
| `install`、`uninstall`                                                  | 供 REPL / Jupyter 使用的函式庫，以及執行檔（9.10.5a）                       |
| `build`、`check`、`emit`                                                | 附上相依套件後委派給 `nabic`                                                |
| `test`、`bench`                                                         | `nabic` 附上相依套件建置 harness；`nabi` 執行它（[9.1](901-nabic-cli.md)）  |
| `run`、`lint`、`fix`、`repl [path]`、`jupyter`、`lsp`、`doc`            | 工具，附上相依套件（9.10.8）                                                |
| `fmt`、`clean`、`bindgen`、`inspect`、`demangle`、`completions <shell>` | 工具，不附相依套件（9.10.8）                                                |
| `watch`                                                                 | 套件有變更時重新執行指令（9.10.8）                                          |
| `cc`                                                                    | C 編譯器 `nabicc`，引數原樣傳入（[9.13](913-c-compiler.md)）                |
| `version`、`help`                                                       | 版本；說明（見下文）                                                        |
| （無）                                                                  | 與 `nabi repl` 相同：啟動 REPL                                              |

委派的子指令執行同名的 `nabic` 子指令；工具則在 `nabi` 自己的行程中、連結了編譯器的情況下執行（9.10.8）。對兩者，`nabi` 只消耗它自己的全域選項（`--env` / `--offline` / `--locked` / `--frozen` / `--cwd` / `--color`，位於 `--` 之前的任何位置），把其餘引數原樣傳給編譯器，並加上下列內容。對 `test` 與 `bench`，`nabi` 讓 `nabic` 建置 harness（`--emit-harness`）而不是執行它，然後自己執行 harness（[9.1](901-nabic-cli.md)）；執行器不屬於編譯器，其選項（見下文）是 `nabi` 的選項。

- 每個相依套件一個 `--extern name=<source directory>`。它們依照 `nabi.lock` 準備，相依套件排在其相依者之前（即 `nabi deps` 印出的順序）。預先建置由 `nabic` 進行（[9.2.3](902-aot-pipeline.md#預先建置的相依套件)）。
- 每個套件的每個相依套件一個 `--extern-dep <package>=<name>`（`pkg` 表示正在建置的套件），讓每個套件只看得到它自己的相依套件（[5.7.14](../005-modules/507-paths.md#5714-套件之間的路徑)）。
- 套件自己的 feature 以 `--cfg feature=<f>` 傳入，每個相依套件的 feature 以 `--extern-feature <name>=<f>` 傳入（9.10.4c）。build / run / test / bench / check / lint / fix / doc / emit / repl / lsp / jupyter / deps / tree 的 feature 選項 `--features <f,..>`（可重複；也可以是 `<dep>/<f>`）、`--all-features` 與 `--no-default-features` 由 `nabi` 消耗（位於 `--` 之前）。
- 清單的 `lints` 以 `-A` / `-W` / `-D` 傳入（位於引數之前）。清單是路徑所選擇之專案的清單：對 `.nabi` 檔案而言，是該檔案所在或其上方最近一個含有 `src/main.nabi`、`src/lib.nabi` 或 `nabi.nabion` 的目錄。位於套件 `src/` 中的檔案選擇該套件（[9.1.1](901-nabic-cli.md#911-一般形式)）。位於某個有 `nabi.nabion` 之目錄中其他地方的單獨檔案（套件 `src/` 旁邊的指令碼，或只有 `nabi.nabion` 的目錄），會以該清單的 `lints`（以及 `lints_from`）與相依套件，作為單一檔案套件編譯。
- 在套件之外（環境、指令碼），`--target-dir` 設為該環境或指令碼的 `target/`。

`nabi cc` 既不是委派的子指令也不是工具：它以 `cc` 之後的每個引數原樣執行工具鏈的 `nabicc`，不加上任何東西（[9.13.1](913-c-compiler.md#9131-nabicc-與-nabi-cc)）。

`nabi repl <path>` 與 `run` 一樣，從該路徑的專案解析相依套件與 lint，並使用清單的名稱（`--name`）。

`nabi test` 的執行器接受下列選項（位於 `--` 之前）；除了兩者都接受的 `--coverage`，它們不會傳給 `nabic`：

- `--threads=N` 設定同時執行的測試行程數量。預設為 `NABI_TEST_THREADS`，未設定時為 CPU 數量；不是正數的 `NABI_TEST_THREADS` 值會引發警告（`nabi: warning: ignoring NABI_TEST_THREADS=0 (expected a positive number)`）並被忽略。
- `--show-output` 也顯示通過之測試的 stdout / stderr。失敗之測試的輸出一律會顯示。
- `--format=human|json|junit` 選擇輸出形式（預設 `human`）。`json` 在 stdout 上為每個測試寫出一筆 JSON 紀錄以及一個摘要，`junit` 在 stdout 上寫出一份 JUnit XML 報告（[JUnit 報告](909-debug-tools.md#junit-報告)）；兩者都把人類可讀的文字寫到 stderr（[9.9.12](909-debug-tools.md#9912-ci--測試整合)）。
- `--exact` 讓篩選器與 `--skip` 比對完整的測試名稱：`nabi test --exact math::adds` 執行該測試，而不執行 `math::adds_wide`。
- `--skip <pat>` 排除 `<pat>` 所比對到的測試，規則與篩選器相同（可重複）。
- `--ignored` 只執行 `#[ignore]` 測試；`--include-ignored` 把它們與其餘測試一起執行。
- `--timeout=SECS` 終止執行時間更長的測試，並將其判為逾時失敗。預設為 `NABI_TEST_TIMEOUT`，未設定時為 600；`0` 表示沒有限制。不是整數秒的 `NABI_TEST_TIMEOUT` 值會引發警告並被忽略。
- `--runs=N` 是每個帶參數的測試（[6.2.5](../006-meta-system/602-built-in-attributes.md#625-test-測試函式標記)）的輸入數量，預設為 100。`--seed=N` 再次產生相同的輸入；未指定時每次執行都產生新的輸入。
- `--list` 依每行一個印出篩選器所保留之測試的名稱，不執行任何測試（結束碼 `0`）；`#[ignore]` 測試後面接著 ` (ignored)`。有 `--format=json` 時，每個名稱改為一筆紀錄：`{"schema":1,"type":"listed","kind":"test","name":"adds"}`，被忽略者帶有 `"ignored":true`。
- `--coverage` 計算測試執行了套件中的哪些行。計數的測試框架由 `nabic` 建置（[涵蓋率](901-nabic-cli.md#涵蓋率)）；執行結束後，執行器隨人類可讀的文字印出一份摘要，並把 `lcov.info` 與 `index.html` 寫到目標目錄的 `coverage/`（`target/debug/coverage/`）中（[涵蓋率報告](909-debug-tools.md#涵蓋率報告)）。
- `--cross-check=<backend>` 把測試框架建置兩次：一次用 nabic 自己的程式碼產生器，一次用 `-C codegen-backend=<backend>`（[8.11.13](../008-abi/811-backend-contract.md#81113-另外安裝的程式碼產生器)），第二次建置放在目標目錄的 `cross-<backend>/` 下，使兩次建置不共用任何單元或快取；接著從兩次建置分別執行每個測試（[8.11.14](../008-abi/811-backend-contract.md#81114-驗證)）。只有在兩邊都通過且兩次執行一致時，測試才算通過：兩次執行以相同方式結束（通過；以相同的結束狀態、訊號或原因失敗；被忽略；逾時），並寫出相同的 stdout 與相同的 stderr，兩者分開比較。只有兩個正確建置本就會不同之處被排除：執行檔自身的路徑在兩邊都讀作 `<exe>`；兩次執行都不設定 `NABI_BACKTRACE`（回溯的框架取決於各程式碼產生器的內聯）；兩次都逾時的執行不比較輸出。兩次執行不同的測試回報為 `DIVERGED`，並列出每次執行如何結束以及第一處不同的行，在摘要中計入 `diverged`；此時結束碼為 `1`。`--cross-check=native` 沒有可比較的對象，是用法錯誤；與 `-C codegen-backend`、`--list`、`--coverage` 或非 `human` 的 `--format` 同用亦然；未安裝的程式碼產生器給出與 `-C codegen-backend` 相同的錯誤。

`--doc` 與 `--no-doc` 傳給 `nabic`：只有文件測試，或一個都沒有（[9.1.2](901-nabic-cli.md#文件測試)）。

`nabi bench` 的執行器接受下列選項：

- `--iters=N` 固定每個樣本的呼叫次數，而不進行校準。
- `--samples=N` 是量測的樣本數（預設 10）。
- `--format=human|json|nabibench` 選擇輸出形式（預設 `human`）：`json` 與測試相同，`nabibench` 是 [9.1.2](901-nabic-cli.md#nabic-bench基準測試) 的穩定行。
- `--list` 與測試一樣印出篩選器所保留之基準測試的名稱，不執行任何基準測試。

兩者都經由其執行器執行另一個 `--target` 的執行檔（[其他目標的執行檔](#其他目標的執行檔)）。

錯誤的值是用法錯誤，錯誤訊息會指出該寫什麼：`` `--threads` takes a positive number, not `0` ``、`` `--timeout` takes whole seconds (0: no limit), not `1.5`: `--timeout=120` ``、`` `--format` takes human, json or junit, not `xml` ``。執行器印出的內容與 `nabic test` 及 `nabic bench` 一起說明（[9.1.2](901-nabic-cli.md#nabic-test測試)）。

選項、輸出與結束碼都遵循 `nabic` 的規定（[9.1](901-nabic-cli.md)）。`nabi` 處理已關閉之標準輸出或標準錯誤的方式與 `nabic` 相同（[9.1.6](901-nabic-cli.md#916-結束碼)）。`nabils` 是等同於 `nabi lsp` 的獨立執行檔。

`nabi help`（也可以是 `nabi --help`）印出一頁簡短說明：分組列出的子指令，每個一行，以及全域選項。`nabi help <subcommand>`（也可以是 `nabi <subcommand> --help`）印出該子指令自己的說明：其用法形式、描述、範例與其選項。對委派的子指令，它是以 `nabi` 改寫的 `nabic` 說明，加上 `nabi` 的 feature 選項，對 `test` 與 `bench` 還會加上執行器的選項。

未知的子指令或選項是用法錯誤（結束碼 2）。訊息在有最接近的子指令或選項時會指出它，包括常見的其他名稱（`compile` 對應 `build`、`rm` 對應 `remove`），其後接著 ``run `nabi help <subcommand>` for usage``。索引中沒有的套件或原生套件會指出那裡最接近的一個，以及要執行的 `nabi search`。`nabi` 為它所執行的 `nabic` 設定 `__NABI_CLI=nabi`，因此 `nabic` 的用法錯誤、說明以及其錯誤與警告行的前綴也會寫 `nabi`（[9.1.7](901-nabic-cli.md#917-環境變數)）。

只執行 `nabi [options]` 而不帶子指令，會像 `nabi repl` 一樣啟動 REPL。

```
nabi                 # = nabi repl
nabi --env sci       # = nabi repl --env sci
```

`nabi [options] <file> [args..]` 執行一個指令碼：它就是 `nabi run -q <file> -- args..`。檔案之後的每個引數都原樣傳給程式，結束碼就是程式的結束碼。當該字詞含有 `/`（在 Windows 上也包括 `\`）或副檔名為 `.nabi` 時，它就是檔案；沒有任何子指令符合這些條件，因此子指令絕不會被當作檔案。搭配 shebang 行（[1.2.3](../001-lexical/102-lexical-structure.md#shebang-行)），`./script.nabi args` 會執行該指令碼。

委派的指令或工具的路徑，是其第一個既不是選項也不是選項之值的引數，因此選項可以出現在它之前（`nabi run --release t.nabi`）。不存在的路徑是錯誤 `` `<path>` does not exist ``，在其他任何事情之前回報（而不是「not inside a package」）；對 `test` 與 `bench`，由於其第一個字詞可能是篩選器，只有以 `.nabi` 結尾的字詞才會被當作路徑。

`nabi` 的全域選項如下：

| 選項                           | 意義                                                                                                                                             |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `--env <name>`                 | 在該具名環境中工作（REPL、Jupyter、`nabi install`）；用在作用於套件的指令上是錯誤（[9.10.5](#9105-環境)）                                        |
| `--offline`                    | 不使用網路。git 相依套件必須已在快取中                                                                                                           |
| `--locked`                     | 若 `nabi.lock` 需要改變，就不改變它並失敗（供 CI 使用）                                                                                          |
| `--frozen`                     | 同時為 `--locked` 與 `--offline`                                                                                                                 |
| `--cwd <dir>`                  | 執行之前變更目錄                                                                                                                                 |
| `-q`、`--quiet`                | 減少輸出                                                                                                                                         |
| `-v`、`--verbose`              | 更多輸出（也會傳給 `nabic`）                                                                                                                     |
| `--color <when>`、`--no-color` | `auto`、`always` 或 `never`：色彩，決定方式與 `nabic` 相同（[9.1.5](901-nabic-cli.md#915-全域選項)）；以 `--color=<when>` 傳給它所執行的 `nabic` |

全域選項也可以接在子指令之後：`nabi new app -q` 就是 `nabi -q new app`。

環境變數有 `NABI_HOME`（預設 `~/.nabi`）、`NABI_ENV`（9.10.5）、`NABI_TOOLCHAIN`（9.10.6）、`NABI_REGISTRY_TOKEN`（預設登錄庫的 API 權杖，9.10.4a）以及 `NABI_DIST`（發行伺服器，9.10.6）。`NO_COLOR`、`CLICOLOR_FORCE`、`COLORTERM` 與 `TERM` 設定色彩的方式與 `nabic` 相同（[9.1.7](901-nabic-cli.md#917-環境變數)）。

## 9.10.2. `nabi new` / `nabi init`：建立套件

```
nabi new [--lib] [--bin] <name>
nabi init [--lib] [--bin] [dir]
nabi init --script <file.nabi>
```

`nabi new` 建立目錄 `<name>` 並填入預設檔案。`--bin`（預設）建立會印出問候語的 `src/main.nabi`；`--lib` 建立帶有一個範例函式與一個 `#[test]` 的 `src/lib.nabi`；兩者一起使用時兩者都建立，此時 `src/main.nabi` 經由 `use <name>::add;` 呼叫函式庫的函式（[0.3.1](../000-meta/003-source-units.md#031-執行檔與函式庫)）。若 `<name>` 已存在，則是錯誤。

`nabi init` 把既有的目錄（省略時為目前目錄）變成套件。若該目錄已含有 `src/main.nabi` 或 `src/lib.nabi`，則是錯誤。

`nabi init --script <file.nabi>` 把一個指令碼（[9.10.7](#9107-單檔指令碼的行內清單)）變成位於該指令碼目錄中、以檔案名稱（去掉 `.nabi`）命名的套件。`nabi.nabion` 取得指令碼各區塊合併後的 `deps`（以及 `native`），路徑改寫為相對於它；指令碼變成 `src/main.nabi`，其 `mod` 所載入的每個檔案都以相同的相對路徑移到 `src/` 之下，各自去掉其區塊。若指令碼位於套件內、被移動的檔案或 `nabi.nabion` 已存在，或某個子模組檔案位於指令碼目錄之外，則是錯誤。

兩個指令也都會以標準形式（[NABION 3.8.4](../../refs-standard-libraries/300-std/308-nabion.md#384-正規形式)）寫出 `nabi.nabion`，其 `nabi_version` 是寫出它的 `nabi` 的版本（`nabi_version: "0.1.3"`，省略其預發行標記），並釘選在該 `nabi` 的系列上（任何 0.1.x 都寫 `toolchain: "0.1"`，9.10.6），讓套件在更新的系列成為預設時仍停留在該系列；還會寫出內容為 `target/` 的 `.gitignore`，並在不位於 git 儲存庫內時執行 `git init`。`init` 使用依命名規則（9.10.3）調整過的目錄名稱作為套件名稱：Windows 裝置名稱會加上前綴 `pkg-`（`nul` → `pkg-nul`），名稱會截短為 64 個字元。

在 `Created` 行之後，兩者都會在訊息下方印出接下來要執行的指令：`cd <dir> && nabi run`，或對只有函式庫的套件印出 `nabi test`；當套件就是目前目錄時，不帶 `cd`。在 Windows 上，由於 Windows PowerShell 沒有 `&&`，`cd <dir>` 與該指令分成兩行。`-q` 兩者都不印出。

```
     Created executable package (hello)
             cd hello && nabi run
```

在 Windows 上：

```
     Created executable package (hello)
             cd hello
             nabi run
```

```
hello/
├── .gitignore        <- target/
├── nabi.nabion
└── src/
    └── main.nabi
```

## 9.10.3. `nabi.nabion` / `nabi.lock`

套件根部的 `nabi.nabion` 是清單，同一位置的 `nabi.lock` 是鎖定檔。兩者都是 [NABION](../../refs-standard-libraries/300-std/308-nabion.md) 格式。名稱的拼寫完全如此（全部小寫）。只有大小寫不同的檔案（`Nabi.nabion` 等）會被忽略並發出警告，不會被讀取。

清單是單一的 NABION 值，即一個 `Package { .. }` 結構（根名稱 `Package` 可以省略）。它只會被讀取，絕不會被編譯或執行。

```nabion
Package {
    name: "geom",                    // string, optional
    version: "0.3.1",                // string, optional
    nabi_version: "0.4.1",           // string, optional (oldest nabi it builds with; `nabi publish` needs it)
    toolchain: "0.4",                // string, optional (toolchain pin, 9.10.6)
    description: "2D geometry",      // string, optional
    license: "MIT OR Apache-2.0",    // string, optional (SPDX expression)
    repository: "https://example.com/geom.git",   // string, optional
    authors: ["Ann Lee <ann@example.com>"],       // list of strings, optional
    homepage: "https://example.com/geom",         // string, optional
    documentation: "https://example.com/geom/doc",   // string, optional
    readme: "README.md",             // string, optional (path relative to nabi.nabion)
    keywords: ["geometry", "math"],  // list of strings, optional (at most 5)
    categories: ["mathematics"],     // list of strings, optional (at most 5)
    license_file: "LICENSE",         // string, optional (path relative to nabi.nabion)
    include: ["src/**", "README.md"],   // list of globs, optional (what the package holds)
    exclude: ["bench/**"],           // list of globs, optional (left out of it)
    links: "z",                      // string, optional (the native library it links)
    default_run: "geom",             // string, optional (the executable `nabi run` runs)
    deployment_target: "13.0",       // string, optional (the oldest macOS the program runs on;
                                     // { macos: "13.0", ios: "16.0" } for iOS too)
    metadata: { docs: { all_features: true } },   // table, optional (for other tools)
    publish: true,                   // bool, optional (false: `nabi publish` refuses)
    vendor: "vendor",                // string, optional (where `nabi vendor` copied the dependencies)
    deps: {                          // dependency name (string) -> Dep
        "util": Dep::path("../util"),
        "parser": Dep::git("https://example.com/parser.git", tag: "v1.2"),
        "http": "0.9",                                   // from the index (= Dep::version("0.9"))
        "json": Dep::version("^1.4", optional: true),    // only with a feature (9.10.4c)
        "csv": Dep::version("^0.3", registry: "https://example.com/index"),
        "j5": Dep::version("^0.2", package: "json5"),    // the package `json5`, `j5` in code
        "nix": Dep::version("^0.4", target: "cfg(target_family = \"unix\")"),
    },
    dev_deps: {                      // same form as deps. test / bench only
        "fixtures": Dep::path("tests/fixtures"),
    },
    features: { "default": ["json"], "json": ["dep:json"], "tls": ["http/tls"], "full": ["json", "tls"] },
    native: {                        // C libraries (9.10.4b)
        "zlib": "^1.3",                                  // a prebuilt native package
        "png": Dep::native(url: "vendor/png.nabion", sha256: "<64 hex>"),
        "sqlite3": Dep::system(brew: "sqlite", apt: "libsqlite3-dev"),   // installed on the machine
        "Foundation": Dep::framework(),                  // an Apple framework
        "sdl3-system": Dep::system(pkg_config: "sdl3", target: "cfg(target_os = \"linux\")"),   // only for some targets
    },
    lib: { kind: "cdylib" },         // optional (also a shared library for C, 9.3.3; "plugin": 9.12)
    c: { sources: ["c/shim.c"], include: ["c"], define: { "N": "1" }, std: "c17" },   // optional
    js: { modules: ["js/canvas.mjs"] },   // optional (JS glue of a wasm32-unknown-unknown build)
    lints_from: "..",                // string, optional (starts from ../nabi.nabion's lints)
    lints: { "dead_code": "allow", "nonstandard_style": "deny" },
    profile: { "release": { overflow_checks: false } },   // per build profile
}
```

- 值是 NABION 字面值（字串、`{ "k": v }` 字典、空字典 `{}`）以及 `Dep::path("..")` / `Dep::git("url", rev | tag | branch: "..")` / `Dep::version("req", registry: "url")`。`Dep::git` 最多接受 `rev` / `tag` / `branch` 其中之一，`Dep::version` 的 `registry` 是選用的。只是一個字串的相依套件值是 `Dep::version` 的簡寫。
- `Dep::path("..", version: "req")` 為路徑相依套件加上版本需求。建置使用該路徑，而那裡的套件必須有需求所接受的版本（`` dependency `linalg` (path ..) is version 0.2.0, which its `version: "^0.1"` does not accept; .. ``）；`nabi publish` 會在其位置寫入該需求（9.10.4a）。並排開發的套件就是以這種方式發布的。
- `Dep::path` / `Dep::git` / `Dep::version` 也接受 `optional: true`、`features: ["<f>", ..]` 與 `default_features: false`（9.10.4c）；選用的開發用相依套件是錯誤。
- `package: "<name>"` 重新命名相依套件：`<name>` 是套件，鍵是這個套件的程式碼對它的稱呼（`"j": Dep::version("^1", package: "json5")` 就是 `json5`，以 `use j::..` 使用）。每個相依者選擇自己的名稱，而且只有它自己的程式碼看得到，因此兩個套件可以用不同的名稱稱呼同一個套件；它仍是同一個套件，只建置一次，其型別在每個名稱下都相同。一個相依者以兩個鍵相依於同一個套件是錯誤（`` the root package depends on package `json5` twice, as `j` and `json5`; depend on it once ``）。
- `target: "<target>"` 把相依套件限制在對相符目標的建置：目標名稱（`x86_64-unknown-linux-gnu`），或是對 [6.3.2](../006-meta-system/603-cfg.md#632-述詞的種類) 之目標鍵（`target_os`、`target_arch`、`target_family`、`target_env`、`target_endian`、`target_pointer_width`）的 `cfg(<predicate>)`，搭配 `all(..)`、`any(..)`、`not(..)`。其他任何東西在讀取清單時都是錯誤。解析與鎖定檔對每個目標都涵蓋該相依套件；對其他目標的建置會省略它，連同它會啟用的 feature。
- 相依套件上的 `plugin: true` 把它建置為程式旁邊的外掛，不連結它（[9.12.2](912-plugins.md#9122-建置)）；外掛之相依套件上的 `bundle: true` 把它連結進外掛，而不是從程式取得。在不是外掛的套件中使用 `bundle` 是錯誤（`` `bundle: true` on `noise` belongs in a plugin's dependencies: give this package `lib: { kind: "plugin" }`, or remove `bundle: true` ``），同時帶有兩者的相依套件也是錯誤。
- `Dep::registry` 只用於 `nabi.lock`；在 `nabi.nabion` 中使用它是錯誤。
- 套件名稱（`deps` 的鍵、`name`）是以字母開頭的小寫 ASCII `[a-z0-9_-]+`（以數字、`-` 或 `_` 開頭是錯誤）。名稱 `std`、`core` 與 `bare` 是標準函式庫的各層級，隨工具鏈提供：套件、原生套件或登錄庫的名稱是其中之一是錯誤（`` `std` is the standard library, which ships with the toolchain; name the package something else, e.g. `std_util` ``），以它執行 `nabi new` / `nabi init` 也是；`nabi add std` 會說明沒有東西可以新增。`deps` 的鍵是其中之一是錯誤，其說明為 `` std ships with the toolchain; remove this line ``，除非它帶有 `package: "<name>"`：此時它是以該層級之名稱稱呼的那個套件（[5.7.4](../005-modules/507-paths.md#574-stdcorebare標準函式庫層級)）。`package: "std"` 是相同的錯誤。程式碼也必須能夠指名該套件，因此其程式碼名稱（見下文）不得是關鍵字（1.5：`fn`、`match`、`self`……）或路徑起點（5.7.1：`pkg`、`sup`）；執行檔中的 `use pkg::add;` 一律表示它自己的根（`` `pkg` already names a package's own root (`pkg::`), so code can't name a package called that; name the package something else, e.g. `pkg_util` ``）。鍵是字串（`"nabi-syntax": Dep::version("^0.1")`）。
- 套件名稱也必須是每個支援的作業系統都能作為檔案或目錄儲存的名稱：不是 Windows 裝置名稱（`con`、`prn`、`aux`、`nul`、`com1`-`com9`、`lpt1`-`lpt9`，不論大小寫），且最多 64 個字元（`` `nul` is a device name on Windows, so no file can be called that; name the package something else, e.g. `my_nul` ``）。`nabi new` / `nabi init --script` / `nabi add` / `nabi publish` 會拒絕這樣的名稱。在被讀取的 `nabi.nabion` 中（其 `name` 以及 `deps`、`dev_deps`、`native` 的鍵），它是帶有 `file:line:col` 的警告，建置繼續進行。
- `version` 是一個版本（`major.minor.patch`，9.10.4a）。不是版本的值在讀取清單時是警告（`` `banana` is not a version (major.minor.patch): it needs three numbers; `nabi publish` needs one, e.g. `version: "0.1.0"` ``），在 `nabi publish` 時是錯誤。
- `nabi_version` 是套件能用以建置的最舊工具鏈，是完整的版本：`x.y.z`，不多也不少（讀取清單時為 `` `nabi_version: "0.1"` is not a toolchain version; write all three parts, e.g. `nabi_version: "0.1.3"` ``）。它接受該工具鏈以及其系列中較新的工具鏈（[9.10.6 相容性](#相容性)）：`"0.1.3"` 接受 0.1.3 到最後一個 0.1.x，`"1.4.2"` 接受 1.4.2 到最後一個 1.x。`nabi publish` 需要它（9.10.4a），而解析依它挑選版本。它不是 `toolchain`，後者釘選這個專案用以建置的工具鏈（9.10.6）。
- 在程式碼中，把 `-` 換成 `_` 的名稱是指稱該套件的頂層路徑（`nabi-syntax` → `use nabi_syntax::..`、`--extern nabi_syntax=..`）。
- 在登錄庫以及同一個相依圖內，名稱的比較把 `-` 與 `_` 視為相同並忽略大小寫。因此 `nabi-syntax` 與 `nabi_syntax` 無法共存。
- 相依套件必須有 `src/lib.nabi`；該函式庫就是其相依者所得到的東西，無論套件是否也有 `src/main.nabi`。只有 `src/main.nabi` 的相依套件是錯誤，錯誤訊息會說明它是程式，應使用 `nabi install`。間接相依套件是相依套件的 `deps`（`dev_deps` 不會傳遞）。
- `native` 把原生套件名稱（自成一個命名空間：套件與原生套件可以同名）對應到 `Dep::native("req"[, registry: "url"])`、需求字串，或 `Dep::native(url: "<url or path relative to the manifest>", sha256: "<64 hex digits>")`（9.10.4b）。它也把名稱對應到 `Dep::system(..)`，即安裝在機器上的函式庫，以及 `Dep::framework()`，即 Apple framework，這些在建置時尋找（9.10.4b）。在 `deps` / `dev_deps` 中使用 `Dep::native` 是錯誤。圖中每個套件的原生相依套件都會連結進執行檔（只經由 `dev_deps` 到達者，只用於 test / bench）。每個項目都像相依套件一樣接受 `target:`：對不符合之目標的建置會省略該項目，以及只有它需要的原生套件，但鎖定檔仍保留它。鍵是唯一的，所以以兩種方式取得同一個函式庫要用兩個鍵：`"sdl3": Dep::native("^3.4", target: "cfg(not(target_os = \"linux\"))")` 與 `"sdl3-system": Dep::system(pkg_config: "sdl3", target: "cfg(target_os = \"linux\")")`。
- `lib: { kind: "nabi" | "cdylib" | "staticlib" | "plugin" }`（該紀錄可以命名為 `Lib`）說明函式庫建置出什麼。`"nabi"` 是預設值，即其他 Nabi 套件所使用的函式庫；使用 `"cdylib"` 時，`nabi build` 會傳入 `--crate-type=cdylib` 以及帶有套件 `version` 的 `--lib-version`（[9.1.2](901-nabic-cli.md#nabic-buildaot-建置)），因此建置也會產生共用函式庫及其 C 標頭檔（[9.3.3](903-package-archive.md#933-靜態與共用函式庫)），除非命令列給出了 `--crate-type`。使用 `"staticlib"` 時，它傳入 `--crate-type=staticlib`：建置也會產生一個 C 與 Swift 可以單獨連結的靜態函式庫，連同其標頭檔與模組對應檔（9.3.3）；在它旁邊的 `xcframework: true` 還會傳入 `--xcframework`，用在其他種類上則是錯誤。使用 `"plugin"` 時，它傳入 `--crate-type=plugin`：該套件是由 Nabi 程式載入的共用函式庫（[9.12](912-plugins.md)）；帶有 `src/main.nabi` 的 `"plugin"` 套件是錯誤，對它執行 `nabi run` 也是。其他種類是錯誤，錯誤訊息會列出這四種。
- `c: { sources, include, define, std, flags }`（該紀錄可以命名為 `C`）是由 nabicc，即 Nabi 自己的 C 編譯器（絕不是系統的 C 編譯器），建置進套件的 C 檔案：`sources`（相對於清單的路徑，至少一個）、`include`（標頭檔目錄，然後是套件之 `Dep::system` 函式庫的目錄）、`define`（`{ "NAME": "value" }`）、`std`（`c89`、`c99`、`c11`、`c17`、`c23` 或其 `gnu` 版本）以及 `flags`，後者只接受 `-O*`、`-g`、`-W*`、`-f*`（不包括 `-flto`）與 `-m*`：其他任何東西都是錯誤，錯誤訊息會列出它們。目的檔放到 `target/<profile>/c/<name>/` 並加入連結（`--native-object`）。只有其輸入（它以及它所讀取的標頭檔）或選項改變的原始檔才會重新編譯（[9.13.8](913-c-compiler.md#9138-套件的-c-原始碼)）。區塊也可以帶 `target:`，`c` 也可以是區塊的清單：建置依序取其目標符合的區塊，並合併它們的 `sources`、`include`、`define` 與 `flags`。清單中的區塊除 `target` 外至少要有一個欄位，某個區塊必須有 `sources`，同一建置所取的兩個區塊給出不同的 `std` 是錯誤（錯誤訊息會指出目標）。所取的區塊中沒有原始檔的目標不建置 C：`c: [{ sources: ["c/shim.c"] }, { sources: ["c/win.c"], target: "cfg(target_os = \"windows\")" }]`。
- `js: { modules }`（該紀錄可以命名為 `Js`）是套件的 JS 黏合程式碼：`wasm32-unknown-unknown` 程式的 JS 主機註冊為匯入模組的 ES 模組（[stdlib 3.17.1](../../refs-standard-libraries/300-std/317-js.md#套件的-js-黏合程式碼)）。`modules` 至少包含一個相對於清單的路徑，以 `/` 書寫，位於套件內，並以 `.mjs` 結尾。模組的主檔名就是它所服務的匯入模組（`js/canvas.mjs` 服務 `#[link(wasm_import_module = "canvas")]`）：主檔名在套件內不可重複，由 ASCII 字母、數字、`_` 與 `-` 組成，以字母或 `_` 開頭，且既不是 `nabi`，也不以 `wasi` 開頭（這些屬於執行時）。不符合其中任何一條，都是讀取清單時的錯誤。對該目標，`build`、`run`、`test` 與 `bench` 把本套件及其相依的每個套件的模組以 `--js-module=<name>=<file>` 傳給 nabic（[9.1.2](901-nabic-cli.md#nabic-buildaot-建置)）；列出的檔案不存在，或兩個套件服務同一個名稱，都是錯誤，錯誤訊息會指出兩者。其他目標忽略 `js`。
- `lints` 設定 lint 等級（lint 或群組名稱 → `"allow"` | `"warn"` | `"deny"`，[6.2.9](../006-meta-system/602-built-in-attributes.md#629-allow--deny--warn-lint-控制)）。它們被當作加在 `nabi` 所執行之每個編譯指令（委派給 `nabic` 的，或工具）的 CLI 旗標之前處理，因此 CLI 的 `-A/-W/-D` 與程式碼中的屬性會覆寫它們。
- `lints_from` 指定一個目錄（相對於這個清單的目錄，或絕對路徑），其 `nabi.nabion` 提供起始的 lint 等級。該清單的 `lints`（在其自己的 `lints_from` 鏈之後）先套用，接著是這個清單的 `lints`，因此這裡的項目會覆寫鏈中相同的 lint 或群組（所有項目都依此順序以 `-A`/`-W`/`-D` 傳入；較後的旗標勝出）。它只適用於正在建置或檢查的套件（以及環境的清單）；絕不會參考相依套件之清單的 lint。若該目錄不存在、不含 `nabi.nabion`，或該鏈回到鏈中已有的清單（循環），則是錯誤。`nabi env import` 會把相對的 `lints_from` 改寫為絕對路徑。指令碼的 `//! ```nabion` 區塊不得使用它。
- `profile` 把建置設定檔（`"debug"` 或 `"release"`，[9.2.15](902-aot-pipeline.md#9215-輸出)）對應到其設定 `{ overflow_checks: bool, codegen_backend: str }`（該紀錄可以命名為 `Profile`）。`overflow_checks: false` 在該設定檔中關閉整數溢位檢查，與 `-C overflow-checks=no` 相同（[9.1.2](901-nabic-cli.md#nabic-buildaot-建置)）；命令列上的 `-C overflow-checks` 會覆寫它。`codegen_backend: "llvm"` 以已安裝的元件編譯該設定檔的 codegen 單元，與 `-C codegen-backend=llvm` 相同（[8.11.13](../008-abi/811-backend-contract.md#81113-另外安裝的程式碼產生器)）；`-C codegen-backend` 會覆寫它。其他設定檔名稱或設定是錯誤。只會讀取正在建置的套件（或環境）；不讀取相依套件的設定檔，指令碼的 `//! ```nabion` 區塊也不得使用它。
- 套件中繼資料：`authors` 是 `"Name <email>"` 字串，`nabi new` / `nabi init` 不會填入它們。`keywords` 與 `categories` 各自最多容納 5 個項目。`authors`、`keywords`、`categories`、`include` 或 `exclude` 中的空項目是錯誤。`readme` 與 `license_file` 是套件內、相對於清單目錄的路徑（絕對路徑，或其 `..` 離開套件的路徑，是錯誤）；沒有 `readme` 時，若有 `README.md`，它就是 readme。`metadata` 是 `nabi` 不讀取的表（`{ .. }`）；它依寫出的樣子送到登錄庫。`nabi publish` 會檢查 readme 與 `license_file` 存在、`default_run` 指名套件的某個執行檔，並拒絕帶有 `publish: false` 的套件（9.10.4a）。
- `include` / `exclude` 是針對所發布之提交中檔案路徑的 glob（`*` 與 `?` 在一個名稱內，`**` 跨越名稱；不含 `/` 的模式比對任何深度的名稱，比對到目錄的模式也比對其中的內容）。當 `include` 為空或比對到某個檔案，且 `exclude` 沒有比對到它時，套件就容納該檔案；`nabi.nabion` 一律包含在內。它們決定 `nabi publish` 送出的打包大小（9.10.4a）；原始碼仍是整個提交。
- `links` 指名套件所連結的原生函式庫。同一個建置中兩個套件有相同的 `links` 是錯誤，錯誤訊息會指出兩者。
- `default_run` 指名 `nabi run` 所執行的執行檔；一個套件最多有一個執行檔（`src/main.nabi`，以套件命名），因此它就是那個名稱。
- `deployment_target` 是套件的程式能執行的最舊 macOS，以數字表示（`"13.0"`；其他形式是會顯示它的錯誤）；省略時為 `11.0`。紀錄形式 `{ macos: "13.0", ios: "16.0" }` 也給出最舊的 iOS（省略時為 `13.4`；更舊的是錯誤），每個欄位都是選用的。`nabi` 把它們以 `MACOSX_DEPLOYMENT_TARGET` 與 `IPHONEOS_DEPLOYMENT_TARGET` 傳給 `nabic`，除非其中之一已經設定，此時以已設定的為準。比它更新的 Objective-C API 只在 `objc::available` 之下呼叫（[std 1.10.13](../../refs-standard-libraries/100-bare/110-objc.md#11013-可用性與部署目標)）。
- `vendor` 指名 `nabi vendor` 將 git 相依套件與登錄庫相依套件複製到的目錄，相對於清單所在的目錄；由 `nabi vendor` 寫入，以 `/` 作為分隔符號（[`nabi vendor`](#nabi-vendor相依套件副本)）。有了它，建置會依 `nabi.lock` 的釘選從副本取得這些套件，不再為它們取得索引、git 儲存庫或封存檔。缺少 `<dir>/vendor.nabion` 是錯誤（`` nabi.nabion says `vendor: "vendor"`, but vendor/vendor.nabion is missing: run `nabi vendor` ``）。只有正在建置的套件會讀取它：`nabi update`、工作區成員與指令碼會忽略它。
- `nabi` 不認識的欄位是帶有 `file:line:col` 的警告（`` unknown field `licence` is ignored; did you mean `license`? ``，名稱與某個欄位接近，或是它的另一種說法時，指出該欄位：`dependencies` 指出 `deps`，`dev_dependencies` 指出 `dev_deps`，`desc` 指出 `description`，`doc` 與 `docs` 指出 `documentation`），清單在沒有它的情況下被讀取；`nabi publish` 會把它依寫出的樣子放在 `meta` 中送出（9.10.4a），讓較新的登錄庫可以使用它。
- 錯誤：未知的 `Dep` 種類 / 具名引數、重複、違反 9.10.4c 規則的 `features`、違反規則的套件名稱、不是 NABION 的語法、單一 `Package { .. }` 以外的任何東西、結尾多餘的語彙單元。診斷以 `file:line:col` 與插入符號顯示位置。

| 相依套件來源 | 形式                                                                                    | 在 `nabi.lock` 中釘選                           |
| ------------ | --------------------------------------------------------------------------------------- | ----------------------------------------------- |
| path         | `Dep::path(".."[, version: "req"])`（相對於清單的路徑）                                 | 否（一律為目前的內容）                          |
| git          | `Dep::git("url")`，可選擇 `rev:` / `tag:` / `branch:` 其中之一                          | 提交與 tree 雜湊                                |
| registry     | `Dep::version("req"[, registry: "url"])` 或字串 `"req"`（[9.10.4a](#9104a-登錄庫套件)） | 版本、提交、tree 雜湊（連同索引，絕不是鏡像站） |
| native       | `Dep::native("req")` / `Dep::native(url:, sha256:)`（[9.10.4b](#9104b-原生套件)）       | 版本與項目 SHA-256（索引）；無（由雜湊釘選）    |
| system       | `Dep::system(..)` / `Dep::framework()`（[9.10.4b](#9104b-原生套件)）                    | 否（每次建置時尋找）                            |

Nabi 沒有建置指令碼：套件的程式碼不會在建置時執行。C 函式庫以預先建置的原生套件、安裝在機器上的函式庫，或由 nabicc 編譯的 C 原始碼（`c`，[9.13.8](913-c-compiler.md#9138-套件的-c-原始碼)）的形式引入，全都在清單中宣告（9.10.4b）。

在一個建置內，一個名稱就是一個套件。若同一個名稱從不同的來源被要求（不同的路徑，或不同的 url / 提交），就是錯誤，錯誤訊息會顯示兩個要求者。兩個相依者把同一個程式碼名稱給了不同的套件也是錯誤（`` `hello` is package `other` for the root package and package `greet` for `mid` ``）。一個套件可以有多個程式碼名稱（`package`）；`nabi` 以相同的路徑把每一個都作為 `--extern` 傳入。

### 工作區

一起開發的套件可以共用一個鎖定檔與一個建置目錄。**工作區**的根容納一個 `nabi.nabion`，其值是 `Workspace { .. }` 而不是套件：

```nabion
Workspace {
    members: ["app", "libs/*"],   // directories under the root; `dir/*`: each package in `dir`
}
```

- `members` 列出相對於根的目錄；`dir/*` 代表 `dir` 的每個含有 `nabi.nabion` 的直接子目錄。絕對路徑、`..` 步驟或其他的 `*` 都是錯誤（`` `../x` is not a member: write a directory under the workspace root, or `dir/*` for each package in `dir` ``），沒有 `nabi.nabion` 的成員目錄也是（`` member `gone` has no nabi.nabion (..); create the package with `nabi new gone`, or remove it from `members` ``）。每個成員都需要 `name`；兩個成員同名是錯誤。`Workspace` 不接受其他欄位。
- 當其目錄上方的工作區根列出某個套件時，它就是成員；位於根之下但未被列出的套件仍是獨立的。
- 各成員共用根部的 `nabi.lock`：它們的相依套件（包括開發用的）一起解析，因此每個成員都對照相同的版本建置，成員自己的 `nabi.lock` 不會被讀取。它們也共用根部的 `target/`（`NABI_TARGET_DIR` 與 `--target-dir` 仍然勝出）。成員之間以 `Dep::path` 相依。
- `build`、`check`、`test`、`bench`、`lint`、`fmt`、`doc`、`clean` 與 `run` 接受 `-p <name>` / `--package <name>`（可重複：這些成員）與 `--workspace`（每個成員）。在根部，由於那裡沒有套件，這些指令會在每個成員上執行；`run` 需要恰好一個（`` `nabi run` runs one package; name it: `nabi run -p <member>` (members: ..) ``）。每個成員都在自己的目錄中依 `members` 順序執行，有多個時，前面加上 `Member <name> (<dir>)`；失敗之後其他成員仍會執行，指令以第一個失敗的結束碼結束，並指出失敗的成員。不是成員的名稱是錯誤，錯誤訊息會列出各成員；在工作區之外使用 `-p` 是錯誤。
- 在根部執行的其他指令（`emit`、`add`……）是錯誤，錯誤訊息會說明這是工作區根，並提示 `-p <member>` 或某個成員的目錄；在那裡的 `nabi update` 與 `nabi deps` 作用於共用的鎖定檔。語言伺服器從共用的鎖定檔解析每個檔案的套件，包括成員。

### `nabi.lock` 格式

`nabi.lock` 是由 `nabi` 以確定性方式寫出的 NABION（標準形式）。在一段標頭註解之後，它依名稱順序為每個 git 或登錄庫套件容納一個 `Locked`。路徑相依套件不會被釘選，也不會出現。其欄位名稱遵循清單的命名。

```nabion
// nabi.lock: generated by `nabi`; do not edit. Commit it with your sources.
Lock {
    version: 1,
    packages: [
        Locked {
            name: "parser",
            source: Dep::git("https://example.com/parser.git", tag: "v1.2"),
            commit: "4f0c2a9e1b7d3c58a6e09f21d4b8c7a3e5f60123",
            tree: "9a1e7c3b5d2f4a6081c9e3b7d5f2a4c6e8b0d1f3",
        },
        Locked {
            name: "json",
            version: "1.4.2",
            source: Dep::registry("https://github.com/nabi-lang/packages-index"),
            commit: "0b6d..",
            tree: "77e1..",
        },
    ],
}
```

| 欄位      | 意義                                                                                                                                                              |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version` | 在 `Lock` 中，是鎖定檔格式版本（`1`）；在 `Locked` 中，僅限登錄庫套件：解析出的版本                                                                               |
| `name`    | 套件的名稱（`deps` 的鍵，重新命名時則為其 `package`）                                                                                                             |
| `source`  | 對 git 而言，是與 `nabi.nabion` 中寫法完全相同的 `Dep::git(..)`；對登錄庫套件而言，是 `Dep::registry("<index url>")`：即索引，絕不是擷取它所用的鏡像站（9.10.4a） |
| `commit`  | 解析出的提交（40 個十六進位數字）                                                                                                                                 |
| `tree`    | 該提交的 git tree 雜湊。用於驗證快取中的 checkout                                                                                                                 |

- `Locked` 的 `source` 是 `Dep::git(..)` 或 `Dep::registry(..)`。
- 缺少 `packages` 欄位時讀取為空清單。
- 不記錄 feature：鎖定檔釘選圖中的每個套件，包括選用的，因此它不取決於建置所啟用的 feature。
- 來自索引的原生套件釘選在選用的 `natives: [LockedNative { name, version, source: Dep::registry("<index>"), sha256 }]` 中，依名稱排序，只在非空時寫出。`sha256` 是該項目以 `yanked: false` 表示之標準索引行的 SHA-256；改變的項目是「run `nabi update`」錯誤。
- `nabi` 寫出鎖定檔格式 1。
- `version` 在其他欄位之前讀取。大於 `1` 的 `version` 是由較新的 `nabi` 寫出的鎖定檔，這是一個錯誤，錯誤訊息會指出應改用的工具鏈，而不是刪除它：``nabi.lock was written by a newer nabi (lock version 2); run that nabi's toolchain here: set `toolchain` in nabi.nabion to its version, or run `nabi +<version> ..` ``。
- `1` 以外的其他任何 `version` 是「unsupported lockfile version」錯誤。
- 讀取鎖定檔時引發的其他每個錯誤都會附加「(delete nabi.lock and run `nabi update` to make it again)」。

## 9.10.4. 相依套件：`nabi add` / `remove` / `update` / `deps`

```
nabi add <name> --path <dir> [--dev]
nabi add <name> --git <url> [--rev <rev> | --tag <tag> | --branch <branch>] [--dev]
nabi add <name>[@<req>]... [--registry <url>] [--dev]   # from the index
nabi add <name> .. [--features <f,..>] [--no-default-features] [--optional]   # with any of the above
nabi remove <name>
nabi add .. <file.nabi>                    # into a script's //! nabion block
nabi remove [--native] <name> <file.nabi>
nabi update [name...]
nabi deps [--dev] [--features <f,..>] [--all-features] [--no-default-features] [--format json]
nabi tree [path] [--depth <n>] [--invert <name>] [--dev] [--features <f,..>] [--all-features] [--no-default-features]
nabi outdated [--all] [--format json]
nabi vendor [<dir>] [--no-config]
```

- `add` / `remove` 編輯套件的 `nabi.nabion`，並保留註解與版面。`--dev` 新增到 `dev_deps`。以指令碼檔案作為最後一個引數時，`add` / `remove` 改為編輯該檔案的 `//! nabion` 區塊（9.10.7）：缺少的區塊會建立在 shebang 行與開頭的 `//!` 行之後（以標準形式寫出；既有的區塊保留其版面與註解），變成空的區塊會被移除，路徑寫成相對於指令碼，而 `--dev` / `--optional` 是錯誤。位於套件內的指令碼是錯誤（它使用套件的 `nabi.nabion`）。在套件之外又沒有指令碼時，或搭配 `--env` 時，它們是錯誤，錯誤訊息會提示 `nabi add <name> <file.nabi>` 以及 `nabi install` / `nabi uninstall`（[9.10.5a](#9105a-nabi-install--nabi-uninstall)）。新增不帶需求的套件會寫入 `^<newest version>`。`--features`、`--no-default-features` 與 `--optional` 會寫進 `Dep::..`；`--optional` 還會新增 feature `"<name>": ["dep:<name>"]`，除非套件已有同名的 feature。
- 對套件執行 `add` 會回報 `Added <name> v<version>`，即相依套件之 `nabi.nabion` 中的 `version`（對尚未解析的登錄庫套件，是被釘選的版本），沒有版本時則回報 `Added <name>`；`--dev` 會加上 ` (dev_deps)`。
- `add` 一次可以接受多個索引套件（`nabi add ode units plot`），每個都使用相同的選項：索引只更新一次，`nabi.nabion` 也只寫入並解析一次，因此其中一個失敗時什麼都不會加入。`--path` 與 `--git` 給的是一個套件的來源；名稱多於一個時是錯誤：`` `--path <dir>` is one package's source, and 2 packages are named: give it one, as `nabi add a --path <dir>`, and the others in a command of their own ``。
- 建置使用 `nabi.lock` 中的提交與版本。新宣告的相依套件會加入鎖定檔，被移除的會被清理，但只有 `update` 會移動已經釘選的東西。給出名稱時，`update` 只重新解析那些套件；否則它重新解析所有 git 與登錄庫相依套件。
- `deps` 以 `<code name>=<path of its src/lib.nabi>` 行印出已解析的相依套件（程式碼名稱中的 `-` 換成 `_`），相依套件在前（`--dev` 包括開發用相依套件）。相依者以其他名稱（`package`）稱呼的套件，每個名稱多一行這樣的內容。每個套件的行之後接著其 `--extern-feature=<code name>=<f>` 行；`deps` 接受 feature 選項與 `--dev`。對每個原生套件（相依者在前，針對主機），它還會印出 `# native <name> <version>`，其後依每行一個列出其 `nabic` 引數。沒有相依套件時，它不印出任何東西。
- `deps --format json` 則依相同順序每行印出一個 JSON 物件，每個都帶有 `schema`（目前是 `1`）與 `type`。`package` 紀錄有 `name`、`version`（登錄庫套件解析出的版本，否則是相依套件之 `nabi.nabion` 的 `version`，否則為 `null`）、`source`（`path+<dir>`、`git+<url>#<commit>` 或 `registry+<index url>`）、`path`（其 `src/lib.nabi`）、`features` 以及 `direct`（根直接指名它時為 `true`，而不只是另一個相依套件指名它）。`native` 紀錄有 `name`、`version` 與 `args`（其 `nabic` 引數）。最後一筆 `summary` 紀錄計算 `packages` 與 `natives` 的數量，因此沒有相依套件的套件只會印出它。紀錄遵循 JSON 診斷的 `schema` 規則（[9.9.4](909-debug-tools.md#994-診斷--錯誤訊息)）。`--format human` 是預設值；其他值是 CLI 錯誤。
- `nabi.lock` 要提交到版本控制中。
- `update` 為鎖定檔中的每項改變印出一行 `Updated <name> v0.1.0 -> v0.1.1`（git 相依套件以其短提交表示；新釘選的以 `Locked` 表示，被捨棄的以 `Removed` 表示），或 `note: all dependencies are up to date`；沒有相依套件時為 `` note: no dependencies to update; add one: `nabi add <name>` ``。在套件之外且沒有 `--env` 時，若在套件之外使用的環境（9.10.5）有函式庫，它會更新該環境（有改變時以 `` Updated environment `<name>` `` 結尾）；否則是錯誤：`` not inside a package (..): make one with `nabi init`; for an environment's libraries: `nabi update --env <name>` ``。
- `nabi update` 重新解析 `nabi.lock`；`nabi toolchain update` 取代工具鏈（9.10.6）。

### `nabi tree`：相依套件樹

`nabi tree` 像 `nabi deps` 一樣解析相依套件，接受相同的 `--dev` 與 feature 選項，並以樹狀印出。路徑像 `nabi run` 一樣選擇專案；在套件之外或搭配 `--env` 時，它顯示環境（9.10.5）。解析會像建置一樣更新 `nabi.lock`。

第一行是套件本身：`<name> v<version>`（沒有 `version` 時只有名稱，沒有 `name` 時是目錄名稱），或 `` environment `<name>` ``。每個套件之下是它在這次建置中相依的套件，依各自的行排序。一個套件的行由以下部分組成：

- `<name> v<version>`，套件沒有版本時省略版本；
- 來源，預設索引除外：`(git <url>#<commit>)`，提交取前 7 個十六進位數字；`(path <dir>)`（位於目前目錄之下時相對於它）；其他索引則為 `(<index url>)`；
- 程式碼所用的名稱與套件名稱不同時（`package`，9.10.3），加上 ` as <code name>`；
- 有已啟用的 feature（9.10.4c）時，加上 ` [<f>, ..]`。

相依套件已在上方畫出的套件再次出現時，只畫它的行並在後面加上 ` (*)`，不再畫它的相依套件。

- `--depth <n>` 在第一行之下最多畫 `n` 層（`0`：只有第一行）。不是整數的值是錯誤（`` `--depth` takes a number of levels, not `x`: e.g. `nabi tree --depth 1` ``）。
- `--invert <name>`（`-i <name>`）把樹倒過來：第一行是套件 `<name>`，每個套件之下是相依於它的套件，一直到根。不在相依圖中的名稱是錯誤（`` `nope` is not in the dependency graph; `nabi tree` shows what is ``）。

```
app v0.1.0
├── geom v0.3.0
│   └── num v1.1.0
├── greet (git https://example.com/greet.git#4f0c2a9)
└── util v0.2.0 (path util) [fast]
    └── geom v0.3.0 (*)
```

對同一個套件，`nabi tree --invert num` 印出：

```
num v1.1.0
└── geom v0.3.0
    ├── app v0.1.0
    └── util v0.2.0 (path util) [fast]
        └── app v0.1.0
```

### `nabi outdated`：較新的版本

`nabi outdated` 將 `nabi.lock` 釘選的每個登錄庫套件與其索引比較；它不改變任何東西，包括鎖定檔。它作用於目前的套件，在套件之外（或搭配 `--env` 時）作用於環境（9.10.5），不接受路徑。沒有 `nabi.lock` 是錯誤（`` there is no nabi.lock here: run `nabi update` (or a build) to make one first ``）。對每個套件，它找出兩個版本，兩者都未被撤回：

- `compatible`：滿足對該套件的每項需求、且其 `nabi_version` 接受正在執行的 `nabi`（[9.10.6 相容性](#相容性)）的最新版本，也就是 `nabi update` 會選的版本。這些需求來自根的 `deps` 與 `dev_deps`，以及鎖定檔中其他登錄庫套件的索引行。
- `latest`：最新版本。

索引的取得方式與解析時相同；`--offline` 使用快取的索引，沒有快取時是錯誤。對預設索引，工具鏈附帶的版本（官方套件，9.10.4a）也算數；無法取得索引時，只看這些版本。

它列出落後的套件：`compatible` 或 `latest` 比釘選的版本新，或釘選的版本已被撤回。`--all` 列出鎖定檔中的每個登錄庫套件。表格寫到標準輸出，各欄以兩個空格分隔：

| 欄           | 內容                                                               |
| ------------ | ------------------------------------------------------------------ |
| `name`       | 套件                                                               |
| `locked`     | `nabi.lock` 釘選的版本；已被撤回時後接 ` (yanked)`                 |
| `compatible` | 見上；沒有時為 `-`                                                 |
| `latest`     | 見上；沒有時為 `-`                                                 |
| `kind`       | 根的 `deps` 或 `dev_deps` 指名它時為 `direct`，否則為 `transitive` |

```
name  locked  compatible  latest  kind
num   1.0.0   1.1.0       2.0.0   direct
```

有套件落後時，後面接著一則提示：`` `nabi update` takes the compatible versions; a newer latest needs its requirement changed in nabi.nabion ``。沒有可列出的內容時，提示為 `all registry dependencies are up to date` 或 `no registry dependencies in nabi.lock`。`-q` 省略這些提示。不論是否有套件落後，結束碼都是 `0`。

`--format json` 則每行印出一個 JSON 物件：每個列出的套件一筆 `package` 紀錄，帶有 `name`、`locked`、`compatible` 與 `latest`（字串，沒有時為 `null`）、`yanked` 與 `direct`；接著是一筆 `summary` 紀錄，其 `outdated` 計算落後的套件數（與是否使用 `--all` 無關）。紀錄帶有 `schema`（目前是 `1`）與 `type`，並遵循 JSON 診斷的規則（[9.9.4](909-debug-tools.md#994-診斷--錯誤訊息)）。`--format human` 是預設值；其他值是錯誤。

### `nabi vendor`：相依套件副本

`nabi vendor` 將相依圖中的每個 git 套件與登錄庫套件複製到套件內的一個目錄，讓建置從那裡取得它們，不再取得任何東西。

- `<dir>`（預設 `vendor`）是套件內的相對路徑，不含 `.` 或 `..` 步驟；其他路徑是錯誤（`` `../out`: the vendor directory goes inside the package, as a relative path without `..`: e.g. `nabi vendor vendor` ``）。這個指令需要帶有 `nabi.nabion` 的套件；在工作區成員中是錯誤，因為工作區共用的鎖定檔目前還無法複製。
- 它像建置一樣解析，但不使用副本，因此會視需要取得索引、git 儲存庫與封存檔，並像建置一樣更新 `nabi.lock`。整個相依圖的每個套件都會被複製，包括選用的套件與其他目標的套件。路徑相依套件不複製；原生套件也不複製，它們仍從其索引取得（一則提示會列出它們）。
- 登錄庫套件放到 `<dir>/<name>-<version>/`，git 套件放到 `<dir>/<name>-<commit>/`，提交取前 12 個十六進位數字。套件的每個檔案都會被複製，`.git` 目錄除外；`<dir>/vendor.nabion` 列出這些副本（見下文）。
- 新目錄先在 `<dir>` 旁邊建好，再取代它的位置，因此失敗時舊目錄保持原樣。既有的 `<dir>` 只有在含有 `vendor.nabion` 或是空的時候才會被取代；否則是錯誤，且不會動到任何東西（`` mine exists and is not a vendor directory (no vendor.nabion): move it, or name another: `nabi vendor <dir>` ``）。
- 接著它在 `nabi.nabion` 中設定 `vendor: "<dir>"`，保留檔案的版面；已經這樣設定時不更動。`--no-config` 不更動 `nabi.nabion`，改由一則提示給出應加入的行。它印出 `Vendored <n> packages into <dir>`。

`nabi.nabion` 中有 `vendor`（9.10.3）時，解析會從副本取得套件：

- git 相依套件是 `nabi.lock` 依其 url 與 `rev` / `tag` / `branch` 所釘選之提交的副本。鎖定檔沒有這樣釘選的相依套件是錯誤（`` `greet` is not in nabi.lock (or its source changed); a vendored build takes the locked commits: run `nabi vendor` to lock and copy it ``）。
- 登錄庫套件的版本就是已複製的版本，從它們的 `entry` 行讀取：不取得索引，也不使用工具鏈附帶的官方套件。沒有副本的套件是錯誤（`` `json` is not vendored in vendor: run `nabi vendor` to copy the dependencies again ``），`nabi.lock` 中的版本沒有副本也是錯誤（`` `num` 1.1.0 (in nabi.lock) is not vendored in vendor: run `nabi vendor` ``）。沒有任何已複製版本滿足的需求是一般的錯誤，並附上說明 `` these are the versions vendored in vendor; after changing the dependencies, run `nabi vendor` to copy them again ``。
- 每個副本在使用前都會檢查：其檔案的 SHA-256 必須等於它的 `sha256`。被改動的副本會讓建置停止（`` vendor/num-1.1.0 has SHA-256 .., but vendor/vendor.nabion says ..: the copy was changed; run `nabi vendor` to copy it again ``）。
- 不會為這些套件取得任何東西，因此搭配 `--offline` 與空的快取也能建置。原生套件仍從其索引取得。`nabi update` 忽略 `vendor`，從索引與 git 解析；在它之後，或在相依套件改變之後，請再次執行 `nabi vendor`。

`vendor.nabion` 是由 `nabi vendor` 寫出的 NABION，每個副本一個 `Vendored`，依名稱排序：

```nabion
Vendor {
    packages: [
        Vendored {
            name: "greet",
            source: "https://example.com/greet.git",
            commit: "4f0c2a9e1b7d3c58a6e09f21d4b8c7a3e5f60123",
            tree: "9a1e7c3b5d2f4a6081c9e3b7d5f2a4c6e8b0d1f3",
            dir: "greet-4f0c2a9e1b7d",
            sha256: "<64 hex>",
        },
        Vendored {
            name: "num",
            version: "1.1.0",
            source: "https://github.com/nabi-lang/packages-index",
            commit: "0b6d..",
            tree: "77e1..",
            dir: "num-1.1.0",
            sha256: "<64 hex>",
            entry: Package { name: "num", version: "1.1.0", deps: [], source: Dep::git("https://example.com/num.git", rev: "0b6d.."), tree: "77e1..", yanked: false, nabi_version: "0.1.0" },
        },
    ],
}
```

| 欄位      | 意義                                                                |
| --------- | ------------------------------------------------------------------- |
| `name`    | 套件名稱                                                            |
| `version` | 僅限登錄庫套件：版本                                                |
| `source`  | 登錄庫套件為索引 url；git 套件為儲存庫 url                          |
| `commit`  | 提交，與 `nabi.lock` 中相同                                         |
| `tree`    | 該提交的 git tree 雜湊，與 `nabi.lock` 中相同                       |
| `dir`     | 副本在 vendor 目錄中的目錄：單一名稱，不以 `.` 開頭（否則是錯誤）   |
| `sha256`  | 副本檔案的 SHA-256（見下文）                                        |
| `entry`   | 僅限登錄庫套件：解析時所用的索引行（[9.10.4a 索引格式](#索引格式)） |

- 副本檔案的 SHA-256 是這樣一段文字的 SHA-256：每個檔案一行 `<path>\0<sha256>\n`，依路徑排序；`<path>` 相對於副本，以 `/` 作為分隔符號，`<sha256>` 是該檔案的 SHA-256，寫成 64 個小寫十六進位數字。`.git` 目錄不計入。
- 缺少 `packages` 視為空清單；`Vendor` 中 `nabi` 不認識的欄位會被略過。

### 快取

擷取的 git 原始碼保存在 `$NABI_HOME/cache/` 中，由所有專案共用。

| 路徑                                   | 內容                                                                                                                                     |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `cache/git/db/<repo>-<hash>/`          | 儲存庫的 bare clone（每個 url 一個）                                                                                                     |
| `cache/registry/db/<repo>-<hash>/`     | 登錄庫索引的 bare clone（每個索引一個）                                                                                                  |
| `cache/registry/sparse/<name>-<hash>/` | 稀疏索引的檔案（最後一次擷取時的樣子），其 `ETag` / `Last-Modified` 在 `.meta/` 下（9.10.4a）                                            |
| `cache/registry/src/<sha256>/`         | 來自登錄庫之該 SHA-256 封存檔的登錄庫套件檔案（9.10.4a）；絕不會再次擷取                                                                 |
| `cache/git/checkouts/<commit>/`        | 某個提交的 checkout。使用前以 tree 雜湊驗證，不同時會重新解開                                                                            |
| `cache/scripts/<hash>/`                | 指令碼的 `nabi.lock` 與 `target/`；`<hash>` 涵蓋指令碼的路徑，以及它所到達之每個檔案的路徑與區塊（[9.10.7](#9107-單檔指令碼的行內清單)） |
| `cache/native/<sha256>/`               | 原生封存檔，在其 SHA-256 相符之後解開；絕不會再次擷取（9.10.4b）                                                                         |
| `cache/native/meta/<sha256>.nabion`    | `Dep::native(url:)` 檔案                                                                                                                 |

## 9.10.4a. 登錄庫套件

發布到登錄庫的套件是**登錄庫套件**。預設登錄庫是 `https://packages.nabi-lang.org`，其索引是另一個 git 儲存庫 `https://github.com/nabi-lang/packages-index`。

### 版本需求

與 Cargo 相同。

| 需求                | 意義                                                            |
| ------------------- | --------------------------------------------------------------- |
| `1.2.3`、`^1.2.3`   | `>=1.2.3, <2.0.0`（`^0.2.3` 是 `<0.3.0`，`^0.0.3` 是 `<0.0.4`） |
| `~1.2.3`            | `>=1.2.3, <1.3.0`                                               |
| `=1.2.3`            | 完全相同                                                        |
| `>=` `>` `<` `<=`   | 比較                                                            |
| `*`、`1.*`、`1.2.x` | 萬用字元                                                        |
| `>=1.2, <1.5`       | 逗號表示全部都必須滿足                                          |

預發行版本（`1.3.0-beta.1`）只在需求指名了相同 major.minor.patch 的預發行版本時才會相符。

### 哪一個索引

不帶 `registry:` 的需求（單純的需求）一律表示預設登錄庫的索引 `https://github.com/nabi-lang/packages-index`。`Dep::version` 的 `registry:` 與 `nabi add --registry` 為該單一相依套件設定索引；`nabi search`、`publish`、`yank`、`owner`、`login` 與 `logout` 接受 `--registry <url>` 以使用其他索引。

`$NABI_HOME/sources.nabion` 取代擷取索引的來源（來源替換）：

```nabion
Sources { replace: { "https://github.com/nabi-lang/packages-index": "https://mirror.example.com/packages-index" } }
```

- 每個鍵是索引 url（忽略結尾的 `/`），其值是內容相同之鏡像站的 url：git url，或稀疏索引（`sparse+https://..`，見下文）。`nabi` 從鏡像站擷取索引；其他一切，包括鎖定檔（9.10.3）、權杖與訊息，都指名該索引。缺少該檔案表示沒有替換；`nabi` 不認識的欄位會被略過。

### 稀疏索引

url 為 `sparse+https://<host>/<path>` 的索引，或其鏡像站的 url 為此形式的索引，是**稀疏索引**：索引的檔案（見下文索引格式）各自透過 HTTPS 在該 url 下的對應路徑提供（`<url>/config.nabion`、`<url>/ge/om/geom`、`<url>/native/..`）。`nabi` 只擷取它讀取的檔案，而不是整個索引。

```nabion
Dep::version("^0.3", registry: "sparse+https://index.example.com/packages")
```

- 擷取索引（需要索引的解析、`nabi update`、`add`、`search`、`publish` 等）會擷取其 `config.nabion`；沒有它是錯誤（`` cannot fetch <url>: <url>/config.nabion is not there (not a sparse index; check the url) ``）。此後，每個檔案在該次執行中第一次被讀取時擷取，至多一次。
- 檔案連同擷取時附帶的 `ETag` 與 `Last-Modified` 快取在 `cache/registry/sparse/<name>-<hash>/<path>`。下次擷取它時，以 `If-None-Match` 與 `If-Modified-Since` 送出它們；304 保留快取的檔案，200 取代它，404 或 410 表示索引中沒有該檔案（快取的副本會被移除）。其他任何狀態，或無法連上主機，都是錯誤。
- 不擷取時讀取快取的檔案，與快取的 git 索引相同：鎖定的建置讀取它們，`--offline` 只讀取它們。`config.nabion` 已快取時，索引視為已快取。檔案未快取的套件在擷取索引之前不存在；解析會在那時擷取索引，與過時的 git 索引相同（見下文解析）。
- url 及每次重新導向都必須是 `https://`，`http://127.0.0.1` 與 `http://localhost` 除外。鎖定檔、權杖與訊息按所寫的樣子（包括 `sparse+`）指名索引：相同檔案的 git 索引與稀疏索引是兩個索引。
- `nabi --offline search` 以及為缺少的套件建議的名稱只知道快取的檔案。
- 各行的檢查與 git 索引相同：checkout 後檢查 `tree`，下載後檢查 `archive`。

### 索引格式

索引儲存庫的根部有一個 `config.nabion`，即 `Config { api: "<url>" }`：登錄庫 API 的基底 URL（預設登錄庫為 `https://packages.nabi-lang.org`）。它必須是 `https://`，`http://127.0.0.1` 與 `http://localhost` 除外。一個套件是位於其發布時小寫名稱（`-` 保持原樣）之分片路徑上的一個檔案。

| 名稱長度 | 路徑           |
| -------- | -------------- |
| 1        | `1/a`          |
| 2        | `2/ab`         |
| 3        | `3/a/abc`      |
| 4 以上   | `ab/cd/abcd..` |

檔案的每一行是一個版本，以標準形式的單行 NABION 表示。較舊的版本在前。一行只容納解析所需的東西，使用清單的欄位名稱；描述性欄位送到登錄庫 API（`meta`，見下文）。

```nabion
Package { name: "json", version: "1.4.2", deps: [{ name: "util", req: "^0.3", kind: "normal" }], source: Dep::git("https://example.com/json.git", rev: "0b6d.."), tree: "77e1..", yanked: false, nabi_version: "0.1.0" }
```

| 欄位           | 意義                                                                                                   |
| -------------- | ------------------------------------------------------------------------------------------------------ |
| `name`         | 套件發布時的名稱                                                                                       |
| `version`      | 其版本                                                                                                 |
| `deps`         | 相依套件：`{ name, req, kind, registry?, optional?, features?, default_features?, package?, target? }` |
| `features`     | 選用：feature（9.10.4c）                                                                               |
| `source`       | `Dep::git("<url>", rev: "<commit>")`                                                                   |
| `path`         | 選用：套件在儲存庫中的目錄，以 `/` 分隔（見下文）                                                      |
| `tree`         | 該提交中套件目錄的 git tree 雜湊                                                                       |
| `archive`      | 選用，由登錄庫寫入：它為該提交中套件目錄保存之原始碼封存檔的 SHA-256（64 個小寫十六進位數字）          |
| `yanked`       | 是否已撤回                                                                                             |
| `nabi_version` | 能建置它的最舊工具鏈，`x.y.z`（9.10.3）                                                                |
| `links`        | 選用：它所連結的原生函式庫（9.10.3）                                                                   |
| `official`     | 選用，由登錄庫寫入：對 Nabi 專案所發布的套件為 `true`（見下文）                                        |

- `deps` 中的 `kind` 是 `"normal"`、`"dev"` 或 `"native"`；`registry` 是選用的。被重新命名的相依套件以 `name` 表示程式碼名稱，以 `package` 表示套件的名稱；限定目標的相依套件帶有與清單相同的 `target`，由用戶端在每次建置時求值（9.10.3）。
- 帶有 feature 的套件在 `deps` 之後有 `features: { "<name>": ["<entry>", ..] }`，依 9.10.4c 檢查。`normal` 相依套件可以有 `optional: true`、`features: [..]` 與 `default_features: false`（只在不是預設值時寫入）；`dev` / `native` 相依套件不得是選用的，原生相依套件沒有 feature。`nabi publish` 從 `nabi.nabion` 寫入它們；解析從項目中讀取它們。checkout 之後，項目的 `features` 必須等於該提交時套件之 `nabi.nabion` 的 `features`（順序不拘）；否則是錯誤。
- `native/<shard path>` 容納原生套件，每行一個 `Native { .. }`（[9.10.4b](#9104b-原生套件)）。
- `nabi_version` 就是清單的 `nabi_version`（9.10.3）。`nabi publish` 需要它：沒有它時的錯誤是 `` nabi.nabion has no `nabi_version`, the oldest nabi this package builds with; the registry needs it ``，說明為 `` add `nabi_version: "0.1.3"` (this nabi), or the oldest one you have built it with ``，而不接受進行發布之 `nabi` 的值是錯誤，錯誤訊息會指出它所接受的工具鏈。登錄庫會拒絕沒有它，或其值不是 `x.y.z` 的行。讀取者會遵守它（解析，見下文）；在自己的索引中，沒有它的行適用於任何工具鏈。
- 標準函式庫層級的檔案（`3/s/std`、`co/re/core`、`ba/re/bare`）容納一行 `Library { name: "std", official: true }`：登錄庫中對隨工具鏈提供、由 Nabi 專案擁有、沒有版本也沒有封存檔之函式庫的項目。進行解析的讀取者會略過它，也無法以其名稱發布任何版本。
- 這是唯一的行格式：每一行沒有格式版本。
- 讀取者會略過索引行中它不認識的欄位（`Package`、其 `deps` 項目、`Native`、`Artifact`）。自己的 `Native { .. }` 檔案（`Dep::native(url:)`、`nabi publish --native`）仍會拒絕它們。登錄庫會嚴格檢查各行。
- **相容性檢查。** `nabi publish` 在提交或送出任何內容之前（試跑時也是），把套件之程式庫的公開 API 與已發布的版本比較：即其使用者會把本版本當作更新來接收的最新版本（不含已撤回的版本與預先發布版本）。若使用已發布版本的程式碼可能無法再編譯，該變更就是不相容的：
  - 項目、方法、欄位、變體或 trait 實作消失、不再是 `pub`，或種類改變；
  - 參數被移除、改名、移動、改變型別，或新增而沒有預設值；回傳型別、`throws`、`async` 或 `unsafe` 改變；泛型參數或約束新增或改變；
  - 使用者可以寫成字面值的結構新增沒有預設值的欄位，不是 `#[non_exhaustive]` 的列舉新增變體，不是 `#[sealed]` 的 trait 新增必要項目；常數、`static` 或別名的型別改變。

  文件、`#[deprecated]`、預設值的內容、最後一個帶預設值的參數、新增的 `const`、去掉的約束與新的項目都不是不相容的；移動後仍保有公開路徑的項目也不是。無法判斷是否安全的變更視為不相容。有不相容的變更時是錯誤，錯誤會列出它們，以及可以包含它們的最低版本；`--allow-breaking` 照樣發布。無法取得已發布版本的 API 時（無法取得其原始碼，或此工具鏈無法建置它），給出警告，不作比較。兩個版本都依為主機、以預設 feature 建置的樣子比較。
- `nabi compat [--against <version>]` 只作比較：清單的 `version` 已發布時與它比較，否則與低於它的最新版本比較。有不相容的變更，且清單的 `version` 是所比較版本的更新時，以 1 結束。`--format json` 為每個變更輸出一筆 `change` 記錄，最後輸出 `summary`。
- 套件位於 `source` 儲存庫的根部；有 `path` 時位於儲存庫的該目錄。`path` 是相對路徑，以 `/` 分隔，不含空名稱、`.`、`..`、`\` 或 `:`（`path: "pkgs/json"`，寫在 `source` 之後）；讀取端拒絕其他值（`` `path` "../json" is not a directory in the repository: .. ``）。`tree` 是該提交中套件目錄的 git tree 雜湊，在 checkout 之後驗證；不認識 `path` 的讀取端會在這項驗證失敗，而不會建置別的目錄。
- 版本發布時，登錄庫保存該提交中套件目錄的 gzip 壓縮 tar（`git archive`，有 `path` 時為 `<commit>:<path>` 的，每個路徑都位於 `<name>-<version>/` 之下），在 `<api>/api/v1/packages/<name>/<version>/download` 提供它，並在 `tree` 之後把其 SHA-256 寫成 `archive`；`nabi publish` 絕不送出 `archive`。不是 64 個小寫十六進位數字的值被讀取為不存在。
- 登錄庫套件依序來自：對預設索引而言，工具鏈自己的複本（官方套件，見下文）；快取中已有的其提交的 git checkout；其封存檔（有給出 `archive` 時），來自 `cache/registry/src/<sha256>/`，或從索引之 `config.nabion` 的 `api` 下載（`Downloading <name> <version>`）；其 git `source`。SHA-256 不是 `archive` 的下載是錯誤（`` package `num` 1.2.0: <url> has SHA-256 .., but the index says ..; the archive or the index is damaged .. ``），建置停止。取得不到封存檔（沒有保存、無法連線、沒有 `api`，或 `--offline` 而快取中沒有）是一則附註，改為擷取 git 原始碼。有封存檔時，既不需要 git，也不需要套件的儲存庫；無論哪種方式，鎖定檔都釘選相同的提交與 tree。

### 解析

- 對一個套件的每項需求都算數：所選的版本滿足所有需求。套件依其第一次被要求的順序挑選，每個都先嘗試鎖定檔中釘選的版本（只要它滿足每項需求就保留，即使之後被撤回），然後由高到低嘗試未撤回的版本。當某個選擇讓某個套件沒有滿足其需求的版本時，搜尋會回溯，並嘗試在它之前挑選之套件的下一個版本，因此一個相依者的 `>=0.1` 與另一個相依者的 `^0.1` 會解析為最高的 `0.1.x`。
- 新的選擇（以及不帶需求的 `nabi add`）會略過其 `nabi_version` 不接受正在執行之 `nabi`（[9.10.6 相容性](#相容性)），或 `nabi` 無法讀取的項目。當這樣隱藏了最高的相符版本時，一則附註會指出該版本、它所需要的工具鏈（`` package `num` 2.0.0 needs nabi 0.2.1 or a later 0.2.x (this is nabi 0.1.5) ``）、如何使用它（`nabi +0.2.1 ..`，或釘選該工具鏈）以及改為選擇的版本；當沒有其他版本相符時，錯誤會把該附註作為說明。鎖定檔中釘選的版本無論如何都會保留。
- 對預設索引，工具鏈所攜帶的版本（官方套件，見下文）在鎖定檔中釘選的版本之後、其他版本之前嘗試：`^0.2` 會挑選攜帶的 `0.2.0` 而不是索引中的 `0.2.5`。它們的行不需要索引，因此當搜尋中的每個套件都有攜帶且沒有快取的索引時，不會擷取任何索引；當攜帶的版本讓某項需求無法滿足時，會擷取索引並重新進行搜尋。`nabi update` 由高到低嘗試各版本，不論是否有攜帶。
- 在一個相依圖中，一個名稱就是一個版本。間接相依套件遵循索引項目的 `deps`。路徑與 git 套件是固定的：它們的登錄庫需求與根的需求一樣算數。
- 當沒有任何一組版本可行時，錯誤會指出一個沒有任何版本能滿足其需求的套件、每項需求及其要求者（`` `^2` (required by `a` 1.4.0) ``）、索引中有的版本、每個提出要求的套件如何進入建置（`` `a` 1.4.0: the root package requires `a` `^1.0` ``），以及是否嘗試過它們的其他版本。其說明會指出該寫什麼：滿足其他需求的該套件版本（`` change the root package's to it, `"b": "^2.3.0"` ``），或與它們相容的提出要求之套件的版本（`` change the root package's requirement on it, `"c": "^0.4.0"` ``），否則放寬其中一項需求。沒有任何版本能滿足的單一需求是單純的「no version of package .. matches ..」錯誤。搜尋在 100000 次選擇之後放棄，並建議釘選主要的相依套件。
- 鎖定檔會對照索引檢查。若某個被釘選之版本的 `rev` 已改變，就是「run `nabi update`」錯誤。
- `--offline` 使用快取的索引，並遵守 `--locked`。其原始碼兩個快取中都沒有的版本（沒有 git checkout，也沒有封存檔）是錯誤（`` package `json` 0.2.5 is not in the cache, and --offline is set: run the command once without --offline; `nabi component add packages` (or `update`) keeps the official packages for offline use ``）；後半段只針對官方套件。

### 官方套件

Nabi 專案所發布的套件在索引中標示為 `official: true`（由登錄庫寫入）。程式碼可以不先新增就使用它：當對套件或指令碼執行 `build`、`run`、`check`、`test` 或 `bench` 時，發現某個作為路徑根使用的名稱（`use json::parse;`、`use json;`、`use json as j;`、`json::parse(s)`）不是該套件或指令碼的相依套件（建置中另一個套件所相依的不算），程式碼本身也沒有宣告它（模組、項目、匯入、繫結），而預設索引表示該名稱是官方的（依其最新版本的行，即未撤回的最高版本；查找名稱時 `_` 與 `-` 視為相同，因此 `nabi_syntax::..` 就是 `nabi-syntax`，以其索引名稱新增），`nabi` 會：

- 挑選工具鏈所攜帶的版本（見下文），否則挑選這個工具鏈能建置的最高未撤回版本（其 `nabi_version` 接受這個工具鏈），並把 `"<name>": "^<major>.<minor>"`（低於 0.1 時為 `^<version>`）寫進套件的 `nabi.nabion`（工作區成員自己的；指令碼的 `//! nabion` 區塊，缺少時會建立），解析並更新 `nabi.lock`，印出 `Added <name> ^x.y (official)`，然後繼續執行該指令；
- 對工具鏈所攜帶的套件，不讀取任何索引；否則讀取快取的索引，只有在沒有快取時才擷取它（擷取失敗，或 `--offline` 而沒有快取時，不會新增任何東西）；
- 有 `--locked` 或 `--frozen` 時（在錯誤中以其名稱指出），或 `CI` 設為非空值時，絕不編輯清單：`` `json` is an official package the code uses, but it is not in nabi.nabion, and --locked never changes it; add it: `nabi add json` ``；
- 離線且兩個快取中都沒有該套件時：`` .. it is not in the cache and --offline is set: run `nabi add json` online, or keep the official packages for offline use with `nabi component add packages` ``。

根 `std`、`core`、`bare`、`nabi`、`pkg`、`sup`、`crate`、`super`、`self` 以及首字母大寫的名稱絕不是套件。不是官方的名稱保留編譯器的錯誤（`` `geom` is not a dependency of this package: add it to nabi.nabion (`nabi add geom`) ``）。REPL 與 Jupyter 核心絕不為儲存格新增套件：它們啟動時工作階段中已帶有官方套件（`--packages`，[`nabi repl`](#nabi-repl終端機-repl)），指名工作階段未包含之套件的儲存格是錯誤（`` `units` is not in this session; `:add units` adds it ``）。語言伺服器絕不編輯清單：它提供 `nabi add <name>` 快速修正（9.9.13）。

### `nabi component`

```
nabi component list
nabi component add packages [--bundle <dir>]
nabi component add codegen-llvm [--from <file>]
nabi component update [packages | codegen-llvm]
nabi component remove packages | codegen-llvm
```

`packages` 是預設索引中每個官方套件、這個工具鏈能建置（其 `nabi_version` 接受這個工具鏈）之最高未撤回版本的登錄庫封存檔（9.10.4a 索引格式）。

- 發行版工具鏈會攜帶它（發行，9.10.6）：`bin/` 旁邊的 `lib/nabi/packages/` 在 `index` 中容納那些版本的索引行（每行一個，與索引檔案相同），並在 `src/<sha256>/` 中容納解開後的每個封存檔。除了 `remove` 之外，沒有任何東西會寫入那裡；解析對預設索引先讀取它（解析，見上文），而其各行指名的提交與 tree 與索引相同，因此鎖定檔與下載所產生的相同。
- `add` 擷取索引，並把每個封存檔下載到 `cache/registry/src/<sha256>/`，對照該行的 `archive` 檢查（`Downloading json 0.2.0` ..，然後是 `Added component packages (<n> official packages)`），並把它們記錄在 `$NABI_HOME/components.nabion` 中；元件已新增或由工具鏈攜帶時，再次 `add` 是一則提示 `update` 的附註。`--bundle <dir>` 則把它們作為工具鏈的 `lib/nabi/packages` 寫到 `<dir>`（取代它），與發行版建置的做法相同（`Bundled <n> official packages into <dir>`）。
- `update` 重新擷取索引，並把這個工具鏈能建置的最新版本下載到快取中；工具鏈所攜帶的東西保持原樣。
- `remove` 刪除工具鏈所攜帶的東西、記錄的封存檔以及該紀錄；兩者都沒有時，是錯誤。
- `list` 顯示每個元件以及它是否已新增：`added: <n> package(s) with the toolchain`，當 `add` / `update` 也下載了一些時，加上 `, <m> downloaded`。

沒有 `archive` 的版本是一則附註，在使用時從 git 擷取。對 `add` 與 `update` 使用 `--offline` 是錯誤；其他名稱是錯誤，錯誤訊息會列出各元件。不帶名稱的 `update` 會更新所有已加入的元件。

`codegen-llvm` 是 LLVM 程式碼產生器 `nabic-codegen-llvm`，由 `-C codegen-backend=llvm` 執行（[8.11.13](../008-abi/811-backend-contract.md#81113-separately-installed-code-generators)）。工具鏈封存檔不包含它；它是獨立的發行資產，依工具鏈版本與主機提供（發行，9.10.6）。

- `add` 下載執行中工具鏈版本的 `<dist>/download/v<version>/nabic-codegen-llvm-<version>-<triple>.tar.xz`（Windows 為 `.zip`），依 `nabi toolchain install` 檢查下載之工具鏈的方式檢查它，並把其中的 `bin/` 放進工具鏈的 `bin/`，即 `nabic` 旁邊（`Added component codegen-llvm (<bin>)`）。`--from <file>` 接受事先下載的封存檔，依 `nabi toolchain install --from` 的方式檢查。元件的 `--version` 必須寫明工具鏈的版本與一個 LLVM。放入的檔案記錄在工具鏈的 `lib/nabi/components.nabion` 中（`Components { codegen_llvm: ["bin/nabic-codegen-llvm"] }`）；已有記錄時再次 `add` 是一則附註，指向 `update`。
- `update` 重新下載它；尚未加入時是錯誤，指向 `add`。
- `remove` 刪除記錄的檔案與記錄；尚未加入時是錯誤。
- `list` 顯示 `added: LLVM <version>`，即其 `--version` 寫明的 LLVM。

對不帶 `--from` 的 `add` 與 `update` 使用 `--offline` 是錯誤。移除工具鏈時元件隨之移除。

元件只會填入快取：版本仍由清單與鎖定檔挑選。釘選了工具鏈與快取都沒有之版本的鎖定檔，在線上時會下載它，離線時則是上述錯誤。

### `nabi search` / `publish` / `yank` / `login` / `logout`

```
nabi search [--native] [--registry <url>] <query>..
nabi login [--registry <url>] [<token>]
nabi logout [--registry <url> | --all]
nabi publish [--dry-run] [--registry <url> | --index-dir <checkout>]
nabi yank [--native] <name>@<version> [--undo] [--message <why>] [--registry <url> | --index-dir <checkout>]
```

- `search` 把查詢中的詞（所有引數中的詞，以空格連接）送給登錄庫的搜尋 API（`GET <api>/api/v1/search`，見下），並依其順序為它列出的每個套件印出一行：`<name> <version> - <description>`（描述為空時為 `<name> <version>`）。登錄庫列出名稱、描述或關鍵字包含每個詞的套件，不分大小寫，`-` 與 `_` 視為相同：名稱包含每個詞的在前，其餘在後，各自依名稱排序，最多 100 個。`--native` 送出 `native=1`，並只印出原生套件。查詢最多 16 個詞、256 位元組；超出時在送出前即為錯誤（`` the query has 17 words, and a search takes at most 16: keep the words that matter, as `nabi search json parser` ``）。400、429 或 503 會連同登錄庫的訊息一起回報；429 與 503 的錯誤會提示稍後再執行 `nabi search` 或使用 `--offline`。無法連上 API 時的錯誤會提到 `--offline`。
- 索引未指定 API、登錄庫沒有搜尋 API（404）或在 `--offline` 下時，`search` 只比對索引（`--registry <url>`，否則為預設索引）中的名稱：每個詞都要包含，不分大小寫，`-` 與 `_` 視為相同，依名稱排序。此時描述來自 `GET <api>/api/v1/packages/<name>`（`/api/v1/native/<name>`）中最新版本的 `meta.description`；在 `--offline` 下，以及 API 沒有描述或沒有回應時，會省略描述。
- `publish` 進行發布（與 `cargo publish` 相同）；`publish --dry-run` 是試執行。帶有 `publish: false` 的套件會被拒絕，錯誤訊息會指出要移除的那一行。readme（9.10.3）必須存在。它要求套件目錄中的變更都已提交（儲存庫其他位置的變更不算），以及 `src/lib.nabi`、`src/main.nabi` 或兩者。其 `js` 模組（9.10.3）必須已在 HEAD 提交，且沒有被 `include` / `exclude` 排除：錯誤訊息會指出是哪一種（`` the JS module `js/web.mjs` is not committed (is it in .gitignore?) ``）。位於儲存庫根部之下的套件以其目錄作為 `path` 發布（見上文索引格式）。只有 `src/main.nabi` 的套件是程式：`nabi install` 會建置它，它不能作為相依套件。一般的路徑相依套件以其 `version:` 需求發布，沒有時會被拒絕（`` dependency `linalg` is a path: .. add the version it needs, published from that path: `Dep::path("../linalg", version: "^0.1")` ``）；一般的 git 相依套件會被拒絕，沒有 `version:` 的路徑 / git 開發用相依套件會被捨棄。它會檢查與相同版本的衝突，以及與在 `-` / `_` 與大小寫折疊下相同之名稱的衝突。已以不同拼法被擁有的名稱會被拒絕。沒有 `--index-dir` 的試執行只會印出項目；有 `--index-dir` 時也會對照該 checkout 檢查。項目的來源是所設定之 git remote `origin` 的 url（在 `insteadOf` 改寫之前）；它必須是 `https://`，`http://127.0.0.1` 與 `http://localhost` 除外。
- 沒有 `--dry-run` 時，`publish` 新增項目：有 `--index-dir` 時，作為該 checkout 中的一個提交`Publish <name> <version>`（不推送）；沒有時，經由 `--registry <url>` 所指名之索引的登錄庫 API，否則經由預設登錄庫的（「哪一個索引」），由它把項目加入索引。`--index-dir` 與 `--registry` 不能同時使用。用戶端絕不會自己寫入索引儲存庫。
- `yank` 為該版本設定（或以 `--undo` 清除）`yanked`：有 `--index-dir` 時，作為該 checkout 中的一個提交；否則經由 `--registry <url>` 所指名之索引的登錄庫 API，否則經由預設登錄庫的。
- `--commit`（`publish`）、`--index`（`publish` 與 `yank`）與 `--vers`（`yank`）是錯誤，錯誤訊息會指出應寫的形式：單純的 `publish`、`--index-dir <dir>` 與 `yank <name>@<version>`。
- `yank --message <why>` 說明原因（最多 512 位元組）；登錄庫保存並顯示它。它只能搭配撤回：搭配 `--undo`，或搭配 `--index-dir`（checkout 沒有可以放它的地方），是錯誤。
- 登錄庫 API 位於索引之 `config.nabion` 的 `api`。請求帶有 `Authorization: Bearer <token>`，主體是單行 NABION（`application/nabion; charset=utf-8`）：
  - `GET <api>/api/v1/me` → `Me { login: "..", publish: <bool> }`
  - `POST <api>/api/v1/publish`，主體 `Publish { entry: <index line>, meta: { .. } }`（該行是 `Package { .. }` / `Native { .. }`）→ `Published { name, version, file, warnings: ["..", ..] }`；`nabi` 印出每則警告。
  - `POST <api>/api/v1/yank`，主體 `Yank { name, version, undo: <bool>, native: <bool>, message: ".." }`（`message` 只在有時寫入）→ `Yanked { name, version, yanked }`
  - `GET <api>/api/v1/packages/<name>` 與 `/api/v1/native/<name>`，不需權杖 → `Package { name, native, owners, orgs, versions: [Version { version, yanked, meta, yank_message, has_readme, downloads, published_by, yanked_by, unyanked_by }, ..] }`，其中 `owners`（帳號）與 `orgs`（組織與團隊）是 `Owner { login: ".." }` 的清單；`GET <api>/api/v1/packages/<name>/<version>/readme` → 以 markdown 表示的 README。
  - `GET <api>/api/v1/search?q=<words>[&native=1]`，不需權杖，`q` 以空格分隔各詞並經 URL 編碼 → JSON `[{ "name": "..", "version": "..", "description": "..", "keywords": ["..", ..], "native": <bool> }, ..]`：最多 100 個套件，順序即 `search` 印出的順序；`version` 是登錄庫顯示的最新版本，可能是預發行版本；`native=1` 時也包括原生套件。其錯誤為 JSON `{ "message": ".." }`：`q` 為空、超過 256 位元組或多於 16 個詞時為 400；`GET` 以外的方法為 405；觸發請求限制時為 429（帶 `Retry-After`）；登錄庫正在建立套件清單時為 503；伺服器錯誤為 500。
  - `POST <api>/api/v1/owners`，本文 `Owner { package: "<name>", login: "<login>" }` → 帳號為 `Invited { .. }`（接受之後才擁有該套件），否則為 `Added { .. }`；`POST <api>/api/v1/owners/remove`，本文相同 → `Removed { .. }`；`POST <api>/api/v1/owners/accept`，本文 `Owner { package: "<name>" }` → `Accepted { .. }`。`nabi` 只讀取回應紀錄的名稱。

  失敗是帶有 `Error { message: ".." }` 的 4xx / 5xx 狀態，`nabi` 會回報其訊息；401 表示權杖無效。`nabi` 會略過它不認識的回覆欄位。
- `meta` 容納描述套件、不參與解析的內容，來自清單（9.10.3）與套件。沒有值的欄位會被省略。

  | 欄位                                                                                                                                                                                                            | 來源                                                                          |
  | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
  | `description`、`license`、`license_file`、`authors`、`homepage`、`documentation`、`repository`、`readme`（路徑）、`keywords`、`categories`、`include`、`exclude`、`publish`、`metadata`、`links`、`default_run` | 清單中同名的欄位                                                              |
  | `has_lib`                                                                                                                                                                                                       | 套件是否有 `src/lib.nabi`                                                     |
  | `bin_names`                                                                                                                                                                                                     | 其執行檔：有 `src/main.nabi` 時為 `[<name>]`，否則為 `[]`                     |
  | `readme_content`                                                                                                                                                                                                | readme 的文字（9.10.3），最多 524288 位元組；更長的在 `nabi publish` 時是錯誤 |
  | `size`                                                                                                                                                                                                          | 打包大小：套件所容納之 HEAD 檔案的位元組數（`include` / `exclude`，9.10.3）   |

  `nabi` 不認識的清單欄位會依寫出的樣子放在 `meta` 中送出，讓較新的登錄庫可以儲存它們。對 `publish --native`，`meta` 是該檔案的 `description`、`license` 與 `repository`。
- 登錄庫 API 需要權杖；`--index-dir` checkout 不需要。預設登錄庫的權杖是有設定且非空時的 `NABI_REGISTRY_TOKEN`，否則是 `nabi login` 所儲存的權杖。對其他索引，是 `nabi login --registry <url>` 所儲存的權杖；`NABI_REGISTRY_TOKEN` 絕不會送到那裡（有設定時，會警告一次：``NABI_REGISTRY_TOKEN goes only to https://github.com/nabi-lang/packages-index; for <url> run `nabi login --registry <url>` ``）。沒有權杖時，是錯誤「run `nabi login` first」（對其他索引是 ``run `nabi login --registry <url>` first``）。
- `nabi login` 接受一個登錄庫帳號權杖，在網站上建立（`<api>/me`，以 GitHub 登入；目前只有登錄庫的維護者能建立）。省略權杖時，會從標準輸入讀取，不回顯（按 Ctrl-C 時會恢復回顯）。`login` 會詢問 `/api/v1/me`：它拒絕 API 不接受的權杖，以及其 `publish` 為 false 的帳號（「this account cannot publish yet: publishing is open to the registry's maintainers only」），不儲存任何東西。否則它把該索引（`--registry <url>`，否則為預設登錄庫）的權杖以 `Tokens { tokens: { "<index url>": "<token>" } }` 儲存在 `$NABI_HOME/tokens.nabion` 中（鍵不帶結尾的 `/`；已有的欄位與其他索引會保留），並印出`Logged in as <login>`。權杖只會送到它自己之索引的登錄庫 API。
- `tokens.nabion` 是唯一的權杖檔案。
- 在 Unix 上，`tokens.nabion` 以模式 0600 寫入。在 Windows 上，它取得位於使用者設定檔之下的 `$NABI_HOME` 的預設權限。
- `nabi logout` 從 `tokens.nabion` 移除預設登錄庫的權杖；`--registry <url>` 移除該索引的項目；`--all` 移除每個權杖。
- 權杖只經由 `curl` 的標準輸入交給它：絕不出現在命令列或環境中，也絕不被印出（錯誤顯示 `***`）。

### `nabi owner`：套件擁有者

```
nabi owner [<name>] [--list] [--registry <url>]
nabi owner [<name>] [--add <login>].. [--remove <login>].. [--registry <url>]
nabi owner [<name>] --accept [--registry <url>]
```

登錄庫套件的擁有者是可以發布與撤回它的帳號，以及擁有它的組織與團隊。`nabi owner` 經由預設登錄庫，或 `--registry <url>` 所指名之索引的登錄庫 API（見上文）列出或變更擁有者。

- `<name>` 是套件；省略時為目前套件之 `nabi.nabion` 的 `name`（沒有時：`` name the package: `nabi owner <name>` ``）。含有 ASCII 字母、數字、`-` 與 `_` 以外字元的名稱是錯誤。
- `--list`（`-l`）是預設行為：不帶權杖詢問 `GET <api>/api/v1/packages/<name>`，每行印出一個帳號的 login，接著將每個組織或團隊印為 `<login> (organisation)`。一個都沒有時，一則提示說明該套件由登錄庫的管理員管理。
- `--add <login>`（`-a`）與 `--remove <login>`（`-r`）可以重複，也可以一起使用；先依序執行加入，再執行移除。`<login>` 是帳號、組織 `<org>` 或團隊 `<org>/<team>`。帳號會被邀請（`` Invited bob to own num; they own it once they accept (`nabi owner num --accept`) ``），接受之後才擁有該套件；組織或團隊會立即加入（`Added nabi-lang/core as an owner of num`）。移除時印出 `Removed bob from the owners of num`。
- `--accept` 接受權杖所屬帳號收到的邀請（`Accepted the invitation to own num`）。
- `--list`、`--add` / `--remove` 與 `--accept` 最多只能給一種；多給是錯誤。變更需要登錄庫權杖，與 `nabi publish` 相同（`NABI_REGISTRY_TOKEN` 或 `nabi login`），且權杖須具有 owners 範圍。`--offline` 是錯誤（`` `nabi owner` asks the registry API; drop `--offline` ``）。

```
nabi owner num                 # who owns num
nabi owner num --add alice     # invite alice
nabi owner num --remove bob
nabi owner num --accept        # accept an invitation
```

## 9.10.4b. 原生套件

原生套件是每個目標三元組一個的預先建置封存檔，加上一個值：

```nabion
Native {
    name: "png", version: "1.6.43",
    deps: { "zlib": Dep::native("^1.3") },
    targets: {
        "x86_64-unknown-linux-gnu": Artifact {
            url: "https://example.com/png-1.6.43-x86_64-linux.tar.gz",
            sha256: "<64 hex>",
            links: { "png16": "static" },
            runtime: [],
        },
    },
    yanked: false,
}
```

該值是一行索引行，或是供 `Dep::native(url:, sha256:)` 使用的檔案，其產出物 url 可以相對於該檔案。`nabi publish --native` 所讀取的檔案也可以有 `description`、`license` 與 `repository`；它們放在 `meta` 中送到登錄庫 API，不會放進索引行。

- 封存檔（任何 tar 可讀取的格式）容納 `lib/`：`lib<n>.a`、`lib<n>.dylib` / `lib<n>.so`、Windows 的 `<n>.lib`（靜態或匯入函式庫）。它也容納 `runtime` 檔案與授權檔案。其中的任何東西都不會被執行。
- 雜湊是必要的。封存檔在解開之前會被檢查，若含有絕對路徑或 `..` 路徑、離開它的連結，或缺少所指名的函式庫或 runtime 檔案，就會被拒絕。
- 在 Apple 目標上，runtime dylib 必須有 `@rpath/` 的 install name。
- 建置使用目標三元組的產出物；缺少時是錯誤，錯誤訊息會列出它所擁有的三元組。
- `nabi` 傳給 `nabic` `-L <archive>/lib`、每個連結一個 `-l kind=name`，以及每個 runtime 檔案一個 `--native-runtime`，相依者在相依套件之前。

```
nabi add --native <name>[@<req>]
nabi remove --native <name>
nabi search --native <query>
nabi publish --native <file> [--dry-run] [--registry <url> | --index-dir <dir>]
nabi yank --native <name>@<version> [--undo] [--registry <url> | --index-dir <dir>]
```

`publish --native` 會擷取並檢查每個目標，並要求絕對 url、授權檔案，以及只來自索引的相依套件。發布它以及 `yank --native` 遵循登錄庫套件的規則：`--index-dir` checkout，否則是帶有權杖的登錄庫 API（`Yank` 中的 `native: true`）。

- 在 ELF 目標上，runtime 函式庫的 soname 必須等於其檔案名稱。對 `-musl` 目標的 `dylib` 連結是錯誤。
- `repl` / `jupyter` 會載入原生套件：共用函式庫經由系統載入器，靜態封存檔則連結進工作階段。`check` / `lint` / `doc` 不連結任何東西。
- 執行檔旁邊的複本是建置輸出。

### 系統函式庫與 framework

```nabion
native: {
    "z": Dep::system(pkg_config: "zlib", brew: "zlib", vcpkg: "zlib", apt: "zlib1g-dev"),
    "png": Dep::system(pkg_config: "libpng16", libs: ["png16"], static: true),
    "Metal": Dep::framework(),
}
```

`Dep::system` 指名安裝在機器上的 C 函式庫。其所有引數都是選用的具名引數：`pkg_config`（`.pc` 模組；預設為鍵）、`brew`（Homebrew formula）、`vcpkg`（vcpkg port）、`apt`（錯誤訊息告訴 Linux 使用者要安裝的套件）、`libs`（沒有 `.pc` 檔案說明時要連結的東西；預設為鍵），以及 `static: true`（連結靜態封存檔，連同 `.pc` 檔案的 private 部分）。每次建置都依下列順序尋找它，不執行任何程式：

1. pkg-config `.pc` 檔案，在程式內部讀取：`PKG_CONFIG_PATH`，然後是有設定時的 `PKG_CONFIG_LIBDIR`，否則為目標的 multiarch 目錄（`/usr/lib/x86_64-linux-gnu/pkgconfig`……）、`/usr/local/lib/pkgconfig`、`/usr/local/share/pkgconfig`、`/usr/lib64/pkgconfig`、`/usr/lib/pkgconfig`、`/usr/share/pkgconfig`，在 macOS 上還有 Homebrew 的 `lib/pkgconfig`。會追蹤變數（`${prefix}`、`${pcfiledir}`）與 `Requires`（有 `static` 時還有 `Requires.private` 與 `Libs.private`）；`PKG_CONFIG_SYSROOT_DIR` 會加在它們所給出的路徑之前。
2. Homebrew，在 macOS 上（或設定了 `HOMEBREW_PREFIX` 時）：`$HOMEBREW_PREFIX/opt/<formula>`（預設 `/opt/homebrew`），其自己的 `.pc` 檔案，否則為其 `lib/` 與 `include/`。
3. vcpkg，設定了 `VCPKG_ROOT`（或 `VCPKG_INSTALLATION_ROOT`）時：`installed/<triplet>`，triplet 取自目標（`x64-windows`、`arm64-windows`、`static` 時為 `x64-windows-static`、`x64-linux`、`arm64-osx`……），除非 `VCPKG_DEFAULT_TRIPLET` 指名了一個；在 Windows 上，其 `bin/` 中的 DLL 會放到執行檔旁邊。
4. macOS SDK 自己的函式庫（`usr/lib/lib<name>.tbd`：`z`、`sqlite3`……）。

交叉建置只在目標的檔案所在之處尋找：`PKG_CONFIG_PATH`、`PKG_CONFIG_LIBDIR`、目標的 multiarch 目錄，以及有 `PKG_CONFIG_SYSROOT_DIR` 時該 sysroot 的預設目錄；絕不會找主機的 Homebrew。`nabi` 把它找到的東西以 `-L` 與 `-l` 傳入；標頭檔目錄交給 `c` 原始碼。找不到時是錯誤，錯誤訊息會指出它找過的地方以及主機的安裝指令：`` system library `png` (pkg-config `libpng16`) not found for x86_64-unknown-linux-gnu (looked in pkg-config (libpng16.pc)): install it with `sudo apt install libpng-dev` (or your distribution's package of it), or set PKG_CONFIG_PATH to the directory holding libpng16.pc ``（在 macOS 上為 `brew install`，在 Windows 上為 `vcpkg install <port>:<triplet>`）。

`Dep::framework()` 除 `target:` 外不接受任何引數：鍵就是 framework 的名稱（`Foundation`，保持 Apple 的拼法），以 `#[link(name = "Foundation", kind = "framework")]` 的方式連結（[5.9.9](../005-modules/509-extern-block.md#599-linklibname指名函式庫)）。對 Apple 以外之目標的建置會省略它。

圖中每個套件的系統函式庫都會被連結，每個名稱一個；登錄庫套件的系統函式庫來自其 `nabi.nabion`（索引行中沒有）。它們不在 `nabi.lock` 中：它們就是機器所擁有的東西。

## 9.10.4c. feature

套件在 `features` 中宣告 feature，即一個從 feature 名稱對應到該 feature 所啟用之東西清單的字典。名稱是 `[a-z0-9][a-z0-9_-]*`，以字詞說明它們是什麼（`http1`、`http2`、`tls`）。每個項目是下列其中之一：

| 項目       | 啟用                                                          |
| ---------- | ------------------------------------------------------------- |
| `<f>`      | 這個套件的 feature `f`                                        |
| `dep:<d>`  | 選用的相依套件 `d`                                            |
| `<d>/<f>`  | 相依套件 `d` 的 feature `f`，若 `d` 是選用的，也啟用 `d` 本身 |
| `<d>?/<f>` | 選用相依套件 `d` 的 feature `f`，只在有其他東西啟用 `d` 時    |

- `default` 是一個一般的 feature，除非被關閉，否則是開啟的：對正在建置的套件是 `--no-default-features`，對相依套件是 `default_features: false`。
- 選用的相依套件（`optional: true`）只在某個已啟用之 feature 的 `dep:<d>` 或 `<d>/<f>` 項目啟用它時才會在建置中。沒有以其名稱命名的隱含 feature，沒有任何項目啟用它是錯誤。
- 若項目指名了套件沒有的 feature 或（`deps` 的）相依套件、若 `dep:` 或 `?` 指名了非選用的相依套件，或若 feature 形成循環，則是錯誤。診斷顯示 `file:line:col`。要求相依套件提供它沒有的 feature 是錯誤。
- 解析：鎖定檔涵蓋整個圖。接著建置從根套件的 feature（除非被關閉否則為 `default`、`--features`，或有 `--all-features` 時為每個 feature）開始，追蹤每個已啟用的相依套件，連同它對該相依套件要求的 feature 加上其 `default`。feature 是累加且統一的：每個套件在整個圖中只有一組 feature。根的 `dev_deps` 以及它們所要求的 feature 只在 `test` / `bench` 時算數。結果不取決於任何東西的順序。
- `--features` 接受根的 feature 名稱，以及其直接相依套件的 `<dep>/<f>`。
- 每個套件都恰好以其已啟用之 feature 的 `cfg(feature = "<f>")` 編譯（[6.3.6](../006-meta-system/603-cfg.md#636-參數的來源)）。原生套件沒有 feature。
- 指令碼的 ```` ```nabion ```` 區塊沒有 `features`（9.10.7）。

## 9.10.5. 環境

環境取代 conda / venv。沒有啟用步驟。

- 套件（含有 `src/main.nabi`、`src/lib.nabi` 或 `nabi.nabion` 的目錄）使用它自己之 `nabi.nabion` 的相依套件，而不使用其他任何東西；它絕不會看到安裝到環境中的函式庫。指令碼也不會。作用於套件的指令搭配 `--env` 是錯誤。
- 具名環境把 `nabi.nabion`、`nabi.lock` 與 `target/` 保存在 `$NABI_HOME/envs/<name>/` 中。其 `deps` 是以 `nabi install` 安裝的函式庫（[9.10.5a](#9105a-nabi-install--nabi-uninstall)），供 REPL 與 Jupyter 使用；只有 `nabi install` / `nabi uninstall` 與 `nabi env import` 會改變它們。其中的路徑相依套件是絕對路徑。已安裝的函式庫會預先建置到其 `target/` 中。
- 在套件之外使用的環境（REPL、Jupyter、語言伺服器、`nabi install`）依 `--env <name>` > `NABI_ENV` > `nabi env use`（`$NABI_HOME/envs/.current`）> `default` 的順序選擇；`default` 由第一次對它執行的 `nabi install` 建立。在套件內，不帶路徑的 `nabi repl` / `jupyter` / `lsp` 使用該套件，搭配 `--env` 時則使用該環境。
- 環境名稱由 ASCII 字母、數字、`_`、`-` 與 `.` 組成，不以 `.` 開頭，最多 64 個字元，且不是 Windows 裝置名稱（`con`、`nul.txt`……）。`nabi env create` 會拒絕另一個環境以不同大小寫擁有的名稱（`Foo` 與 `foo` 並存）：Windows 與 macOS 把它們視為同一個目錄。
- 名稱的每個來源（`--env`、`NABI_ENV`、`nabi env use` 檔案、`nabi env` 的引數）都會被檢查。帶有分隔符號（`/`、`\`、`:`）、`.` 或 `..` 的名稱在任何地方都是錯誤（`` `../p` is a path, not an environment name; use a name from `nabi env list`, e.g. `default` ``）。`nabi env create` 會拒絕的其他任何名稱也是錯誤，除非該環境存在（其目錄是手動建立的）：此時是警告，指令繼續執行。`nabi jupyter install --env <name>` 要求該環境存在，`default` 除外。
- `nabi env use` 把名稱寫到 `$NABI_HOME/envs/.current`。只讀取第一行。對所選環境執行 `nabi env remove` 會移除該檔案，因此就沒有選擇。

### 相依套件從哪裡來

| 編譯為                    | 相依套件                                                       | 鎖定檔                           | 預先建置到                         |
| ------------------------- | -------------------------------------------------------------- | -------------------------------- | ---------------------------------- |
| 套件                      | 其 `nabi.nabion` 的 `deps`（test / bench 時為 `dev_deps`）     | `<package>/nabi.lock`            | `<package>/target/<profile>/deps/` |
| 指令碼                    | 它以及其 `mod` 所載入之檔案的 `//! nabion` 區塊合併後的 `deps` | `cache/scripts/<hash>/nabi.lock` | `cache/scripts/<hash>/target/`     |
| 套件之外的 REPL / Jupyter | 作用中環境的已安裝函式庫                                       | 該環境的                         | 該環境的 `target/`                 |

```
nabi env create <name>
nabi env list                      # marks the current environment with * and (active); with none, says how to make one
nabi env remove <name>
nabi env use <name>                # changes the default environment outside projects
nabi env export <name> <dir>       # writes nabi.nabion / nabi.lock to <dir>
nabi env import <name> <dir | nabi.nabion>    # creates from a project or export (relative paths made absolute)
nabi env shell [name]              # $SHELL with NABI_ENV=<name>
nabi repl --env <name>
```

REPL 中的 `:add <dep> ..` 對目前的環境執行 `nabi install <dep> ..`，或在套件的工作階段中執行 `nabi add`；然後它重新讀取相依套件，並把它們附加到工作階段。`:remove <name> ..` 以同樣方式執行 `nabi uninstall`（環境）或 `nabi remove`（套件）；先前儲存格所連結的內容仍保持載入，之後的儲存格不再看到該套件。`:deps` 以 `name version` 列出環境或套件所指名的套件，然後是只有它們使用的套件（`used by them: ..`）。工作階段把套件的封存檔連結在其所使用之套件的封存檔之後；封存檔無法連結的儲存格會以 ``cannot link <archive> into the session`` 失敗，且不會執行。

## 9.10.5a. `nabi install` / `nabi uninstall`

```
nabi install <name>[@<req>] [--registry <url>]
nabi install [<name>] --path <dir | file.nabi>
nabi install [<name>] --git <url> [--rev <rev> | --tag <tag> | --branch <branch>]
nabi install .. [--features <f,..>] [--no-default-features] [--lib | --bin] [--force]
nabi install --native <name>[@<req>] [--registry <url>]
nabi install --list
nabi uninstall [--native] <name>..
```

- 位於來源的套件會先擷取到快取中（[9.10.4](#9104-相依套件nabi-add--remove--update--deps)）。帶有 `src/main.nabi` 的套件，或指令碼檔案，是執行檔：它以 `--release` 建置，其執行檔放在 `$NABI_HOME/bin/<name>`，與 `cargo install` 相同。git 或登錄庫套件從其 checkout 的暫存複本建置；路徑套件就地建置；指令碼檔案也就地建置。`$NABI_HOME/installs.nabion`（`Package { deps: { "<name>": <source> } }`）記錄每個執行檔及其確切來源（套件寫成 `=<version>`，git 套件帶有其 `rev:`）。當套件也有 `src/lib.nabi` 時，`nabi install` 需要 `--bin` 或 `--lib`：兩者都沒有時是錯誤，錯誤訊息會指出執行檔用 `--bin`、函式庫用 `--lib`，且不會安裝任何東西。對沒有 `src/main.nabi` 的套件使用 `--bin` 是錯誤，同時使用 `--bin` 與 `--lib` 也是。
- 只有 `src/lib.nabi` 的套件，或給出 `--lib` 的任何帶有 `src/lib.nabi` 的套件，是函式庫，會與 `pip install` 一樣放進作用中的環境，供 `nabi repl`、`nabi jupyter` 與 `:add` 使用（[9.10.5](#9105-環境)）：它被寫進環境的 `nabi.nabion`（不帶需求的登錄庫套件寫成 `^<newest version>`，路徑寫成絕對路徑），解析到其 `nabi.lock` 中，並預先建置到其 `target/` 中。指令碼看不到它：指令碼以 `nabi add <name> <file.nabi>` 取得函式庫；輸出行會指出這一點。若它無法建置，就不會安裝任何東西。對沒有 `src/lib.nabi` 的套件或對指令碼使用 `--lib` 是錯誤。
- `<name>` 是函式庫的頂層名稱，或執行檔的檔案名稱。省略時，它是套件的 `name`，否則是目錄名稱（路徑）、去掉 `.git` 的儲存庫名稱（git）或檔案主檔名（指令碼）。它遵循 [9.10.3](#9103-nabinabion--nabilock) 的命名規則。
- `--features` / `--no-default-features` 放進函式庫的 `Dep`，或交給執行檔的建置；`--dev` / `--optional` 是錯誤。`--native` 把原生套件加入環境的 `native`（[9.10.4b](#9104b-原生套件)）。
- 代理程式 `nabi`、`nabic`、`nabicc`、`nabils`（[9.10.6](#9106-toolchain)）絕不會被取代，`$NABI_HOME/bin` 中不是由 `nabi install` 放進去的檔案也不會（這是錯誤）。再次安裝執行檔時：來自相同登錄庫版本或 git 提交且 feature 相同者會被保留，不重新建置（`` `tool` 0.1.0 is installed already (<path>); to rebuild it, run `nabi install tool --force` ``），而 `--force` 會重新建置它（`Reinstalled`）；另一個版本會取代它（`Upgraded tool from 0.1.0 to 0.2.0`、`Downgraded ...`），另一個 git 提交也是（`Replaced <url> at <commit> with ...`）。來自路徑或指令碼檔案者一律重新建置，與 `cargo install --path` 相同。函式庫的安裝不變。
- `--list` 印出 ``libraries (environment `<env>`):`` 與 `executables (<bin dir>):`，各自之後依安裝順序接著 `  <name> <source>` 行。
- `nabi uninstall <name>..` 從作用中環境的函式庫中移除每一個（重新解析其鎖定檔），否則移除 `nabi install` 放在 `$NABI_HOME/bin` 中的執行檔；`--native` 從環境中移除原生套件。兩者都不是的名稱是錯誤。
- 除了 `nabi install` 之外，只有 `nabi toolchain`（工具鏈、代理程式、`config.nabion`）、`nabi login`（`tokens.nabion`）、`nabi env`（環境）以及各快取會寫入 `$NABI_HOME` 之下。

## 9.10.6. toolchain

`$NABI_HOME/bin/` 中的 `nabi` / `nabic` / `nabicc` / `nabils` 是執行作用中工具鏈之同名執行檔的代理程式（rustup 風格）。作用中的工具鏈依下列順序選擇：

1. 命令列上的 `+<version>`（`nabi +0.4 build`）
2. 環境變數 `NABI_TOOLCHAIN`
3. 所執行之指令碼區塊中的 `toolchain: "X"`（[9.10.7](#9107-單檔指令碼的行內清單)），適用於 `nabi <file>`，以及對套件之外的 `.nabi` 檔案執行的 `nabi run` / `build` / `check` / `test`（代理程式讀取該檔案的前 64 KiB）
4. 清單中的 `toolchain: "X"`（最近的 `nabi.nabion`；代理程式只讀取這個欄位，因此它不認識的欄位不影響釘選）
5. 預設值（`$NABI_HOME/config.nabion` 中的 `Config { toolchain }`）

釘選是下列其中之一：

- 一個版本或版本的前綴，比對其下的版本（`0.3` 是最高的 `0.3.*`，`0.3.1` 是 `0.3.1`）；
- 9.10.4a 中的需求（`^0.3.1`、`~0.3.1`、`=0.3.1`、`>=0.3, <0.5`），比對它所接受的最高已安裝版本；
- 工具鏈目錄名稱（`0.3.1-<triple>`），比對該目錄。

相符的最高已安裝正式版勝出；預發行版（`0.3.1-rc.1`）只在沒有正式版相符時才勝出，因此 `0.3` 會選擇 `0.3.0` 而不是 `0.3.1-rc.1`，而只安裝了候選版的系列會選擇其中最新的。確切指名預發行版的釘選（`0.3.1-rc.1`）只比對它。不屬於這些的清單釘選是警告，會說明該寫什麼（`` `toolchain: "banana"`: write a version (`0.1`), a requirement (`^0.1.0`) or a toolchain directory name ``）。若沒有任何工具鏈相符，就是錯誤，錯誤訊息會指出該釘選及其來源，以及安裝它的指令：完整版本時為 `nabi toolchain install <pin>`，否則為帶有該釘選所接受之完整版本的 `nabi toolchain install <version>`，或 `--from`。

一個系列是一個破壞性變更槽位所涵蓋的各個版本：主版本為 0 時是 `0.MINOR`（`0.1`），之後是 `MAJOR`（`1`）。只有最新的系列會得到修正與安全性版本；較舊的系列仍可下載與安裝，但不受支援。

### 相容性

工具鏈能建置其系列中較早工具鏈所建置的程式碼：在 1.0 之前，`x.y.z` 中 `y` 的改變可能破壞程式碼（`0.1.7` 到 `0.2.0`），從 1.0 起，`x` 的改變會破壞（`1.9.0` 到 `2.0.0`），而較後的 `z`（1.0 之前）或 `y`（從 1.0 起）則不會。套件的 `nabi_version`（9.10.3）遵循這個規則：`"0.1.3"` 接受 0.1.3 到最後一個 0.1.x，`"1.4.2"` 接受 1.4.2 到最後一個 1.x。預發行版的工具鏈算作其正式版（`0.1.4-dev` 算作 `0.1.4`）。

代理程式是最新已安裝工具鏈之 `nabi` 的複本：這個主機的最高版本，只有在沒有安裝正式版時才是預發行版。較新的 `nabi` 以這種方式持續執行較舊的工具鏈，因此代理程式的契約在整個 0.x 中是固定的：上述的順序，然後以相同的引數執行 `toolchains/<dir>/bin/<tool>`，設定 `NABI_HOME`，並把 `NABI_TOOLCHAIN` 設為代理程式所取下的 `+<version>`。

每個工具鏈的 `nabi` 只執行它自己的 `nabic`，即它旁邊的那一個，因此 `nabi` 與 `nabic` 之間的旗標、環境變數與檔案絕不是跨版本的契約。直接執行的 `nabi`（開發建置、套件管理器的、工具鏈的 `bin/nabi`），在 `+<version>`、`NABI_TOOLCHAIN` 或清單的 `toolchain` 指名另一個已安裝的工具鏈時，會把指令交給該工具鏈的 `nabi`：它從啟動所在的目錄以相同的引數執行它，設定 `NABI_HOME`，並以其狀態結束（在 Unix 上它取代自己；在 Windows 上它等待）。對會編譯的指令（委派給 `nabic` 的，或會編譯的工具），清單是該指令所作用之套件的清單（`nabi build ../app` 讀取 `../app/nabi.nabion`）；對其他指令則是最近的那一個。當釘選與它自己的版本相符時、當該工具鏈就是它執行所在的目錄時（以實際路徑比較），或當該工具鏈的 `nabi --version` 印出與它自己相同的行時（同一個建置），它不會交出。沒有釘選時，預設值不適用：直接執行的 `nabi` 保留該指令。`nabi toolchain`、`help`、`version`、`completions` 與 `--version` 絕不交出。被交出指令的工具鏈若又把它交回，是錯誤，錯誤訊息會指出兩個執行檔，絕不會形成迴圈。對會編譯的指令，指名了未安裝工具鏈的釘選是上述的錯誤；其他指令則繼續執行。

```
nabi toolchain list                         # marks the default with * and (default)
nabi toolchain install <version> [--from <dir | archive | url>]
nabi toolchain default [<version>]          # without an argument, prints the current default
nabi toolchain remove <version>
nabi toolchain update [<version>]
nabi toolchain clean                        # remove every installed toolchain but the default
```

- 安裝是 `$NABI_HOME/toolchains/<version>-<triple>/`，是自給自足的（[9.2.19](902-aot-pipeline.md#9219-安裝配置)）。
- `install --from` 從目錄、封存檔或其 URL 安裝；`<version>` 是工具鏈必須相符的釘選。沒有 `--from` 時，`install` 會下載一個發行版（發行，見下文）：`<version>` 是完整的版本（`0.1.0`）；其他任何東西都是錯誤，錯誤訊息會說明要寫完整版本（`` nabi toolchain install: `0.1` is not a full version; write one like `0.1.0` ``）。已安裝的工具鏈不會再次下載（`toolchain <dir> is already installed`）。它不改變預設值。
- `install` 以 `bin/nabic --version --verbose` 驗證；版本與主機必須相符。
- 第一個安裝的工具鏈成為預設值，並在那時建立 `bin/` 代理程式。
- `install`、`default`、`update`、`remove` 與 `clean` 在某個 `bin/` 代理程式缺少或不是最新工具鏈的 `nabi` 時改寫它們，否則保持不動。把較舊的工具鏈設為預設值會保留較新的代理程式；移除最新的工具鏈會讓它們變成次新的工具鏈的。
- `nabi toolchain update` 取代 `$NABI_HOME` 之下的預設工具鏈。不帶引數時，它安裝最新的發行版（`latest/download/nabi-version`），即使它位於另一個系列也是（rustup 風格）。當預設值移到另一個系列時，說明舊工具鏈仍保持安裝的附註也會說明只有最新的系列會得到修正，因此專案應當遷移，以及專案在遷移之前如何停留在舊系列：``note: nabi <old version> stays installed, but <old series> gets no more fixes; move projects to <new version>. Until a project moves it can pin <old series> (`toolchain: "<old series>"` in nabi.nabion or a script's `//! nabion` block) or run `nabi +<old series> ..` ``。帶有引數時，它安裝該發行版：引數是完整的版本（`update 0.1.1`），沒有系列選擇；其他任何東西都是錯誤，錯誤訊息會說明要寫完整版本（`` nabi toolchain update: `0.1` is not a full version; write one like `0.1.0`, or nothing for the newest release ``）。安裝的工具鏈成為預設值，當最新者改變時會改寫 `bin/` 代理程式；在 Windows 上，執行中的代理程式會在其複本取代它之前被重新命名。它下載發行版封存檔並驗證其 SHA-256（發行，見下文），在別處解開後移到定位，然後檢查代理程式能執行它；失敗時會還原先前的預設值與代理程式，並移除新的工具鏈。較早的工具鏈保持安裝。已安裝的版本會在不下載的情況下設為預設值。`nabi update` 重新解析 `nabi.lock`；`nabi toolchain update` 取代工具鏈（9.10.4）。
- 在 `nabi toolchain default <version>` 或 `nabi toolchain update` 之後，安裝程式所寫出的補全指令碼（發行，見下文）會從新的預設工具鏈的 `nabi completions` 改寫。只會改寫已存在的檔案；不會建立任何檔案，沒有 `completions` 的工具鏈會讓它們保持原樣。這不會印出任何東西；`-v` 會指出被改寫的檔案。
- 在 `nabi toolchain default <version>` 或 `nabi toolchain update` 之後，`nabi` 會在 `PATH` 上查找 `nabi`（在 Windows 上搭配每個 `PATHEXT` 副檔名）。當找到的第一個不是 `$NABI_HOME/bin/nabi`（以實際路徑比較）時，它會以該檔案及其 `--version` 所印出的版本發出警告：`warning: your shell runs <path> (nabi X) before ~/.nabi/bin/nabi; put ~/.nabi/bin first on PATH or remove the other one`。`-q` 會省略這則警告（安裝程式就是這樣執行它的）。
- `nabi --version -v`（或 `nabi version -v`）在版本行之後印出 `binary`（這個執行檔）、`toolchain`（作用中的工具鏈及其原因：命令列上的 `+`、`NABI_TOOLCHAIN`、釘選它的 `nabi.nabion`，或預設值；沒有時為 `none`）、`nabic`（在這裡執行的指令所執行的 `nabic`：它自己的，或交出時被釘選之工具鏈的）以及 `host`，每個一行 `key: value`，值對齊，形式與 `nabic --version -v`（`host: <triple>`）相同。`--format json`（`nabi version -v --format json`、`nabi --version --format=json`）則印出一個 JSON 物件：`schema`（目前是 `1`）、`version`、`line`（版本行中 `nabi ` 之後的文字），以及有 `-v` 時的那四個鍵。
- `nabi toolchain clean` 移除目前預設值以外的每個已安裝工具鏈，這是針對 `update` 所留下之較早版本的選擇性整理。專案所釘選的版本也會被移除，因此若建置需要它，請重新安裝；沒有設定預設值時是錯誤。

### 建置快取

```
nabi cache dir                              # print the toolchain's cache directory
nabi cache prune [--unused <days>] [--max-size <size>]
nabi cache clean                            # remove everything in it
```

快取是作用中工具鏈的 `lib/nabi-cache/`（[9.2.19](902-aot-pipeline.md#9219-安裝配置)）：函式快取，內含各建置所編譯的標準函式庫程式碼，以及函式庫所收集的項目（[9.2.16](902-aot-pipeline.md#9216-增量建置)）。其中的任何東西都不是必要的；建置會重新計算缺少的東西。

- `prune` 移除 `--unused` 天內（預設 30，即各建置每天自行移除一次的天數）沒有任何建置讀取過的項目（函式快取與函式庫階段的），然後移除最久沒有被讀取的項目，直到剩下最多 `--max-size`（位元組數，或帶 `K`、`M` 或 `G` 的數字；預設為上限 `NABI_CACHE_MAX_SIZE`，[9.2.16](902-aot-pipeline.md#9216-增量建置)），並印出它移除與保留了多少。
- `clean` 移除快取目錄中的一切。

### 跨工具鏈共用的檔案

安裝在同一個 `$NABI_HOME` 中的每個工具鏈都讀寫那裡相同的檔案：`config.nabion`、`tokens.nabion`、`sources.nabion`、`installs.nabion` 與 `envs/.current`。較新的 `nabi` 可能在其中寫入了較舊者不認識的欄位。

- 讀取它們時，`nabi` 會略過它不認識的欄位，在 `installs.nabion` 中還會略過它不認識的 `Dep` 引數與項目種類（它不認識之種類的項目不會被列出）。有 `-v` 時，它每個檔案指出一次它略過了什麼：``note: <file>: skipped `x`, written by a newer nabi (kept in the file)``。
- 寫入它們時，它會保留它不認識的東西：`nabi toolchain default` 設定 `config.nabion` 的那一個欄位，`nabi install` / `nabi uninstall` 設定或移除 `installs.nabion` 的那一個項目，`nabi login` 在 `tokens.nabion` 中設定其索引的項目，而 `nabi logout` 只移除該項目。`sources.nabion` 只會被讀取。
- `nabi` 不認識的 `nabi.nabion` 欄位是警告（[9.10.3](#9103-nabinabion--nabilock)）；`nabi` 認識之版本的 `nabi.lock` 仍是嚴格的。
- 較新的 `nabi` 以新的檔案新增設定，而不是作為這些檔案的新欄位，讓較舊的工具鏈能在它旁邊持續運作。

### 發行

- 發行版封存檔是 `nabi-<version>-<triple>.tar.gz`（Windows 為 `.zip`），內含工具鏈配置；在 Windows 以外，旁邊還有一個檔案相同的 `nabi-<version>-<triple>.tar.xz`。每個主機的 `codegen-llvm` 元件是獨立的資產 `nabic-codegen-llvm-<version>-<triple>.tar.xz`（Windows 為 `.zip`）：一個目錄，內含 `bin/nabic-codegen-llvm` 與 LLVM 授權；工具鏈封存檔不包含 LLVM。每個封存檔旁邊都有 `<archive>.sha256`：以十六進位表示的封存檔 SHA-256，後面可以接著檔案名稱（sha256sum 格式）。
- `install.sh`、`install.ps1` 與 `nabi toolchain install --from <url>` 從同一個地方下載 `<url>.sha256`，並拒絕 SHA-256 不同的封存檔；缺少 `.sha256` 是錯誤。以路徑給出的封存檔，在 `<path>.sha256` 存在時會對照它檢查。未定義簽章；由 HTTPS 擔保來源。
- `install.sh`（<https://nabi.sh>）從封存檔或從 `nabi-lang` 組織的 GitHub releases 安裝到 `$NABI_HOME`。在 tar 能讀取 `.tar.xz` 之處（macOS，或 `PATH` 上有 `xz`）且發行版有它時，它下載 `.tar.xz`，否則下載 `.tar.gz`。`nabi toolchain install` 下載 `.tar.gz`（在 Windows 上是 `.zip`）。
- 接著 `install.sh` 與 rustup 一樣設定 shell。它寫出 `$NABI_HOME/env`（sh）與 `$NABI_HOME/env.fish`，它們會把 `$NABI_HOME/bin` 放在 `PATH` 的最前面（若尚未在那裡），並把帶有防護的一行 `[ -f "$HOME/.nabi/env" ] && . "$HOME/.nabi/env"`（針對該 `$NABI_HOME`）加到已存在的 `~/.profile`、`~/.bashrc`、`~/.bash_profile` 與 `~/.zshenv` 中各一次，也加到登入 shell 的檔案中，缺少時會建立（bash：`~/.bashrc`，以及除非 `~/.bash_profile` 或 `~/.bash_login` 存在，否則還有 `~/.profile`；zsh：`$ZDOTDIR/.zshenv`；其他 shell：`~/.profile`）。當 fish 是登入 shell 或其設定目錄存在時，會得到 `~/.config/fish/conf.d/nabi.fish`（設定了 `$XDG_CONFIG_HOME` 時位於其下）。`nabi` 的補全指令碼放到 `${XDG_DATA_HOME:-~/.local/share}/bash-completion/completions/`、`$NABI_HOME/zsh/`（`env` 會把它加到 zsh 的 `fpath`），以及對 fish 而言的 `~/.config/fish/completions/`。它會指出它所改變的檔案；新的 shell 會套用這些改變，再次執行它不會改變任何東西。沒有 `$NABI_HOME` 時，帶有防護的那一行不會做任何事。
- `install.ps1` 把 `$NABI_HOME\bin` 放在使用者 `Path` 的最前面，並寫出 `$NABI_HOME\completions\nabi.ps1`，由 PowerShell 設定檔中一行帶有防護的程式碼載入，該行只會加入一次。
- `install.sh` 與 `install.ps1` 與 `nabi` 一樣在 stderr 上印出狀態行，使用相同的調色盤與相同的規則（[9.1.5](901-nabic-cli.md#915-全域選項)、[9.1.8](901-nabic-cli.md#色彩)），不使用 `tput`。`install.sh` 會測試其 stderr，因此在終端機上執行 `curl .. | sh` 會帶有色彩。
- `--no-modify-path`（`install.ps1 -NoModifyPath`），或 `NABI_NO_MODIFY_PATH=1`，不會動 shell 檔案、`Path` 與設定檔，並印出要加到 `PATH` 的內容。
- 發行版封存檔在 `lib/nabi/packages/` 中攜帶官方套件（`nabi component`，9.10.4a），每個都是其 `nabi_version` 接受該發行版的最新版本，因此使用它們的程式碼不需要網路就能建置。`--no-packages`（`install.ps1 -NoPackages`），或 `NABI_NO_PACKAGES=1`，會在安裝之後對已安裝的工具鏈執行 `nabi component remove packages`；若失敗，工具鏈仍會連同它們保持安裝，指令碼會說明這一點。
- 發行版由 `$NABI_DIST`（預設 `https://github.com/nabi-lang/nabi/releases`）提供：`<dist>/download/v<version>/<archive>` 及其 `.sha256`，以及 `<dist>/latest/download/nabi-version`，即指名任何系列之最新發行版的一行，由單純的 `nabi toolchain update` 讀取。候選發行版（`<version>-rc.N`）是預發行版：`latest/` 絕不會指名它，因此只能以其完整版本安裝。
- `nabi toolchain update <version>` / `install <version>`、`install.sh --version <version>` 與 `install.ps1 -Version <version>` 接受完整版本；最新者以外的發行版以這種方式安裝。不會發布各系列專屬的檔案。

### 安裝程式契約

每個已發行工具鏈的 `nabi toolchain update` / `install` 以及每個發行版的安裝指令碼，都必須能夠安裝之後的每個發行版，因此發行版封存檔會保留它們所依賴的東西。這份契約是凍結的；破壞它的發行版不會被發布。

- 名稱：`nabi-<version>-<triple>.tar.gz`（Windows 為 `nabi-<version>-<triple>.zip`），在 Windows 以外還有 `.tar.xz`，依上述發行一節的方式提供，各自帶有其 `.sha256`。
- 指標：`<dist>/latest/download/nabi-version`，即指名最新發行版的一行，讓它們單純的 `nabi toolchain update` 能到達它。
- 配置：一個頂層目錄 `nabi-<version>-<triple>/`，容納 `bin/nabi` 與 `bin/nabic`（Windows 為 `bin\nabi.exe` 與 `bin\nabic.exe`）、`lib/<runtime>`（`lib/libnabir.a`；Windows 為 `lib\nabir.lib`）以及 `lib/nabi/core/src/lib.nabi`。
- `bin/nabic --version --verbose` 在第一行印出 `nabic <version>`（後面可以接著一個空白與更多文字），並印出一行 `host: <triple>`。

## 9.10.7. 單檔指令碼的行內清單

匿名套件（[4.16.8](../004-functions/416-entry-point.md#4168-單一檔案執行)）只從其檔案以及其 `mod` 所載入之每個檔案最開頭（在 shebang 行之後）的 `//!` 行內、容納 `Package { deps: { .. } }`（以及 `native`）的 ```` ```nabion ```` 區塊取得其相依套件（類似 uv 的行內指令碼中繼資料）。安裝到環境中的函式庫絕不會被使用。區塊只能包含 `deps`、`native` 與 `toolchain`（沒有 `features`，因此沒有選用的相依套件）。`toolchain` 釘選執行該指令碼的工具鏈（9.10.6），只允許出現在被執行之檔案的區塊中；在模組的區塊中是錯誤，錯誤訊息會指出被執行的檔案。直接執行的 `nabi` 會與對套件一樣，把指令碼交給被釘選之工具鏈的 `nabi`。其他語言的程式碼區塊會被忽略。區塊中的路徑相對於容納它的檔案。各區塊會被合併；在兩個檔案中被給予不同項目的同一個函式庫是錯誤，錯誤訊息會指出兩個檔案與兩個項目。直接執行子模組檔案時，只使用該執行所到達之檔案的區塊。`nabi add <name> .. <file.nabi>` / `nabi remove <name> <file.nabi>` 寫入區塊（[9.10.4](#9104-相依套件nabi-add--remove--update--deps)），`nabi init --script` 把指令碼變成套件（[9.10.2](#9102-nabi-new--nabi-init建立套件)）。指令碼把其鎖定檔與建置保存在 `cache/scripts/<hash>/` 中，以其路徑以及它所到達之每個檔案的路徑與區塊作為鍵。指令碼的執行檔以建置它的一切作為快取鍵，包括它所引入的每個檔案及其函式庫。指令碼對它所缺少之套件的 `use x::..` 是錯誤，其說明是要執行的指令 ``run `nabi add x <file>` ``，當作用中的環境有 `x` 時附上一則附註；在套件中，它建議 `nabi add x`。

````nabi
//! ```nabion
//! Package {
//!     deps: { "util": Dep::git("https://example.com/util.git", tag: "v1") },
//! }
//! ```

use util::greet;
greet();
````

執行單檔指令碼會重複使用其執行檔。匿名套件的 `nabi run` 把執行檔保存在 `<target>/[<triple>/]<profile>/scripts/<key>/` 中，其中 `<target>` 是指令碼的 `target/`（位於 `cache/scripts/<hash>/` 之下，在其 `nabi.lock` 旁邊）；由 `nabi.nabion` 使其成為單一檔案套件的檔案（9.10.1），以及由 `nabic` 建置的單獨檔案，則改用單獨檔案快取（[9.2.16](902-aot-pipeline.md#9216-增量建置)）。`<key>` 是建置所依據之一切的雜湊：工具鏈、建置選項、lint 等級與目標、原始碼及其引入的每個檔案、工具鏈為該目標隨附的執行環境與 C 函式庫，以及傳給它的相依套件及其預先建置的函式庫。當鍵相符時，不會編譯任何東西，並再次印出產生該執行檔之建置的警告。新的執行檔以暫存名稱寫出，再重新命名就位，因此同一個指令碼的並行執行是安全的。一天未使用的項目會在建置另一個項目時被移除。

## 9.10.8. 工具

各工具是 `nabi` 自己的子指令。`nabi` 在它自己的行程中、連結了編譯器的情況下執行它們；會編譯的工具接受 `nabic build` 的編譯選項（[9.1.2](901-nabic-cli.md#nabic-buildaot-建置)），並依 9.10.1 所述取得套件的相依套件、feature 與 lint。它們的診斷、進度行與色彩遵循 [9.1.8](901-nabic-cli.md#918-輸出格式)，用法錯誤與結束碼則遵循 [9.1.6](901-nabic-cli.md#916-結束碼)，除非工具另有說明。`nabi lsp`、`nabi repl` 與 `nabi jupyter` 能撐過編譯器內部錯誤：語言伺服器把它回報為被分析之緩衝區的錯誤診斷，REPL / 核心讓該儲存格失敗（[9.7.5](907-jit-cells.md#975-錯誤模式)）；兩者都繼續提供服務。

### `nabi run`：建置並執行

```
nabi run [path] [--watch | --hot | --heap-profile] [--bin <name>] [build options] [-- args...]
```

`nabi run` 與 `nabic build` 一樣建置可執行套件，並立即執行它（另一個 `--target` 的執行檔經由其執行器執行，見下文）；`--` 之後的引數原樣傳給執行檔，可以是任何位元組（[9.1.1](901-nabic-cli.md#911-一般形式)）。選項就是 `nabic build` 的選項，另加 `--watch` 與 `--hot`（見下文）。`--bin <name>` 指名套件的執行檔（一個套件有一個，以套件命名）；其他名稱是錯誤（``` `app` has one executable, `app`, not `other`: write `nabi run` (or `--bin app`), or `-p other` for a workspace member ```）。函式庫套件沒有東西可以執行，因此是錯誤，使用 `--watch` 與 `--hot` 時也一樣。`--watch` 與 `--hot` 一起使用是錯誤（``` `--hot` already watches files; drop `--watch` ```）。

套件建置到 `target/<profile>/<name>`；單獨的 `.nabi` 檔案作為匿名套件建置，並從 9.10.7 的快取執行，因此不會在檔案旁邊建立 `target/`。`nabic build <file>.nabi` 則會建置它並把執行檔複製到檔案旁邊。若自上次建置以來沒有任何改變，`nabi run` 會印出 `Fresh`，然後再次印出那次建置的警告，並略過建置（[9.2.16](902-aot-pipeline.md#9216-增量建置)）。

```
nabi run hello.nabi -- arg1 arg2
```

`nabi run` 的結束碼就是程式的結束碼。若程式被訊號 `n` 終止，則為 `128 + n`。

程式不會在 `nabi run` 結束之後繼續存活。送給 `nabi` 的 `SIGTERM`、`SIGHUP`、`SIGINT` 或 `SIGQUIT` 會轉送給程式（終端機送給其前景群組的訊號本來就會到達它），而若程式因該訊號結束，`nabi run` 也會因它結束。若 `nabi run` 本身被終止，程式也會一起被終止；在 Windows 上，程式在一個與 `nabi` 一起結束的 job object 中執行。

### `nabi run --watch`：變更時重新執行

```
nabi run --watch [path] [build options] [-- args...]
```

`nabi run --watch` 像 `nabi run` 一樣執行程式，每當套件改變時，結束程式、重新建置並再次啟動它，使用所要求的設定檔（`--release` 亦可）。每次都是一般建置：程式從頭開始。

- 它監看 `nabi watch`（見下文）所監看的東西（不含 `nabi.lock`），以及工具鏈的 `nabi` 與 `nabic`；單獨的 `.nabi` 檔案則只監看該檔案。變更的發現方式與 `nabi run --hot` 相同。
- 第一次執行之前它印出 `Watching`；發生變更時印出一行說明原因（`` Restarting a source changed ``、`` Restarting nabi.nabion changed ``），並結束這次執行：程式收到 `SIGTERM`（在 Windows 上被終止），兩秒內未結束則被終止。仍在進行的建置也以同樣方式停止。
- 當程式自行結束時，`nabi run --watch` 會說明其結束碼（`Exited with 1; ..`）並等待變更。建置失敗時同樣等待。
- 程式的標準輸入是 `nabi` 的。Ctrl-C（或 `SIGTERM`、`SIGHUP`）結束程式與 `nabi run --watch`，後者以 130 結束。

### `nabi run --heap-profile`：什麼在使用記憶體

```
nabi run --heap-profile [path] [--bin <name>] [build options] [-- args...]
```

`nabi run --heap-profile` 執行程式，然後在標準錯誤上印出：記憶體用得最多時哪些型別占著記憶體、是什麼讓它們存活，以及是哪些行配置了它們。結束碼是程式的結束碼。剖析檔以 `<name>.heap` 留在執行檔旁邊，`nabi inspect` 可以再次印出它。

- 與 `--watch` 或 `--hot` 一起使用是錯誤（``` `--heap-profile` reports when the program ends; drop `--watch` ```）。
- `wasm32-unknown-unknown` 程式沒有可以寫入剖析的檔案，因此是錯誤，錯誤訊息會指出 `bare::gc::heap_profile()`。

### `nabi run --hot`：以熱重載執行

```
nabi run --hot [path] [-p <member>] [--bin <name>] [build options] [-- args...]
```

`nabi run --hot` 為熱重載（[9.14](914-hot-reload.md)）建置套件的程式，執行它，並監看其原始碼。儲存會重新建置它所觸及的本地套件，程式在執行中取用新的程式碼，並保留其狀態。

- *主機*（執行環境以及每個登錄庫或 git 套件）只建置一次，即 `target/hot/<name>-host`。每個本地套件（該套件、其 `path` 相依套件、它所使用的工作區成員）都是熱外掛，以 `nabic build --hot` 建置為 `target/hot/<package>.<n>.dylib`（`.so`、`.dll`），建置編號 `n` 從 1 開始，旁邊是其配置 `target/hot/<package>.<n>.layout`。工作階段開始時會清空 `target/hot/`。
- 每 100 ms 輪詢一次本地套件的 `src/` 樹（每個 `.nabi` 檔案的修改時間與大小）。在檔案靜止 50 ms 之後才採納改變，因此一次儲存多個檔案算作一個改變。它增量地（[9.2.16](902-aot-pipeline.md#9216-增量建置)）重新建置檔案有改變的套件以及相依於它們的每個本地套件，相依套件在前，並把新版本送給程式（[9.14.5](914-hot-reload.md#9145-dev-頻道)）。
- 程式的回覆以狀態行印出：`Applied`、`Waiting`、`Refused`（附上該怎麼做）、`Superseded`。
- 編譯錯誤與 `nabi build` 一樣印出，其後接著 `` Kept the running code of `game`: fix the error and save ``。程式以其舊程式碼繼續執行。
- 對 `nabi.nabion`（套件的、本地相依套件的或工作區根的）、`nabi.lock`，或工具鏈之 `nabi` 或 `nabic` 的改變，會在一行說明原因的訊息之後重新啟動程式：`` Restarting nabi.nabion changed ``。重新啟動會重新解析相依套件，並重新建置一切；程式的狀態會遺失。
- 按鍵：`r` 重新啟動，`q` 結束。在終端機上，按鍵一按下就作用（`nabi run --hot` 會關閉行編輯與回顯，並在結束時恢復它們）；否則以每行的第一個字母為準。程式的標準輸入是空的；其標準輸出與錯誤就是 `nabi run --hot` 的。
- 當程式自行結束時，`nabi run --hot` 會連同其結束碼說明這一點並等待：儲存或 `r` 會再次執行它，`q` 結束。其熱外掛無法載入的程式會在載入器的錯誤之後以結束碼 101 結束（[9.12.6](912-plugins.md#9126-穩定性與錯誤)）。
- Ctrl-C（或 `SIGTERM`、`SIGHUP`）結束工作階段：程式被終止並回收，`nabi run --hot` 以 130 結束。`q` 以 0 結束。
- `--` 之後的引數在每次啟動時都傳給程式。

`-p <member>` 執行一個工作區成員。建置選項是 `nabic build` 的選項，僅適用於這台機器：`--target`、`-o` 與 `--crate-type` 是錯誤（``` `nabi run --hot` builds for this machine only; drop `--target` ```）。沒有 `src/main.nabi` 的套件是錯誤，錯誤訊息會說明要在程式的套件中執行它。

`nabi run --release --hot` 以 release 等級（`-O2`，或給定的 `-O`）建置主機與熱外掛的每個版本，但遵循熱重載程式碼的規則（[9.14.1](914-hot-reload.md#9141-模型)），並先說明這一點：`` Optimized hot build: release optimizations under the hot-reload rules, not the shipped binary ``。它是給在 dev 設定檔下慢得難以開發的程式用的；要量測與發行的程式仍是 `nabi build --release` 產生的那個。

### 其他目標的執行檔

搭配這台機器本身無法執行之 `--target` 的 `nabi run`、`nabi test` 與 `nabi bench`，會經由目標執行器啟動每個執行檔，即一個依序接受執行檔及其引數的程式：

- `NABI_RUNNER=<program> [args]`（以空白分割）是主機以外每個目標的執行器。
- 沒有它時，`wasm32-wasip2` 與 `wasm32-wasip1-threads` 模組在 `PATH` 上的 `wasmtime` 之下執行：`wasmtime run`，帶有主機的環境（在 `wasm32-wasip2` 上還有其網路與名稱查找）、8 MiB 的引擎堆疊（與原生主執行緒一樣深），以及位於 `/` 的主機檔案系統。WASI 沒有工作目錄：`nabi run` 把主機的工作目錄作為 `PWD` 傳入，程式在它是絕對路徑且可存取時從那裡啟動，否則從 `/` 啟動。
- `wasm32-unknown-unknown` 模組在 `PATH` 上的 `node` 之下，以工具鏈的 JS 主機執行，即 `lib/nabi/targets/wasm32-unknown-unknown/` 中的 `nabi.mjs`。
- 在 Linux 上，另一種 CPU 的 Linux 目標在 `PATH` 上 qemu-user 的 `qemu-<cpu>` 之下執行（`qemu-aarch64`、`qemu-arm`、`qemu-riscv64`、`qemu-ppc64le`、`qemu-s390x`、`qemu-i386`……），當 `/usr/<triple>`（`/usr/aarch64-linux-gnu`）目錄存在且未設定 `QEMU_LD_PREFIX` 時，帶有 `-L /usr/<triple>`；沒有 `qemu-<cpu>` 時，若 binfmt_misc 有 `qemu-<cpu>` 處理器，就直接執行。
- 主機作業系統之目標、針對主機能執行之另一種 CPU 時，會在尋找 qemu-user 之前直接執行：x86_64 上的 32 位元 x86，以及當 CPU 能在 EL0 執行 AArch32 程式碼時（Neoverse N1、Cortex-A72；不包括 Neoverse N2 或 Apple silicon），arm64 Linux 上的 32 位元 ARM。沒有任何暫存器會告訴程式這件事，因此 `nabi` 會執行一個極小的靜態 32 位元 ARM 執行檔一次來找出答案。

否則，或當該程式不存在時，指令會以錯誤失敗，錯誤訊息會指出要安裝什麼，或 `NABI_RUNNER`：``cannot run a wasm32-wasip2 module here: `wasmtime` is not on PATH; install it (https://wasmtime.dev), or set NABI_RUNNER to a program that runs it``。`nabi run` 在建置之前檢查；`nabi test` 與 `nabi bench` 在 harness 建置之後檢查，而 `--list` 不需要執行器就能列出。結束碼是執行器的結束碼，對上述所有情況而言就是程式的結束碼。

```
nabi test --target wasm32-wasip2
NABI_RUNNER="qemu-aarch64 -L /opt/sysroot" nabi run --target aarch64-unknown-linux-gnu
```

### `nabi watch`：變更時重新執行

```
nabi watch [--clear] [--debounce <ms>] [<command> [args..]]
```

`nabi watch` 執行 `nabi <command> [args..]`（預設 `nabi check`），之後每當套件有變更就再執行一次，直到被停止。某次執行失敗不會讓它停止。

- 它自己的選項寫在指令之前。從指令開始的所有內容，包括 `--`，都交給該指令（`nabi watch run -- input.txt` 執行 `nabi run -- input.txt`）；指令之前的 `--` 結束 `nabi watch` 的選項。指令之前的未知選項是錯誤；`nabi` 沒有的指令（以未知子指令回報，9.10.1）與 `watch` 本身（`` `nabi watch watch` would never run anything: name another command ``）也是錯誤。
- 它需要一個套件：目前目錄或其上層中含有 `src/main.nabi`、`src/lib.nabi` 或 `nabi.nabion` 的目錄。在其他地方是錯誤（`` not inside a package (no src/main.nabi, src/lib.nabi or nabi.nabion here or above): `nabi watch` reruns a command on a package's changes ``）。
- 它監看套件目錄之下的 `.nabi` 檔案（略過隱藏目錄與 `target/`）以及套件的 `nabi.nabion` 與 `nabi.lock`；套件是工作區根或成員時，同樣監看工作區的成員，以及上述每一個的路徑相依套件（`deps` 與 `dev_deps`），並沿著它們自己的清單繼續追蹤。
- 變更像 `nabi run --hot` 一樣以輪詢發現：每 100 ms 檢查一次修改時間與大小。指令自己寫出的東西（例如 `nabi.lock`）不算變更：每次執行之後的檔案狀態作為基準。發生變更後，`nabi watch` 會等到連續 `--debounce <ms>` 毫秒（預設 200）沒有檔案變更，因此一次儲存造成的編輯只觸發一次執行。不是整數的值是錯誤（`` `--debounce` takes milliseconds, not `x`: e.g. `--debounce 500` ``）。
- `--clear`（`-c`）在每次執行之前清除畫面及其捲動緩衝區。
- 指令以同一個 `nabi` 的子行程執行，並帶上 `nabi watch` 收到的全域選項（`+<toolchain>`、`--offline`、`--locked` 或 `--frozen`、`--env`、`--color`、`-q`、`-v`）。每次執行之前印出 `` Running `nabi check` ``，之後印出一則提示：`` `nabi check` succeeded; waiting for changes (Ctrl-C to stop) ``，失敗時 `succeeded` 換成 `failed (exit status <n>)`。`-q` 省略這兩者。
- 被訊號結束的執行也會讓 `nabi watch` 停止，結束碼為 130；Ctrl-C 會同時送到兩者。

```
nabi watch                     # nabi check on every save
nabi watch test
nabi watch --clear lint        # a clean screen each time
nabi watch run -- input.txt    # a program with its arguments
```

### `nabi lint`：linter

```
nabi lint [path] [--list] [--check-library] [-A|-W|-D <lint | group>..]
```

`nabi lint` 執行前端與 lint，不進行程式碼產生（`nabic check` 會加上程式碼產生，[9.1.2](901-nabic-cli.md#nabic-check診斷)）。每個會編譯的指令都回報相同的 lint（[6.2.9](../006-meta-system/602-built-in-attributes.md#629-allow--deny--warn-lint-控制)）；`lint` 只執行它們與前端。診斷格式見 [9.1.8](901-nabic-cli.md#918-輸出格式)；lint 診斷的錯誤碼是 `E0131`。lint 與群組的清單見 [6.2.9](../006-meta-system/602-built-in-attributes.md#629-allow--deny--warn-lint-控制)。`--list` 印出每個 lint 及其預設等級與加入它的版本，然後是各群組。`--check-library` 與 `nabic check` 相同。

lint 等級由 `-A` / `-W` / `-D`（[9.1.5](901-nabic-cli.md#915-全域選項)）以及程式碼中的屬性設定。若有任何 `deny` 等級的 lint 觸發，結束碼是 `1`。

### `nabi fix`：套用修正

```
nabi fix [path] [--allow-dirty] [--diff] [-A|-W|-D <lint | group>..]
```

`nabi fix` 與 `nabi lint` 一樣檢查套件，並套用發現項目所帶的修正：恰好帶有一個編輯的 lint 發現項目或編譯器警告（帶有多個替代方案的診斷留給編輯器的快速修正）。只要找到編輯，它就會再次檢查並重複，最多 8 輪；與同一輪中另一個編輯重疊的編輯會等到下一輪。只會改變套件的檔案；絕不會改變相依套件與標準函式庫的檔案。帶有修正的 lint：

| lint               | 修正                                                                              |
| ------------------ | --------------------------------------------------------------------------------- |
| `unused_variables` | `let` 名稱前面加上 `_`（`let _y = 2;`）                                           |
| `unused_imports`   | 當 `use` 只匯入該名稱、單獨占一行，且上方沒有屬性時，刪除該 `use`                 |
| `bool_comparison`  | `x == true` 變成 `x`，`x == false` / `x != true` 變成 `!x`（運算子周圍為 `!(x)`） |
| `while_true`       | `while true` 變成 `loop`                                                          |
| `redundant_cast`   | `x as T` 變成 `x`                                                                 |
| `redundant_clone`  | 刪除 `.clone()`                                                                   |
| `missing_f_prefix` | 字串加上 `f` 前綴                                                                 |
| `needless_bool`    | `if` 變成 `c` 或 `!c`（含運算子時為 `!(c)`）                                      |
| `identity_op`      | `x + 0` 之類變成 `x`（`x` 不需要另加括號時）                                      |
| `needless_format`  | `f"{s}"` 變成 `s`（含運算子時為 `(s)`）                                           |
| `needless_return`  | `return x;` 變成 `x`                                                              |

lint 等級（`-A` / `-W` / `-D`、清單的 `lints`、屬性）決定回報什麼，因而也決定修正什麼：`nabi fix -A unused_imports` 會保留未使用的匯入。當套件位於其目錄下有未提交變更的 git 工作樹中時，`nabi fix` 會拒絕（``the work tree has uncommitted changes (src/main.nabi); commit them first so the fixes can be reviewed and undone, or run `nabi fix --allow-dirty` ``）；`--allow-dirty` 仍會修正。在 git 之外沒有這項檢查。`--diff` 與 `nabi fmt --diff` 一樣印出第一輪的編輯，不寫入任何東西。沒有任何修正能解決的錯誤會以結束碼 `1` 與 ``N errors to fix by hand first; nothing was changed`` 停止它（在某一輪之後則是 ``the files fixed so far are kept``）。它以每個被改變之檔案的 `Fixed <file> (N fixes)`，或 `<name>: nothing to fix` 結束。

### `nabi repl`：終端機 REPL

`nabi repl` 在終端機中啟動互動式 shell。不帶子指令的 `nabi` 與它相同（9.10.1）。

```
nabi repl [path] [-q] [--empty] [--packages <name,..>|none]
```

儲存格語意遵循 [9.7.0](907-jit-cells.md#970-儲存格工作階段的規則) 的規則：每個儲存格恰好執行一次，頂層的 `let` 繫結與項目延續到之後的儲存格，失敗的儲存格不會在繫結上留下痕跡。運算式儲存格印出其值（`Display`，否則 `Debug`，否則其型別名稱）。

- 預設模式以 Nabi 的程式碼產生器編譯每個儲存格，並把程式碼交給在工作階段期間持續存在的 JIT 主機行程；主機載入它並執行一次（[9.6](906-jit-engine.md)）。繫結、`static` 狀態與 `any` 值在儲存格之間延續。其型別無法在頂層命名的繫結（閉包、私有型別等）在建立時就會被拒絕。
- 診斷以儲存格自己的文字指名 `<repl>:line:col`；先前儲存格的項目與執行時位置指名 `<repl cell N>:line:col`（[9.7.5](907-jit-cells.md#975-錯誤模式)）。
- 在終端機上，輸入具有行編輯、Tab 補全、色彩以及整個儲存格的歷史（[9.7.8](907-jit-cells.md#行編輯)）；歷史保存在 `$NABI_HOME/repl_history` 中。
- 在終端機上，工作階段以工具鏈行與一則提示開始（[9.7.8](907-jit-cells.md#行編輯)）；`-q` 會省略它們。
- 沒有路徑時，工作階段以空的狀態開始。程式路徑（單獨的 `.nabi` 檔案或帶有 `src/main.nabi` 的套件）會被載入並執行，頂層陳述式作為儲存格，`fn main` 作為進入點，然後工作階段繼續（[9.7.10](907-jit-cells.md#9710-載入程式repl-path)）。函式庫套件路徑（`src/lib.nabi`）會被加為相依套件，並以 `use <name>::*;` 作為第一個儲存格，`:reset` 之後也是。
- 在帶有 `src/lib.nabi` 的套件內而沒有路徑時，會像路徑 `.` 一樣載入其函式庫（不執行其 `src/main.nabi`），並在 stderr 上印出一行 ``Loaded <name> (src/lib.nabi); `nabi repl --empty` starts without it``（`-q` 會省略它）。若函式庫無法建置，工作階段不會啟動，錯誤的說明是 ``fix it, or start without this package: `nabi repl --empty` ``。`--empty`，以及只有 `src/main.nabi` 的套件，以空的工作階段開始；在那裡，找不到但由套件定義的名稱會得到提示 ``load this package: `nabi repl .` ``。
- 工作階段啟動時，除了其專案或環境的相依套件之外，還帶有工具鏈所攜帶的官方套件（發行，見下文）：儲存格可以不用 `:add` 就 `use json;` 或 `units::m`。它們只屬於工作階段，離線解析，絕不寫入清單或鎖定檔；專案或環境已擁有的套件，無論版本相同與否，都保留其自己的副本，需要它的套件也是。啟動時不建置任何東西：套件及其所需的套件在儲存格第一次指名它時建置到環境的 `deps/` 中（還沒有封存檔時印出 `Compiling <name>`），在那之前 Tab、`:doc` 與 hover 讀取其原始碼。
- `--packages json,regex`（也可寫成 `--packages=json,regex`，或重複給出）只帶這些官方套件啟動；`--packages none` 則一個也不帶。工具鏈未攜帶的名稱是錯誤，會列出它所攜帶的套件並建議 `:add <name>`；空值是錯誤，會建議 `--packages none`。`nabi jupyter --connection-file` 接受相同的選項。
- 多於一個路徑是用法錯誤。不接受 `-`；標準輸入就是儲存格的輸入。
- `NABI_REPL_TIME=1` 在 stderr 上印出儲存格每個階段的時間（[9.9.9](909-debug-tools.md#999-repl--jupyter-偵錯)）。

兩個根檔案都有的套件是程式路徑；其函式庫是工作階段的相依套件。`nabi repl <path>` 從該路徑的專案解析相依套件與 lint（9.10.1）；在套件之外，工作階段使用作用中環境的函式庫（9.10.5）。

REPL 指令（`:type`、`:doc`、`:time`、`:vars`、`:load`、`:reload`、`:edit`、`:save`、`:opt`、`:reset`、`:add`、`:remove`、`:deps`、`:help`、`:quit` / `:exit`，以及單獨的 `exit` / `quit`）與偵錯輔助見 [9.9.9](909-debug-tools.md#999-repl--jupyter-偵錯)。

### `nabi jupyter`：Jupyter 核心

```
nabi jupyter install [--env <name>] [--name <id>] [--packages <name,..>|none]
nabi jupyter --connection-file <path> [--packages <name,..>|none]
```

`nabi jupyter install` 註冊核心（[9.8.3](908-jupyter-integration.md#983-安裝-kernelspec)）；kernelspec 執行 `nabi jupyter --connection-file {connection_file}`，給出 `--packages <names>` 時也帶上它。`--name <id>` 把它安裝為 kernelspec `<id>`（顯示名稱 `Nabi (<id>)`），因此多種設定可以並存：`nabi jupyter install --name web --packages json,regex`。

`nabi jupyter --connection-file <path>` 就是核心。由 Jupyter 啟動它，因此使用者不直接執行它。`--connection-file` 接受 Jupyter 所提供之 ZMQ 連線檔的路徑；單純的 `nabi jupyter` 是指向 `nabi jupyter install` 的用法錯誤。也接受 `--features` 等建置選項。核心在與 REPL 相同的儲存格工作階段上執行（[9.7.0](907-jit-cells.md#970-儲存格工作階段的規則)），並與 `nabi repl .` 一樣載入它所啟動之處的套件；一旦開始監聽，它會在 stderr 上印出 `nabi jupyter: ready`（[9.8.2](908-jupyter-integration.md#982-本機原生核心運作)）。整合細節定義於 [Jupyter 整合](908-jupyter-integration.md)。

### `nabi lsp`：LSP 伺服器

```
nabi lsp
```

`nabi lsp` 在標準輸入與輸出上執行 Language Server Protocol 伺服器。它由 VS Code、Vim 與 Emacs 等 LSP 用戶端呼叫。獨立的編輯器二進位檔 `nabils` 是同一個伺服器。`.nabion` 緩衝區只檢查語法。在兩個根檔案都有的套件中，函式庫之模組樹所到達的檔案作為函式庫的一部分檢查，其他檔案則作為執行檔的一部分檢查，後者看得到函式庫的開啟緩衝區。各功能列於 [9.9.13](909-debug-tools.md#9913-lsp-伺服器)；檢查在背景中執行，期間的查詢從最後一次成功的檢查回應。

### `nabi debug`：偵錯配接器

```
nabi debug [--debugger lldb|gdb] [--adapter <path>] [--check]
```

`nabi debug` 在 lldb-dap 或 gdb 14+ 之前，在標準輸入輸出上執行 Debug Adapter Protocol 伺服器。它由編輯器啟動；啟動設定的 `program` 可以是先行建置的 `.nabi` 檔案或套件目錄。`--check` 印出將要啟動的偵錯工具（`lldb <path>`）後結束。定義見 [9.9.6](909-debug-tools.md#偵錯配接器nabi-debug)。

### `nabi fmt`：格式化工具

```
nabi fmt [path..] [--check] [--diff]
```

`[path]` 接受檔案或目錄（可以有多個），並就地把它們改寫為[標準格式](#標準格式)。屬於套件的目錄（[9.2.2](902-aot-pipeline.md#922-套件探索)）會以其 `src/`、`tests/`、`benches/` 與 `examples/` 目錄以及其 `nabi.nabion` 進行格式化；其中的其他檔案不會被動到。沒有路徑時，`fmt` 格式化目前目錄所在的套件：它所在或其上方最近一個含有 `src/main.nabi`、`src/lib.nabi` 或 `nabi.nabion` 的目錄。在套件之外，沒有路徑是錯誤（結束碼 `1`）：`` not inside a package; pass a file or directory: `nabi fmt <path>` ``。目錄會被遞迴搜尋 `.nabi` 與 `.nabion` 檔案，略過 `target/`、`node_modules/`、以 `.` 開頭的目錄，以及被搜尋目錄或其套件根部之 `.gitignore` 所忽略的東西。只讀取下列 `.gitignore` 行：`name`（其下任何位置的該名稱）、`name/`（僅限目錄）、`/name`（直接位於 `.gitignore` 所在目錄中）以及 `*suffix`；註解、`!` 行、其他萬用字元以及內部帶有 `/` 的路徑會被略過。在終端機上，耗時超過一秒的搜尋會在標準錯誤顯示 `Scanning <n> files…`。`.nabion` 檔案（[NABION](../../refs-standard-libraries/300-std/308-nabion.md#384-正規形式)）會被檢查是否為 NABION，並且只重新縮排（它們不會被改寫為標準形式，因此註解會被保留）。

在結尾，除非有 `-q`，標準錯誤會說明發生了什麼：`Formatted <n> files`（若有些已經格式化，加上 `, <m> already formatted`）、`note: <n> files already formatted`，或在 `--check` / `--diff` 時為 `` note: <n> files need formatting; `nabi fmt` without `--check` rewrites them ``。沒有東西可以格式化的目錄會給出 `note: no .nabi or .nabion files under <dir>`（結束碼 `0`）。

選項：

- `--check` 不修改檔案；它印出會改變的檔案及其差異。若有任何檔案會改變，結束碼是 `1`；適合 CI 使用。
- `--diff` 不修改檔案，只印出差異。

有詞法錯誤的檔案不會被動到，並會回報該錯誤，結束碼為 `1`。

#### 標準格式

`nabi fmt` 的標準格式是一種**保留語彙單元的版面規則**。它不會改變一行內的語彙單元或註解；它設定各行的縮排與空行，並排列模組頂部的 `mod` / `use` 項目。`nabi fmt` 刻意沒有任何設定：所有 Nabi 程式碼只有一種標準格式。

1. 縮排是每個括號（`(` `[` `{` `#[`）深度 4 個空白。以關閉括號開頭的行取得開啟它之那一行的深度。Tab 變成空白。
2. 延續行，即其前一個語彙單元不是 `;` `,` 或括號的行（例如拆分長運算式的行），保留它在原始檔案中超出區塊縮排的縮排量。以 `catch` 或 `finally` 開頭的行也是延續行；在同一鏈中緊接前一子句之 `}` 的這種行取用該子句的縮排，因此一條鏈的各子句會對齊。
3. 移除結尾的空白。
4. 連續的空行壓縮為一行，並移除檔案開頭的空行。
5. 檔案恰好以一個換行結尾。
6. 檔案頂部以及行內 `mod name { }` 頂部（在其第一個其他項目之前）的 `mod name;` 與 `use` 項目，依 `pub mod`、`mod`、`pub use`、`use` 的順序分組，其中任何 `pub(..)` 都算作 `pub`。每組都會排序（`mod` 依名稱，`use` 依路徑逐段排序，`self`、`sup` 與 `pkg` 在前），各組之間以一個空行分隔，組內沒有空行。緊接在項目上方的註解、文件註解與屬性會隨它移動；第一個項目上方的註解留在原處。與另一個項目共用一行的項目會結束頂部區域。檔案中任何位置之 `use a::{..}` 群組內的名稱也以同樣方式排序；群組內有註解時保持原樣。

除了規則 6 之外，格式化工具不會移動行、不會拆分或合併行，也不會改變一行內的間距。因此註解會完全保持寫出的樣子，而除了規則 6 所排序之項目的順序之外，語彙單元序列也不會改變。多行字串與區塊註解的內部也保持原樣。

這個版面規則在 1.0 之前一直是標準格式：在那之前，不會有重新格式化程式碼（移動語彙單元、拆分或合併行）的 pretty-printer 取代它，因此 `nabi fmt --check` 所接受的檔案在之後的 0.x 工具鏈上也會持續通過。

### `nabi doc`：產生文件

```
nabi doc [path] [--std] [--open] [--format html|nabion|json] [--sandbox]
```

從套件之函式庫（沒有函式庫時為其執行檔）及其相依套件的公開項目與文件（`///`、`//!`、`#[doc]`，[6.2.8](../006-meta-system/602-built-in-attributes.md#628-doc---文件註解形式)），在 `target/doc/` 中產生 HTML API 文件。

```
target/doc/
├── <pkg>/index.html           # a package's root module
├── <pkg>/<mod>.html           # one page per public module
├── search-index.js            # search index
├── search.js, keys.js         # search, and its `/` shortcut
├── theme.js                   # light / dark theme
├── nabi.css, style.css        # style sheets
└── fonts/, favicon.svg
```

`<pkg>` 是套件的名稱（清單的 `name`）；標準函式庫的層級就是它自己的名稱（`core`、`std`、`bare`）。當模組路徑上的每個模組都是 `pub` 且不是 `#[doc(hidden)]` 時，該模組就是公開的；每個公開模組有一個頁面：根的頁面是 `<pkg>/index.html`，`a::b` 的頁面是 `<pkg>/a/b.html`（根的名為 `index` 的子模組是 `<pkg>/index/index.html`）。套件的根頁面之上沒有頁面：每個頁面的標頭顯示其套件的名稱（連結到該套件的根）與版本，其側邊欄列出套件的相依套件（連結到它們的根頁面），並與其麵包屑一起通往它自己套件的根，而搜尋從任何頁面都涵蓋每個有文件的套件。較早的工具鏈留下的 `target/doc/index.html` 會被移除；`target/doc/` 中的其他檔案都不會。頁面不需要網路：樣式表、指令碼與字型都在輸出中。

模組的頁面顯示其文件（其 `//!` 行，接在其 `mod` 項目上的 `///` 之後；一般的 `//` 註解不是文件註解，而 `nabi lint` 會對開啟函式庫或公開模組之檔案的這種註解發出警告，[6.2.9](../006-meta-system/602-built-in-attributes.md#629-allow--deny--warn-lint-控制)）、其公開的子模組，然後依種類顯示其項目：重新匯出、結構（其中包括 union）、列舉、trait、型別別名、函式、常數、static，最後是在別處宣告之型別的實作（`impl str { .. }`）。項目是不是 `#[doc(hidden)]` 或 `#[internal]` 的 `pub` 項目，每個都帶有其寫出的簽章、其文件、其成員（公開欄位、變體、trait 項目、其固有 impl 的公開方法與常數）以及其 trait 實作。頁面顯示什麼由下列規則決定：

- `pub use` 從私有模組，或只經由私有模組引入的項目，會在重新匯出的頁面上像在那裡宣告一樣顯示，使用它被重新匯出時的名稱，並先顯示 `pub use` 的文件。`pub use private::*` 的每個項目也是如此。
- 對某個公開模組頁面所顯示之項目的重新匯出，保持為一個重新匯出項目，連結到該頁面。
- 在私有模組中寫的 `impl` 的方法，會在其上方最近之公開模組的頁面上加入其型別，否則加入該頁面的實作。
- 每個項目都有錨點 `#<kind>.<name>`，其中 `<kind>` 是 `struct`（union 也是）、`enum`、`trait`、`type`、`fn`、`const` 或 `static`（`app/index.html#struct.Point`）；成員為 `#<Type>.<member>`（`#Point.x`、`#Shape.Circle`、`#Point.origin`）；實作為 `#impl.<Type>`；重新匯出為 `#reexport.<names>`，即它所引入的名稱以 `.` 串接，而其中的每個名稱是它所指名之項目的 `#<kind>.<name>`，因此 `#struct.Event` 會在重新匯出 `Event` 的頁面上找到它。
- 簽章中的型別，以及行內程式碼中指名有文件之項目的名稱，會連結到顯示它的頁面，無論位於套件中或相依套件中；沒有任何頁面顯示的名稱保持為純文字。每個連結都指向存在的頁面與錨點。

docs.nabi-lang.org 上的標準函式庫 API 就是依這些規則產生的：每個模組相同的頁面（那裡是 `std/core/io.html`，這裡是 `core/io.html`），帶有相同的錨點，而 `nabi doc` 的頁面共用其樣式表與版面。

`--std` 也會把標準函式庫各層級的文件產生到 `core/`、`std/`、`bare/` 中；沒有路徑時，只產生它們的文件，放到 `./target/doc/`。

`nabi doc` 印出套件的根頁面（`Generated ./target/doc/<pkg>/index.html`）；有 `--std` 而沒有路徑時是 `std/index.html`。接著 `--open` 會以設定了的 `$BROWSER` 開啟該頁面，否則以系統的開啟程式（macOS 上的 `open`、Linux 上的 `xdg-open`、Windows 上的 `start`）開啟。若無法啟動，會有一則警告指出要手動開啟的檔案；結束碼不受影響。

文件文字被解讀為 markdown 的一個子集（標題、圍欄程式碼區塊、行內程式碼、連結、`**bold**`、清單、段落）。在 Nabi 程式碼區塊中，以 `# `（或單獨的 `#`）開頭的行不會顯示：它是該區塊之文件測試（[9.1.2](901-nabic-cli.md#文件測試)）的準備工作，由 `nabi test` 執行。

#### API 檔案：`--format`

`--format html` 是預設值，產生上面的頁面。`--format nabion` 與 `--format json` 改為產生一個檔案，`target/doc/<pkg>.api.nabion` 或 `target/doc/<pkg>.api.json`，其中是套件本身（不含相依套件）的公開 API，並把它的路徑印到標準輸出；`Generated` 行仍像以前一樣輸出到標準錯誤。檔案中的模組與項目和頁面顯示的相同，規則也相同：`pub use` 從私有模組引入的項目位於重新匯出它的模組中，名稱為重新匯出時的名稱。`--format nabion` 或 `--format json` 與 `--std` 或 `--open` 一起使用是用法錯誤（結束碼 2）。

檔案是一個值，即 `Api`；在 JSON 中，每個結構都是不帶名稱的物件，欄位順序相同：

```nabion
Api {
    format_version: 1,
    package: "my-pkg",
    version: "0.3.1",
    toolchain: "0.2.1",
    modules: [
        Module {
            path: "my_pkg",
            file: "src/lib.nabi",
            doc: "Small math helpers.",
            items: [
                Item {
                    kind: "fn",
                    name: "gcd",
                    sig: "pub fn gcd(a: i64, b: i64) -> i64",
                    doc: "The greatest common divisor.",
                    line: 4,
                    file: "",
                    origin: "",
                    members: [],
                    traits: [],
                    uses: [],
                    skip: [],
                },
            ],
            impls: [],
            children: ["geo"],
        },
    ],
}
```

| 欄位                                   | 意義                                                                                                                                     |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `Api.format_version`                   | `1`。之後移除欄位或改變欄位意義的配置使用另一個編號；新增欄位可以不改編號                                                                |
| `Api.package`                          | 清單的 `name`（`my-pkg`）                                                                                                                |
| `Api.version`                          | 清單的 `version`；沒有時為 `""`                                                                                                          |
| `Api.toolchain`                        | 寫出該檔案的 `nabi` 的版本                                                                                                               |
| `Api.modules`                          | 公開模組：根模組在前，接著依名稱深度優先列出各模組的公開子模組                                                                           |
| `Module.path`                          | 程式碼中書寫的模組路徑（`my_pkg::geo`）                                                                                                  |
| `Module.file`                          | 其原始檔，相對於套件目錄，以 `/` 分隔；內嵌模組為它所在的檔案                                                                            |
| `Module.doc`                           | 模組的文件                                                                                                                               |
| `Module.items`                         | 其項目，依頁面列出的順序                                                                                                                 |
| `Module.impls`                         | 在別處宣告之型別的固有 impl，每個都是 kind 為 `impl`、以型別名稱為名稱的 `Item`                                                          |
| `Module.children`                      | 其公開子模組的名稱                                                                                                                       |
| `Item.kind`                            | `fn`、`struct`（含 union）、`enum`、`trait`、`type`、`const`、`static` 或 `use`；在 `impls` 中為 `impl`                                  |
| `Item.name`                            | 名稱；`use` 為原樣書寫的樹（`buffer::{BufReader, LineWriter as Lines}`）                                                                 |
| `Item.sig`                             | 原樣書寫的簽章；改名重新匯出的項目使用新名稱                                                                                             |
| `Item.doc`                             | 文件；顯示在 `pub use` 下的項目為 `pub use` 的文件、一個空行、再是項目自己的文件                                                         |
| `Item.line`                            | 宣告所在的行（從 1 開始），在屬性與文件註解之後；未知時為 `0`                                                                            |
| `Item.file`                            | 不是模組的檔案時（顯示在 `pub use` 下的項目）為其原始檔；否則為 `""`                                                                     |
| `Item.origin`                          | 顯示在 `pub use` 下的項目為宣告它的模組及其在那裡的名稱（`my_pkg::buffer::LineWriter`）；否則為 `""`                                     |
| `Item.members`                         | 公開欄位、變體、trait 項目，以及其固有 impl 的公開方法與常數，每個都是 `Member`                                                          |
| `Item.traits`                          | 其 trait 實作，以 `impl Trait for Type` 標頭表示                                                                                         |
| `Item.uses`                            | `use` 的每個未內嵌顯示的引入名稱，形式為 `Use { path, name }`；`path` 指向已文件化的模組或項目時為絕對路徑，否則原樣，glob 以 `::*` 結尾 |
| `Item.skip`                            | `use` 引入的、改為內嵌顯示的名稱                                                                                                         |
| `Member.name`、`.sig`、`.doc`、`.line` | 與項目相同                                                                                                                               |
| `Member.file`                          | 不是其項目的檔案時（寫在另一個模組中之 `impl` 的方法）為其原始檔；否則為 `""`                                                            |

#### `--sandbox`

`--sandbox` 用於無人審查過的套件，例如登錄檔為已發布的版本產生文件。使用它時：

- `include_str!` 與 `include_bytes!`（[6.11](../006-meta-system/611-include.md)）只讀取包含它們的檔案所在套件內的檔案：即從該檔案往上最近的、含有 `nabi.nabion`、`src/lib.nabi` 或 `src/main.nabi` 的目錄。相依套件也以同樣方式限制在各自的套件內。絕對路徑是錯誤，`` error[E0122]: `include_str!` cannot read "/etc/hosts": `--sandbox` refuses absolute paths; name a file inside the package, relative to this one (`include_str!("data/x.txt")`) ``；透過 `..` 或符號連結離開套件的路徑也是錯誤，`` error[E0122]: `include_str!` cannot read "../../x.txt": it is outside the package (<dir>), and `--sandbox` reads only files inside it; move the file into the package and name it relative to this one ``。
- 與 `--offline` 一樣不取得任何東西：git 與登錄檔相依套件必須已 vendor 或已在快取中，否則是 `--offline` 錯誤。
- 不執行其他工具鏈（9.10.6）：當 `+<version>`、`NABI_TOOLCHAIN` 或清單的 `toolchain` 指向另一個工具鏈時，指令不會交給那個工具鏈，而是報錯，並提示寫 `nabi +<目前版本> doc --sandbox`；指向未安裝工具鏈的固定版本也得到同樣的提示。
- 不使用先前建置保留的剖析結果（增量儲存），並重新建置不帶 `--sandbox` 建置的相依套件。

沒有 `--sandbox` 時，這些都與其他指令相同。無論是否帶 `--sandbox`，`nabi doc` 都不會編譯套件的 `c.sources`，不會建置 `plugin: true` 相依套件，也不會執行它建置的東西。只有 `nabi doc` 接受 `--sandbox`；其他指令會回報它是未知選項。

### `nabi clean`：移除建置輸出

```
nabi clean [path]
```

刪除套件的整個 `target/` 目錄（包括所有設定檔與交叉建置；有設定時為 `--target-dir` / `NABI_TARGET_DIR` 目錄）。不存在時不做任何事。

### `nabi bindgen`：C 標頭檔繫結

```
nabi bindgen <header> [-x objective-c] [-o <file>] [--target <t>[,<t>...]] [--c-shim <file.c>] [-- <C compiler args>]
nabi bindgen --merge <file>... [-o <file>] [--c-shim <file.c>]
```

把 `<header>` 的 [std 1.7.6](../../refs-standard-libraries/100-bare/107-ffi.md#176-自動產生繫結) 宣告寫到標準輸出（或 `-o <file>`）；其第一行是模組的文件，以 ``//! Generated by `nabi bindgen` `` 開頭。`nabi` 以工具鏈之 C 編譯器（[9.13](913-c-compiler.md)）的前端讀取標頭檔；它不需要其他 C 編譯器，也不需要 libclang。`--` 之後的引數是會改變標頭檔所宣告內容的 C 編譯器選項：`-I <dir>`、`-isystem <dir>`、`-iquote <dir>`、`-idirafter <dir>`、`-D <name>[=<value>]`、`-U <name>`、`-include <file>`、`--sysroot <dir>`、`-isysroot <dir>`、`-nostdinc`、`-nostdlibinc` 與 `-nobuiltininc`。`-std=` 與警告選項會被接受並忽略；其他任何選項都是錯誤，錯誤訊息會列出這些選項。前端拒絕的標頭檔是位於其 `file:line:col` 的錯誤（結束碼 1），錯誤訊息會說明應改寫成什麼（[std 1.7.6](../../refs-standard-libraries/100-bare/107-ffi.md#bindgen-讀取的-c) 列出它所讀取的內容）。

使用 `-x objective-c` 時（Apple 目標），標頭檔以 Objective-C 讀取，其類別、協定與 category 會與 `ffi::objc::import` 的做法一樣變成 `extern "objc"` 區塊（[std 1.10.12](../../refs-standard-libraries/100-bare/110-objc.md#11012-標頭檔ffiobjcimport)）；`-x c` 是預設值。

`static inline` 函式沒有可以連結的符號，因此會被略過並附上註解。使用 `--c-shim <file.c>` 時，它則會被繫結：`<file.c>` 為每個這類函式取得一個 C 包裝函式，即位於 `#include "<header file name>"` 之後的 `R nabi_shim_<f>(A a0, ..) { return <f>(a0, ..); }`，而繫結連結到該包裝函式（`#[link_name = "nabi_shim_<f>"]`）。套件從其清單的 `c.sources` 編譯 `<file.c>`，並把標頭檔的目錄放在 `c.include` 中（9.10.3）。可變參數的 inline 函式仍會被略過。

給出多個目標（`--target a,b,c`）時，會為每個目標產生繫結，再把輸出合併成一個檔案。各目標都相同的項目只寫一次；不同的項目或只有部分目標才有的項目，依每種形式各寫一次，並加上 `#[cfg(..)]`。cfg 取恰好在具有該形式的目標上成立的最窄條件：`target_os`、`target_arch` 或 `target_env` 的一個值、它的 `not(..)`、同一鍵多個值的 `any(..)`、兩個鍵的 `all(..)`，否則逐一列出目標。被略過的項目會在註解中寫明其 cfg（``// skipped fn `f` for cfg(target_os = "linux"): ..``）。使用 `--c-shim` 時，包裝函式也以同樣方式合併，只有部分目標才有的包裝函式放在以 C 編譯器預先定義巨集（`__linux__`、`_WIN32`、`__aarch64__`、`_MSC_VER` 等）為條件的 `#if` 中。第一行列出所有目標。`nabi bindgen --merge <file>... [-o <file>] [--c-shim <file.c>]` 則合併逐一目標產生的檔案（每個檔案的第一行寫明其目標），用於標頭檔分散在不同機器上的目標（Apple SDK、MSVC）：`.c` 檔案是包裝函式，其餘是繫結。

### `nabi inspect`：檢視套件

`nabi inspect` 提供封存檔內容的概觀。

```
nabi inspect path/to/libfoo.a        # or foo.nabihir
nabi inspect --dump path/to/foo.nabihir   # or libfoo.a; reads the sibling foo.nabihir
```

它顯示套件名稱與雜湊、nabic 版本、NABIHIR 版本、GC 型別 id 範圍、匯出、[泛型](../000-meta/007-glossary.md#泛型generic)項目，以及封存檔成員及其大小（[9.9.14](909-debug-tools.md#9914-檢視套件)）。

有 `--dump` 時，它則以文字印出預先建置之函式庫的 NABIHIR：標頭欄位、產生者、meta 與介面檔案；格式說明見 [NABIHIR 格式](904-nabihir-bytecode.md)。

### `nabi demangle`：符號解修飾

`nabi demangle` 把修飾後的符號解碼為人類易讀的形式。

```
nabi demangle [-v] <symbol>...
nabi demangle
```

對每個符號，它依原始碼的寫法每行印出一個名稱；有 `-v` 時，印出 [9.5.4](905-symbol-mangling.md) 格式的區塊，以空行分隔（[9.9.3](909-debug-tools.md#993-符號解修飾)）。若有任何引數不是 Nabi 符號，結束碼是 `1`。沒有符號時，它把標準輸入過濾到標準輸出，把文字中的每個 Nabi 符號都換成其名稱（`perf report --stdio | nabi demangle`）。

### `nabi completions`：shell 補全

```
nabi completions bash|zsh|fish|powershell
```

在標準輸出上印出該 shell 的補全指令碼。它從與 `nabi help` 相同的指令與選項文字產生（對委派的子指令則還有 `nabic` 的），因此兩者一致。它補全子指令及其選項、以已安裝的工具鏈補全 `+<version>` 以及 `toolchain default` / `toolchain remove` 的引數、補全 `env use` / `remove` / `shell` / `export` 與 `--env` 的環境名稱，並以 `nabic --print target-list` 所印出的名稱補全 `--target` 的值。這些名稱在補全時藉由執行 `nabi __complete toolchains` / `envs`（每行一個）讀取，因此它們跟隨 `$NABI_HOME`。其他任何 shell，或沒有 shell，是用法錯誤（結束碼 2）。`install.sh` 與 `install.ps1` 會安裝這些指令碼，而 `nabi toolchain default` / `update` 會改寫它們（9.10.6）。
