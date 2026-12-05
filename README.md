# playground — go-notebook

[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue)](LICENSE)
[![Go](https://img.shields.io/badge/go-1.27.2%2B-00ADD8)](https://go.dev/dl/)
[![Coverage](https://img.shields.io/badge/coverage-100%25-brightgreen)](.github/workflows/ci.yml)

**Go notebooks in the browser: cells interpreted in WebAssembly, no server.**

A [go-notebook](https://github.com/go-notebook/notebook) is a Markdown document whose ` ```go ` blocks are cells. The playground shows one as a page: the prose as text, each cell as an editor, and under it what the cell printed, the value of its last expression and its figures, inline as SVG. Cells can be added, edited, deleted, moved and switched between Go, Ruby and Markdown ([Editing a notebook](#editing-a-notebook)). Shift+Enter runs a cell again, in the tab: a Go interpreter, [yaegi](https://github.com/traefik/yaegi), compiled to WebAssembly, runs the cells, and the libraries they call — [go-statistics](https://github.com/go-statistics/stats), [go-numerics](https://github.com/go-numerics) (`special`, `optimize`, `integrate`), [go-ndarray](https://github.com/go-ndarray/ndarray) (with `random` and `fft`) and [go-plot](https://github.com/go-plot/plot) — run compiled, at WebAssembly speed. Only the notebook's own code is interpreted.

It is deployed as `/playground/` on [go-notebook.github.io](https://go-notebook.github.io/playground/), [go-statistics.github.io](https://go-statistics.github.io/playground/) and [go-numerics.github.io](https://go-numerics.github.io/playground/), each with its own example notebooks.

```go
import (
	"github.com/go-ndarray/ndarray/random"
	"github.com/go-statistics/stats"
)

x, _ := random.DefaultRNG(42).Normal(10, 2, 500)
fit, err := stats.FitNormal(x, nil)
stats.KSTest1Samp(x, fit.CDF, nil) // shown: {Statistic:0.0292… PValue:0.773… …}
```

## How it works

The page follows the fleet's N3 web doctrine: HTML, CSS and about 15 KB of JavaScript of its own (plus Go's `wasm_exec.js`) own the DOM; the Go core is called rarely, on big buffers.

- **[web/](web/)** — `index.html`, `playground.css`, `playground.js` and `worker.js`. The page renders the cells, and on each run posts the **whole notebook** (as Markdown) to a Web Worker and gets back **every cell's results** (as JSON): one call in, one string out, never a call per cell or per widget. The worker keeps a long run from freezing the page, and Stop ends it.
- **[cmd/playground](cmd/playground/)** — the WebAssembly core, a few lines: `playgroundRun(markdown)` and `playgroundCells(markdown)`.
- **[engine/](engine/)** — runs a notebook in a yaegi interpreter, natively in the tests and in WebAssembly in the page. It splits the notebook with [`notebook/format`](https://github.com/go-notebook/notebook/tree/main/format) and follows go-notebook's conventions:
  - the cells run in document order and share one top-level scope: what a cell defines, the cells after it see;
  - a cell's final expression is shown; a final call returning `(value, error)` shows the value, or fails the cell with the error; other calls with several results (`fmt.Println`'s `(n, err)`) are run for their effect;
  - a value that draws itself as SVG — a go-plot `*plot.Figure` — is shown as a figure; a struct is shown with its exported fields named;
  - a failing cell stops the run, and the cells after it say they were not run; an error gives the line in the cell, and a panic the lines of the calls it went through.
- **[symbols/](symbols/)** — the packages a cell may import, as yaegi symbol tables written by `yaegi extract` (`go generate ./symbols`; CI checks that the committed tables are what it writes): a subset of the standard library (`fmt`, `math`, `math/rand`, `math/rand/v2`, `math/cmplx`, `math/bits`, `math/big`, `sort`, `strings`, `strconv`, `errors`, `time`, `bytes`, `bufio`, `io`, `text/tabwriter`, `unicode`, `unicode/utf8`; `cmp`, `maps` and `slices` from yaegi's source) and the libraries above. Nothing reaches the network or a file system.
- **[internal/yaegi](internal/yaegi/)** — yaegi v0.16.1's interpreter with three fixes the playground needs; [its README](internal/yaegi/README.md) lists them.
- **[cmd/build](cmd/build/)** — writes a deployable directory from a set of notebooks. It first **runs every notebook natively and fails if a cell fails**, then builds the WebAssembly core from source (`GOOS=js GOARCH=wasm go build -trimpath -ldflags="-s -w"`), copies Go's `wasm_exec.js` and writes the page with the notebooks in it.

### Editing a notebook

The Markdown is the only source of truth. The page never writes Markdown itself: every edit goes to the WebAssembly core, which applies it to the cells with go-notebook's `format` package and writes the document back with `Notebook.String()` (`engine.Edit`). So **Download .md** gives back exactly what was opened, byte for byte (`~~~` fences and info-string options included), plus only the edits. `engine`'s tests check this round trip on every example notebook, and `FuzzEdit` checks it on any input. `web/test/page.mjs` checks it in the browser.

The model follows Jupyter's gestures (Notebook 7 / JupyterLab). Its languages are per cell, as in Polyglot Notebooks, because a go-notebook cell's fence names its language.

- **Edit a cell**: type in it. A cell being edited says *editing* and has a solid outline. Esc selects the cell instead, which then says *selected* and has a dashed outline. Enter edits it again. A Markdown cell shows as text until its **Edit** button (or Enter) opens it.
- **Run**:
  - **▶ Run** on a cell, Shift+Enter (then on to the next cell) or Ctrl/⌘+Enter (stay) runs that cell. The playground keeps no values between runs and has no dependency graph, so running a cell **runs every cell above it too**, never the cells below; those keep their results, greyed as stale.
  - **Run all** runs the whole notebook.
  - Running the first cell of an example takes no longer than Run all (`page.mjs` measures both).
- **Add a cell**: **+ Add cell**, between cells and at the end, offers Go, Fortran, Julia, R, Ruby, *C · not runnable yet* or Markdown. The language of the code cell above comes first, marked *(as above)*. The list is go-notebook's registered languages (`analysis.Languages`), written into the page by `cmd/build`: a language registered there reaches the menus and the badges with no change to the page. Keys on a selected cell: A adds above, B adds below, Alt+Enter runs and adds below.
- **Change a cell's language**: the language badge is the cell's own `<select>`. A change rewrites only the first word of the fence's info string. The text is not translated, and the cell says so. Then the cell runs again. Keys: M makes it Markdown, Y makes it code.
- **Delete, undo, move**: each cell's buttons, or D D, Z, and Ctrl+Shift+↑/↓. A delete is undone with **Undo delete** or Z rather than asked about. On a narrow screen the buttons fold behind **⋯**; on a touch screen they are always shown.
- **Open .md** reads a local file with the same rules. Files over 1 MiB are refused, with a message.

### Limits

An opened or edited notebook is untrusted. In the playground:

- **Time**: a cell may run for 30 s. Then its worker is killed, the cell says `stopped: the cell ran longer than 30s, the limit; its worker was killed` as the kernel's `--timeout` does, and the next run starts a fresh runtime.
- **Memory: no limit for Go.** (R, Fortran and Julia cells have bounds of their own; see their sections.) A WebAssembly worker cannot be given a heap bound that the page enforces while a cell runs: the worker's thread is busy and the page cannot read its memory. The kernel's `--memory` has no equivalent here; the browser's own limit (4 GiB for 32-bit WebAssembly) is the only one.
- **Size**: notebooks up to 1 MiB, when opened and after each edit (`engine.MaxNotebook`); `cmd/build` refuses larger examples.
- No network, no file system, no bridge to the page's JavaScript, in either language. Every figure goes through both sanitizers.

### Each cell says its language

Above each cell, a badge says which language runs it, **Go**, **R**, **Ruby**, **Fortran** or **Julia**, or that a **C** cell is not runnable yet. A Julia cell says *Julia · loads when run (~28 MB)* until its core is loaded. The badge is text, not a colour, and it is the cell's description for a screen reader. The language comes from the fence's info string (` ```go `, ` ```ruby `), as go-notebook's `format` package reads it, never from the code. While the runtime that runs the cell is not ready, the badge says so: *Go · loading the runtime…*, *Ruby · loading the Ruby runtime…*. It says *cannot run: the runtime did not start* if the runtime failed. A fenced block in any other language (` ```python `) is not a cell. It stays prose, shown as text under a badge that says *python · not run: shown as text*. Since v0.11.0 the editor highlights code (see [The code editor](#the-code-editor)), and the badge stays the cell's text description. `web/test/page.mjs` checks every example's badges, their wording before the runtime is ready, other fences, and their fit at 360 px.

### The code editor

Since v0.11.0 a code cell is the toolkit's `CodeEditor` drawn on a webcanvas surface, with [go-rouge](https://github.com/go-rouge/rouge) highlighting. Prose cells keep their `<textarea>`.

- **Accessibility.** Each cell is one textbox for a screen reader, named *Go cell N* (or the cell's language).
- **Browser behaviour.** IME input works, the browser's Ctrl+F finds code, a selection from prose into code copies, and the wheel scrolls the page (long lines scroll sideways).
- **Sizing and memory.** A cell is as tall as its content, and a cell that is off screen frees its drawing memory.
- **Text size.** Cells are set in Go Mono at **13 CSS px** (`editor.DefaultFontPx`, `Config.FontPx` to change it), the same size on a plain and on a dense display (the font is built at 13 x the device pixel ratio). Before, a cell used the toolkit's built-in 5x7 bitmap, a font for chrome: its text layer measured 8.25 CSS px and its rows 11 (`TestACellHasTheSameCSSMetricsAtDPR1AndDPR2` now asserts about 14.25 and 19).
- **Minimap.** A whole-cell overview sits on the right of a cell at least 480 px wide (hidden below, so a 360 px page keeps its text width), with a tick for each comment. Clicking it moves the caret to that line, Shift-click or a drag selects; it does not change the cell's height.
- **Line comments.** The gutter left of the line numbers shows a marker on each commented line. Click the gutter of a line (or press Ctrl+Shift+M for the caret's line) to add, edit or delete its comment in a panel under the line: type, Enter saves, Escape cancels, an empty comment is deleted. A comment stays on its line as the code is edited. Each marker is a button for a screen reader, *Comment on line N: text*. Comments are plain text, at most 256 per cell and 2000 characters each.
- **How comments are stored.** In the notebook's Markdown, as one HTML comment on the line right after the cell's closing fence, so they survive Download .md and Open, are invisible in any Markdown viewer, and do not change what the notebook runs (the comment is not in the cell):

  ````markdown
  ```go
  x := 21
  x * 2
  ```
  <!-- gonb:notes {"v":1,"notes":[{"line":2,"text":"doubled"}]} -->
  ````

  `line` is 1-based in the cell's code. go-notebook's `format` package keeps that line, byte for byte, as the first line of the prose after the cell; the page edits that prose without it (`engine.Cells` hands it to the code cell as `notes`, and `engine.Edit` writes it back, with an op `notes`), and a cell moved or deleted takes its comment with it. A comment that does not parse stays prose. The text is untrusted: the comment line is bounded to 1 MiB, notes to 256 and 2000 characters, control characters are dropped, and `<`, `>`, `&` and `-` are escaped so no text can close the HTML comment (package `notes`, fuzzed).
- **Fallback.** The page renders first with the plain `<textarea>` editor, and keeps it if the editor fails to load. The textarea has no comments: it keeps the ones the notebook has.
- **Size.** The editor adds 1.8 MB brotli (9.8 MB raw).

### While it loads

The Go core is 7.6 MB on the wire, the second (Ruby, R, Fortran) core about 16 MB, the Julia core 19.9 MB plus a 7.8 MB image (see [Julia cells](#julia-cells-run-in-the-page-in-a-third-core)). While the first one downloads, the page shows what go-notebook does: the [landing kit](https://github.com/go-fleettools/landingkit)'s loading carousel, the same component as the go-slides playground's, rendered by `cmd/build` with `landingkit.LoadingCarousel` (the kit executes its own Hugo partial, so nothing is copied here).

- Five cards: cells, the reactive kernel, Ruby cells, figures, export to HTML. Their words come from go-notebook's README and documentation, and each links to the page that says more. The pictures (`cards/<n>.svg`) are drawn by `cmd/build`: a Go cell's picture is what the engine gives for it when the site is built, the value it shows or its go-plot figure.
- It shows only while the core is **still coming over the network 300 ms after the download began**, and never for a core the browser already holds, however slow the machine is to start or compile it. Each core's URL carries a hash of its bytes (`playground.wasm?v=0123456789ab`, written by `cmd/build`), so a cached copy is right whatever its age. The worker first asks the cache (`fetch` with `cache: 'only-if-cached'`): a hit says `downloaded` at once and the carousel is never armed. Only a miss says `downloading`, which starts the kit's 300 ms (`"signal"`, landingkit v0.18.0), and the worker then reads a clone of the response to its end to say `downloaded`. v0.6.0 and v0.7.0 counted 300 ms from the page's script instead, so a worker that booted late on a loaded CI runner flashed the carousel for a cached core, and main's CI went red. `page.mjs` holds the worker back 800 ms with a cached core and asserts the carousel stays away.
- It floats in the corner, so the notebook does not move when it comes and goes, and it goes when the runtime is ready: it fades away, or, for a reader who is in it (hovering, focused, or a click in the last 6 s), waits with an **Open the notebook** button that moves focus to the notebook.
- The kit's WAI-ARIA carousel pattern: the rotation button first, labelled slides, dots as buttons; focus stops the rotation, hover pauses it. Under `prefers-reduced-motion` it neither rotates nor fades.
- It covers **the first wait only**, whichever core that is: a visitor who arrives on a Ruby notebook (`#3-ruby`) sees it during the Ruby core's download. Opening a Ruby notebook later does not bring it back: the reader is already reading a notebook, and the status line says *Loading the Ruby runtime…*.

### Ruby cells

A notebook may have ` ```ruby ` cells too, as in [go-notebook](https://github.com/go-notebook/notebook#ruby-cells). They run in [rbgo](https://github.com/go-embedded-ruby/ruby), a Ruby written in Go, with the [go-scikit bindings](https://github.com/go-scikit/ruby): `Stats`, `Special`, `Optimize`, `Integrate`, `DataFrame` and `Plot` over the same compiled libraries the Go cells import, and rbgo's `NDArray`.

- **The Ruby is loaded only when it is needed.** The Go core (`playground.wasm`) has no Ruby in it. A second core, `playground-ruby.wasm`, holds both languages: the Go core plus rbgo's `rbgo_core` build and the bindings. The page asks for it only when the open notebook has a Ruby cell, so a visitor who runs only Go never downloads it. `web/test/page.mjs` checks this.
- **Variables cross between the languages.**
  - A Go variable a Ruby cell reads is set as a Ruby local. An `*ndarray.Array` stays the same NDArray, and a `[]float64` becomes an Array.
  - A Ruby local becomes a Go variable typed from its value: `float64`, `[]float64`, `*ndarray.Array`, or the go-scikit value itself (`stats.TTestResult`, `*plot.Figure`, …). A type of a package the playground does not have is `any`.
  - A Ruby cell's methods and constants stay Ruby's, and so does a local named like a Go builtin (`len`).
- **Errors** read as for Go cells: `line 2: divided by 0 (ZeroDivisionError)`, then `at line N` for each frame in the cell.

### Versions of the languages in the page

go-notebook v0.27.1 (this page), with go-embedded-r v0.22.0 for R, go-embedded-julia v0.29.0 for Julia (Int64, Int32 and Float32 memory is held as typed Go slices, and the image format changed; a closed VM releases its Base image; a `@generated` function runs, and `sha1`, `sha256` and `sha512` give the standard digests: `bytes2hex(sha256("abc"))` is `ba7816bf…15ad`, held by `engine`'s `TestJuliaGeneratedAndSHA256RunInTheLimits` and by `page.mjs`) (it runs in the page, in a third core), and go-embedded-fortran v0.31.0 for Fortran.

### Julia cells: run in the page, in a third core

A ` ```julia ` cell runs, on [go-embedded-julia](https://github.com/go-embedded-julia/julia)'s interpreter compiled to WebAssembly, as in [go-notebook](https://github.com/go-notebook/notebook#julia-cells). No `julia` binary, no server.

- **A third core, loaded only when a Julia cell is run.** `playground-julia.wasm` is built with `-tags=ruby,rbgo_core,julia`: the second core plus the interpreter (89.5 MB raw, **20.7 MB gzipped** at level 9, against 70.8 MB / 16.4 MB for the second core), and the interpreter boots from go-embedded-julia's Base image, a second download (25.8 MB, **7.8 MB** gzipped as `julia-image-v0.29.0-6f1aaf83.bin.gz`, 7,793,640 bytes as `cmd/build` wrote it; the digest is pinned in `engine.JuliaImageDigest` and the kernel checks it over the bytes before it decodes them). About **28 MB** over the wire in all. Opening a notebook with Julia cells, and the page's own first run of it, run the cells above the first Julia cell and download nothing for Julia: those cells say *Not run yet: Run loads Julia (~28 MB, about 20 s)*. Run does, and the cell shows the progress. The default and second cores never fetch either file (`web/test/page.mjs` asserts it on every request of the page and its workers). If loading fails (network, out of memory) the cells that asked say why, the run goes on in the cores of the other languages, and reloading the page tries again.
- **Cost, measured in headless Chromium** (`page.mjs` prints it): 16 to 18 s from Run to the first result inside `page.mjs` on the laptop and 22 s on a CI runner (9 s in a bare page on the idle laptop), with the files on localhost, so a real network adds the download, then milliseconds a cell; the worker's WebAssembly memory is about 750 to 850 MiB after the first run (it was about 1.1 GiB with v0.17.0), and the browser's renderer about 2.4 GB resident. With v0.20.0 on the laptop: 28.0 MB over the wire (core 20.2 MB gzipped as GitHub Pages sends it, image 7.8 MB), 10.9 s from Run to the last cell of the Julia example inside `page.mjs`, and 25 to 45 ms for each run after it; the page's *about 28 MB, about 20 s* is kept, as it covers a slower machine and a cold cache.
- **Limits**, as for R: `engine.JuliaLimits` is 512 MiB of arrays (counted as the kernel counts them, 16 bytes an element; no array over 2^24 elements), 20 million statements, 20 s (since v0.24.0 the image carries the type inference of a matrix display, so a first `A * A` fits: it cost about 70 million statements with v0.22.0, and `engine`'s `TestJuliaMatrixProductRunsInTheLimits` holds it; R's is 10: a Julia cell compiles what it uses the first time, and an ordinary cell took over 10 s on a CI runner; it stays under the page's 30 s watchdog) and 16 MiB of output. A cell that sleeps or spins ends with `stopped: the Julia cell ran longer than 20s, the limit` (or the statement count, whichever comes first), the next cells are skipped, and neither the worker nor the kernel is killed. Deep recursion is a Julia error, not a lost core: measured in Chromium, 1,000 deep works and 10,000 and 100,000 deep, and infinite recursion, end with `ERROR: StackOverflowError:`. Since go-embedded-julia v0.27.0 a closed VM releases its Base image ([#130](https://github.com/go-embedded-julia/julia/issues/130)): the native `engine` tests, which boot and close many kernels in one process, peak at 1.95 GB resident instead of 3.90 GB (`/usr/bin/time -l go test ./engine`, one run on the same machine); the page keeps one kernel and is unchanged. With v0.28.0 (typed Int64, Int32 and Float32 memory) the same command peaked at 2.05 GB in one run at a 1-minute load of about 40, against 1.95 GB for v0.27.0: no gain in this suite, which does not stress integer memory; treat the difference as within the noise of one loaded run. With v0.29.0 (native upper- and lowercase of non-ASCII strings) the whole `go test ./...` peaked at 2.09 GB in one run at a 1-minute load of about 70: again within the noise.
- **A run starts with `Kernel.Reset`** ([go-embedded-julia#93](https://github.com/go-embedded-julia/julia/issues/93), v0.19.0; since v0.20.0 it also stops the tasks and timers a cell started, [#104](https://github.com/go-embedded-julia/julia/issues/104): on v0.19.0 a task parked on its timer woke in the next run and broke it and the kernel). The Julia core boots one kernel (before it says it is ready) and keeps it: each run that executes a Julia cell begins by putting it back as it was booted, which costs what the cells changed and not the image. A `struct` or `const` a notebook defines is defined again without error, no variable survives from one run to the next, and the generator's state is back (the first `rand()` of a run is the same after a seeded run: re-checked with v0.26.0, where seeded generators differ by seed, by `engine`'s `TestJuliaRunsAreReset`). Measured in headless Chromium (`page.mjs`, 30 runs in one worker): a run takes 25 to 45 ms (the first, with the load, about 11 s), no worker is replaced, and the wasm memory stays at 844 MiB over the 30 runs (with v0.19.0 it was flat in one run and 752 to 826 MiB in another, the Go heap before the collector's pace catches up; a longer probe stopped at 809 MiB), and a task or a periodic `Timer` of one run does not reach the next (`page.mjs` 1g and `engine`'s `TestJuliaTaskOfAnEarlierRunDoesNotReachTheNext`, `TestJuliaTimerOfAnEarlierRunDoesNotFireInTheNext`). A boot kept about 250 MiB in v0.18.0 and about 1 GiB in v0.17.0, and the twelfth boot in one instance ran out of the 4 GiB. The worker is replaced in two cases only, made when it is idle (*Restarting Julia to free memory*, about 10 s, core and image from the browser's cache): a Reset that had to load the image again (`ResetInfo.Reloaded`: the cells changed over 260,000 logged writes, which a cell cannot do within the page's 20 million statements) or that failed. `page.mjs` asserts no replacement over the normal runs; neither case can be reached from the page, and the shipped core has no test hook, so `engine`'s `TestJuliaResetReloadsOrFails` covers them natively (a Reset that reloads, and one that fails on a closed kernel: the run's answer is right and the replacement is owed). What Reset does not undo (open files, the clock, the type caches) is in its documentation; a cell has no files here.
- **Julia variables stay in Julia in the page.** In go-notebook (`notebook run`) they cross to Go cells and back (`jcells`). In the page they do not, in either direction: Go and Julia cells are two interpreters of one core that exchange no values. A cell that reads one fails with the other language's own message (`undefined: total`, `UndefVarError`) and a note naming the cell and saying why (`engine`'s `crossNote`, from go-notebook's graph). Crossing is feasible here, since both live in the third core, and needs the typed-value mapping of `jcells` and the kernel's `Has`/`TypeOf` (go-embedded-julia v0.18.0, released, and pinned here; the crossing itself is not done).
- A syntax error is the checker's, at its line and column: ``line 2:8: syntax error: Expected `)` or `,` ``; an exception is `ERROR: ` and Julia's text. The REPL's soft scope holds (a loop at the top of a cell assigns to its global), and the value of the last expression is shown.
- `engine.CheckOnly` no longer names Julia (only C is check-only); `RunUpTo` names Julia in its `switch`, so a Julia cell never reaches the Go evaluator, in a build without the runtime too (`TestJuliaNeverReachesGo`).
- The example: [`examples/notebook/4-julia.md`](examples/notebook/4-julia.md), the site's `#4-julia` notebook; `cmd/build` runs it natively (the image is fetched once into the user's cache directory) and writes the compressed image next to the third core.

### Fortran cells: run in the page

A ` ```fortran ` cell runs, with [go-embedded-fortran](https://github.com/go-embedded-fortran/fortran)'s evaluator compiled to WebAssembly, through go-notebook's own runner (`fcells.Session.Eval`, so the output and the errors are formatted in one place for the kernel and the page). There is no `gfortran` and no server.

- Its badge reads *Fortran*, and the + menu offers it among the languages that run (both come from go-notebook's registry; `engine.CheckOnly` lists only C). What the cell prints (`print *`, `write`) is the output, followed by what it writes to standard error; a failure is the evaluator's own, with its line and column, and stops the run.
- Modules, procedures, derived types and variables persist from one Fortran cell to the next (one session per notebook). They stay Fortran's, as in go-notebook (`analysis.Isolated`): a Go cell cannot read what a Fortran cell declares, and the other way round (`TestFortranCellsAreIsolated`).
- **Limits.** A tab must not freeze, so `engine.FortranOptions` bounds each cell: 200 million DO iterations and procedure calls (go-notebook's default is 2^32, about a minute natively), 10 s, under the page's 30 s watchdog (`?cell-limit=`), and 16 MiB of output to standard output and error together, and a counted memory budget of 512 MiB (`MaxAlloc`, R's): every variable, array, derived-type object and character component is charged before it is allocated and credited by `deallocate`, the return of a procedure and the reassignment of an allocatable, so `allocate(a(2**28))`, two arrays of 2^25 integers, 100000 objects with a 64000-byte array component, objects with a 1 MiB character component and a 2 GiB array constructor are all `memory limit exceeded`, before anything is allocated (the count is the notebook's Fortran only; R's memory in the same core has its own bound). The playground pins go-embedded-fortran v0.31.0, which refuses with a message, instead of running with wrong results, a type with final procedures or generic assignment, operator or derived-type I/O bindings, an assumed-length `character(*)` function result, and `value` on an array or derived-type dummy. The counted budget is from v0.23.0, the owner of a copy and the temporaries of a statement from v0.24.0, a loop condition's temporaries from v0.24.1, and every run-time allocation of the evaluator is charged or bounded since v0.24.2 (constructors and sections among them, held by a test that lists them). Pointers (v0.27.0 to v0.30.0) stay inside the budget:
  - **A target allocated through a pointer** is charged to the session's heap and credited only by `deallocate`. `nullify`, or pointing the pointer elsewhere, credits nothing, so a target nothing reaches any more stays counted: a bounded over-count, on the safe side.
  - **Reassigning a pointer** charges nothing.
  - **A pointer that outlives the procedure of its target** keeps it, and that is counted (a module's, a caller's or a host's pointer, or a function's pointer result, to a procedure's local). A local array stays charged to the heap (since v0.29.0). v0.27.0 credited it on return, so a pointer kept 256 MiB alive while another 256 MiB passed the 512 MiB bound. A local scalar moves into an 8-byte box of its own (since v0.30.0). In v0.29.0 the pointer held the procedure's whole frame and its arrays, uncounted, which was go-notebook's review finding.
  - **A pointer that dies with its target's procedure** keeps nothing (v0.30.0; v0.29.0 charged such an array to the heap on every return).
  - **`page.mjs` checks** the refusal, that the same array with no pointer is credited, and that eight calls with a 400 MB local array, each leaving a module pointer on a local scalar, run without killing the core.
  - **SAVE in a procedure** is refused (v0.29.0): it was accepted and ignored. The evaluator weighs a call under WebAssembly by the nesting of its statements (since go-embedded-fortran v0.23.0, the weights of the nested calls bounded by 1500): Chromium's default stack overflows at 2000-2500 nested calls of a plain function and at 150-199 with 29 levels of nesting, a RangeError that kills the core, and `f(100000)` is `procedure f: more than N nested calls` instead. An endless `do` ends with `step limit reached: the cell ran too many loop iterations and calls` after about 4 s in Chromium, the next cells are skipped, the worker is not killed and the page stays usable (`TestFortranLimitsStopARunawayCell`, and `fortranLimitChecks` in `web/test/page.mjs` on the real page, which also runs a runaway recursion and two memory bombs and asserts the evaluator's own error and no worker restart).
- **The host is out of reach.** The evaluator has no file or environment access (`TestFortranCellSeesNothingOfTheHost`).
- **The evaluator is in the second core only**, with the parsers and R's evaluator, the rule R follows: `playground-ruby.wasm` is 66,213,879 bytes before and 67,554,836 with it (+1,340,957, +2.0%; 15,309,459 and 15,584,963 gzipped -9, +275,504, +1.8%). `playground.wasm` (30,311,872 bytes) is unchanged but for a 357-byte stub (7,475,177 and 7,474,893 gzipped). A notebook with a Fortran cell loads the second core, as for Ruby, R or Julia (go 1.27.4, `GOOS=js GOARCH=wasm`, `-trimpath -ldflags='-s -w'`). No lazily loaded third core: the second core is already loaded for the Fortran parser, and a third would only add a fetch.
- The example: [`examples/notebook/7-fortran.md`](examples/notebook/7-fortran.md), the site's `#7-fortran` notebook, with real output.

### R cells: run in the page

A ` ```r ` cell runs, with [go-embedded-r](https://github.com/go-embedded-r/r)'s evaluator compiled to WebAssembly, through go-notebook's own R runner (`rcells.Session.Eval`, so the output, the warnings and the errors are formatted in one place for the kernel and the page). There is no external `R` and no server. `engine/langs.go` is gone: the page's R is the registry's.

- Its badge reads *R*, and the + menu offers it among the languages that run. Neither needed a change to the page: both come from go-notebook's registry.
- What the cell prints is the output, with the value of its last expression as R prints it; what it writes to standard error (`message`) and its warnings follow, as `Warning message:` and the call. An error fails the cell, in R's own `Error in call : message`, and stops the run. A syntax error is `syntax error: unexpected symbol (line 2)`.
- R variables persist from one R cell to the next (one session per notebook). They stay R's, as in go-notebook (`analysis.Isolated`): a Go cell cannot read what an R cell assigns (it says `undefined: …`), and an R cell cannot read a Go variable. Nothing is `blocked` for R any more.
- **Limits.** A tab must not run out of memory or freeze, so `engine.RLimits` bounds each cell: 512 MiB of vector storage in total (copies counted), 20 million calls and loop iterations, and 10 s, under the page's 30 s watchdog (`?cell-limit=`). `while (TRUE) 0` ends with `Error: evaluation step limit reached`, `x <- c(x, i)` in a loop with `Error: memory limit exceeded: more than 536870912 bytes of vectors allocated`, runaway recursion with `evaluation nested too deeply`, at 300 nested evaluations (go-embedded-r's own default under `GOOS=js` since v0.17.1, not its native 5000: the page no longer pins a bound of its own, `engine.RDepth` is gone). The same counter bounds the native walkers, so a 50,000-deep list under `identical` or `unlist` is an R error (`C stack usage … too close to the limit`) too: before v0.17.1 it overflowed Chromium's call stack, killed the core and made the page restart it. The next cells are skipped, the worker is not killed and the page stays usable (`TestRLimitsStopARunawayCell`, and `rLimitChecks` in `web/test/page.mjs` on the real page).
- **The host is out of reach.** The files a cell writes are a private in-memory tree (at most 64 MiB) and `Sys.getenv()` is empty (`TestRCellSeesNothingOfTheHost`; go-notebook's `rcells` has `TestFilesAreSealedFromTheHost`).
- **Not available yet**, in go-embedded-r itself: packages (`library`), graphics and linear algebra (`solve`, `qr`). The output is text: a figure from R is not displayed.
- The evaluator is in the second core only, with the parsers: `playground-ruby.wasm` is 59.0 MB before and 63.5 MB with it (+4.5 MB). `playground.wasm` (30.2 MB) is unchanged. A notebook with an R cell loads the second core, as for Ruby or Julia.
- The example: [`examples/notebook/5-r.md`](examples/notebook/5-r.md), the site's `#5-r` notebook, with real output.

### C cells: checked, not run yet

A ` ```c ` cell is parsed and checked as in [go-notebook](https://github.com/go-notebook/notebook#c-cells-checked-not-run-yet) (v0.14.0), with [go-embedded-c](https://github.com/go-embedded-c/c)'s front end (cc/v4) compiled to WebAssembly. It does not run: go-embedded-c has no code generation yet (its milestone M2).

- Its badge reads *C · not runnable yet*, and the + menu offers it: both come from go-notebook's registry. The editor highlights it with go-rouge's C lexer (`editor.TestACCellIsHighlighted`).
- **Cells are not independent.** A C cell sees the typedefs, macros, tags and declarations of the C cells before it, so the engine checks the whole notebook once (`engine/checked.go`) and reads each cell's errors from that, never a cell alone: `myint v = N;` is fine after the cell that has `typedef int myint;` and `#define N 3`, and an error alone.
- A syntax error is shown at its line and column of the cell, in the front end's words: `line 2:11: unexpected identifier, expected ';'`.
- A well-formed cell says *C cells are not run yet (go-embedded-c M2: code generation)*, with the typed status `notrun`; the cells that read what it defines, C cells included, are `blocked`. Only C variables cross to the other languages. `cmd/build` accepts both, as for Julia and R.
- **Untrusted source.** go-embedded-c turns a front-end hang or panic into a diagnostic, and go-notebook bounds a cell (1 MiB, 256 nested brackets, 65536 tokens of macro expansion). `engine.TestCCellsAreBounded` runs a macro that doubles 40 times and an oversized cell and asserts an error in under 90 s (0.2 s natively, 11 s under qemu); the error offset a parser reports is clamped to the cell.
- The example: [`examples/notebook/6-c.md`](examples/notebook/6-c.md), the site's `#6-c` notebook.
- **The parser is in the second core only.** `playground.wasm` goes from 30,167,678 to 30,199,794 bytes (+32 KB, +0.1%, the go-notebook v0.9.0 to v0.14.0 update) and `playground-ruby.wasm` from 54,808,251 to 59,038,519 bytes (+4.2 MB, +7.7%; 12.8 to 13.6 MB gzipped -9, +6.4%), both with the update from go-notebook v0.9.0 and go-embedded-r v0.1.0 to v0.13.1 included (go 1.27.4, `GOOS=js GOARCH=wasm`, `-trimpath -ldflags='-s -w'`). `web/test/page.mjs` checks the badge, the blocked cell and the independent one.

### Figures are data

A notebook can come from anyone (a visitor opens a file), and a cell can show any SVG it likes: a Go type's `SaveSVG` or a Ruby cell writes whatever text it wants. So a figure reaches the page through two sanitizers:

- [`engine.SanitizeSVG`](engine/svg.go) rewrites it through an allowlist of SVG elements, attributes and style properties. It drops scripts and style sheets, event handlers, animation, foreign objects, and every reference outside the document: an `href` that is not a `#fragment` or an embedded PNG/JPEG/GIF, and a `url()` that is not `url(#…)`. A figure that is not well-formed XML, over 32 MiB or nested over 256 deep is shown as text. Each hostile class has a regression test, and `FuzzSanitizeSVG` (run in CI) checks that the output always parses, holds only the allowlist and comes back unchanged when sanitized again.
- The page checks the parsed DOM again before inserting it.

### Deploying it on a site

A site keeps its notebooks and a small Go module that pins the playground:

```
playground/
  go.mod          require github.com/go-notebook/playground v0.6.0
  tools.go        //go:build tools — import _ "github.com/go-notebook/playground/cmd/build"
  notebooks/*.md
```

To pin or bump the version, `go get` **the package**, not the module:

```sh
cd playground && go get github.com/go-notebook/playground/cmd/build@v0.6.0
```

`go get github.com/go-notebook/playground@v0.6.0` updates `go.mod` but records in `go.sum` only what the module's own packages need, not what `cmd/build` imports. Since v0.3.0 that includes the landing kit (`github.com/go-fleettools/landingkit`, for the loading carousel), and the deploy then fails with `missing go.sum entry for module providing package github.com/go-fleettools/landingkit`. Getting the package records the sums of everything `go run …/cmd/build` compiles. `go mod tidy` does the same, because `tools.go` imports the package.

and its deploy workflow builds the page into the site, from that pinned version:

```sh
cd playground && go run github.com/go-notebook/playground/cmd/build \
    -o ../public/playground --org go-statistics --home https://go-statistics.github.io/ \
    --accent '#9e520f' --accent-dark '#f2b36b' notebooks/*.md
```

The flags are POSIX: `-o`/`--out`, `--org`, `--home`, `--accent`, `--accent-dark`, `--libraries`, plus `-h`/`--help` and `--version`. The single-dash long spelling of earlier releases (`-org x`) is still read, with a note on stderr, so existing workflows keep working.

The WebAssembly is never committed: every deploy builds it from the version `go.mod` and `go.sum` pin.

## Size and speed

Measured on the live pages on 2026-10-17, v0.1.0 (headless Chromium from a fresh profile, so with an empty browser cache, from a workstation in Europe):

| | |
|---|---|
| `playground.wasm` on the wire | **7.56 MB** (7 561 584 bytes; GitHub Pages serves it `Content-Encoding: gzip`, `Content-Type: application/wasm`); 29.8 MB uncompressed |
| page load → runtime ready → first result | **0.73–0.80 s → 0.81–0.85 s** on the first visit (the CDN cold); 0.22–0.36 s → 0.26–0.43 s on the next ones |
| one run of an example | 7 ms (quadrature) to 220 ms (the stiff ODE, 32 000 interpreted right-hand-side calls) |

`node web/test/page.mjs https://go-statistics.github.io/playground/` measures it again.

Where the size goes, measured by building without each part: the interpreter with the standard library and go-ndarray, 3.6 MB compressed; go-plot (its DejaVu Sans faces, go-tex's math fonts, the rasteriser) 2.5 MB; go-statistics 0.6 MB; go-numerics 0.5 MB. yaegi calls methods by name through `reflect`, so the linker keeps every exported method of every type the tables reach: it cannot drop what a notebook might call.

Interpreted code is much slower than compiled code — a loop of a million float additions takes about 36 ms in the interpreter, natively, against well under a millisecond compiled — which is why the libraries are compiled in, and why a notebook should hand them whole arrays and functions rather than loop itself.

## What works

- Statements, `:=`, loops, closures, functions, methods, struct types, interfaces, goroutines and channels, `defer`, labels: the cells are Go.
- **Calling the libraries**, including with Go functions: `optimize.CurveFit(model, …)`, `integrate.SolveIVP(f, …)`, `stats.Bootstrap(…, statistic, …)`, `integrate.Quad(func(x float64) float64 {…}, …)`. The callback is interpreted; the solver is compiled.
- **go-statistics' generic functions.** yaegi cannot export a generic function (it has no value until its type parameters are fixed), so `yaegi extract` leaves out every one, and most of stats is generic (`Mean[D Data]`, `FitNormal[D Data]`, `TTestInd[D Data]`…). [`internal/genwrap`](internal/genwrap/) writes an instantiated wrapper for each of the 89 (`go generate ./symbols`; a test fails when they are not what it writes), in which:
  - a parameter that is the data (`x D`, `samples ...D`) is an `any` that takes a `[]float64`, a `*ndarray.Array` of any shape and dtype (read row-major as float64, as stats reads it) or a `[]int`: `stats.Mean(xs, nil)`, `stats.Mean(arr, nil)` and `stats.TTestInd(a, b, nil)` all work;
  - every other use of the type parameter is `[]float64`: `stats.ZScore(arr, nil)` returns a `[]float64`, not an array of `arr`'s shape, and `stats.Bootstrap` takes a `[][]float64`.
- go-ndarray's three generic functions: `ndarray.Data(a)` (a `[]float64` view; `ok` is false for another dtype), `ndarray.Item(a, i…)` (a float64), and `ndarray.FromSlice(s, shape…)` for a slice of any element type an array holds (a `[]int` becomes int64).
- A type the notebook declares with a `String` method prints through it, with `fmt` and when shown.

## What does not

These are yaegi's limits, met while writing the examples, and listed so that nobody has to find them again:

- **Generic functions declared in a cell** work only in simple cases: with two type parameters, inference goes wrong (`Map[T, U any]` called with a `func(int) string` fails with `cannot use type func(int) string as type func(int) int`).
- **`slices`, `maps` and `cmp`** come from yaegi's copy of their Go 1.22 source, and only part of it compiles: `slices.Contains`, `slices.Index`, `slices.Equal` and `cmp.Compare` work; `slices.Sort`, `slices.Max`, `slices.Reverse`, `slices.Sorted`, `maps.Clone` and `maps.Keys` do not. Use `sort.Float64s`, or the libraries.
- **The float constants of compiled packages are `float64` values**, not untyped constants. yaegi refused to mix an untyped constant of a compiled package with one of the notebook (`math.Pi * 50.0` was `mismatched types untyped float64 and untyped float`), so the tables give them as `float64`: `2 * math.Pi`, `math.Pi * 50.0`, `const tau = 2 * math.Pi` and `var x float32 = math.Pi` work, `const c float32 = math.Pi` does not (`constant definition loop`): write `float32(math.Pi)`.
- An unexported field of a struct the notebook declares shows as `X` + its name (`{A:1 Xb:2}`): yaegi exports it to build the type with `reflect`.
- No `os`, `net`, `unsafe`, `reflect`, `syscall` or `testing`. An import of a package the playground does not have says which ones it has.
- Cells run in document order: all of them, or a cell and every cell above it. go-notebook's kernel orders cells by what they use and runs only what changed. The playground runs the notebook again, which takes milliseconds, so the page always shows the state the code makes. A cell may define a name again (yaegi allows it); the kernel would refuse.
- A yaegi defect that crashes the interpreter is caught and reported as `the interpreter failed on this code (a yaegi defect)`, rather than taking the page down.

## Tests

`go test ./...` runs every example notebook headlessly and compares each cell's output with [`engine/testdata/golden`](engine/testdata/golden/) (numbers to 1e-9 relative or 1e-11 absolute, so that a last-bit difference between architectures is not a failure; `-update` rewrites them); it tests the cell conventions and each patched yaegi defect, the symbol tables (every generated wrapper is called, every interface wrapper reaches its function) and `cmd/build`, which builds the real WebAssembly core. Coverage is 100% outside `internal/yaegi`. CI also builds both example sites and runs [`web/test/page.mjs`](web/test/page.mjs) in headless Chromium: the page loads, every example runs, every cell gets a result, none fails, and every figure is an `<svg>`. It drives the loading carousel first, with the core's request held back for 5.2 s: shown on a cold load, rotating and fading; never on a second load from the cache (the local server is not asked for the core again); worked with Tab, Enter and Space, the Start button waiting for a reader in it; still and unfaded under reduced motion. The same script checks a deployed playground: `node web/test/page.mjs https://go-notebook.github.io/playground/`. A deployed page has the code editor, so the editing checks drive its accessible surface (webcanvas's text layer, a `role="textbox"` named for the cell, after its a11y mirror) instead of a textarea; locally the editor is not served unless the script is run with `--editor` (CI runs both). The [`live`](.github/workflows/live.yml) workflow runs it against the deployed go-notebook playground every day, and on demand after a Pages deploy (Actions, live, Run workflow).

## License

BSD-3-Clause. See [LICENSE](LICENSE). `internal/yaegi` is yaegi's code, under the Apache License 2.0: see [its LICENSE](internal/yaegi/LICENSE).
