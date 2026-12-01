# BaoPai whitepaper

`baopai.tex` is the paper; `baopai.pdf` is its build. Every functionality section has the same parts:
Description, Design rationale, Testing, Performance, Ecological usage, Threat model assessment, Conclusion.

## What is written and what is measured

| Part | Source | Where |
|---|---|---|
| Description, rationale, conclusion | written by hand | `baopai.tex` |
| Test results, performance, ecological usage tables | **generated** from measured runs | `parts/data/<label>-{tests,perf,eco}.tex` |
| Narrative and threat assessment per section | written by hand | `parts/<label>.tex` |
| Measured runs | JSON, tracked in git | `data/tests-*.json`, `data/bench.json`, `data/bench-index/*.json` |

Never edit `parts/data/`; regenerate it.

## Regenerate

```
./regen.sh                 # blocks tests gen, then the PDF   (about 10 minutes)
./regen.sh all             # adds the network tests, the benchmarks, and the audit gate, then the PDF
./regen.sh bench           # only the benchmarks; the Mac must be unplugged and idle
./regen.sh --no-pdf gen    # skip the PDF rebuild (it is rebuilt after every run by default)
./regen.sh check           # fail if a cited test is missing/failing/miscounted or a section has no benchmark
./regen.sh --fix-counts gen   # also correct the per-file test counts quoted in the text
```

Run it on the reference machine (MacBook Air M2, 8 GB, on battery). Then review `git diff docs/whitepaper`
and commit the data together with the source commit it measured:

```
git add docs/whitepaper && git commit -m "whitepaper: regenerate data at $(git rev-parse --short HEAD)"
```

Each JSON records the source commit, the machine and the power state, so any number in the PDF can be traced to a run.
`data/audit.json` lists anything cited in the text that the run did not confirm.

## Themed digests

The same source also builds five shorter papers, each the same part of every functionality section:

| Digest | Parts kept from every section | Extra |
|---|---|---|
| `baopai-whitepaper-theory.pdf` | Description, Design rationale, Conclusion | chapter introductions, glossary |
| `baopai-whitepaper-performance.pdf` | Performance | capacity and method appendices |
| `baopai-whitepaper-ecology.pdf` | Ecological usage | capacity and method appendices |
| `baopai-whitepaper-security.pdf` | Threat model assessment (with residual risk and telemetry) | none |
| `baopai-whitepaper-assurance.pdf` | Testing | test results and method appendices |

```
./regen.sh editions                      # build and stamp all five (also done by ./regen.sh pdf)
python3 tools/export_editions.py --list  # what each keeps
python3 tools/export_editions.py --only ecology   # write edition-ecology.tex only
```

`tools/export_editions.py` cuts the full paper at its part markers (`\fdesc`, `\frat`, `\ftest`, `\fperf`,
`\feco`, `\fthreat`, `\fconc`); nothing is rewritten, and the generated tables are the paper's own, so a digest
cannot disagree with the full paper. A reference to a section part that a digest leaves out reads "(in the full paper)".
To add a digest, add one entry to `EDITIONS` in the script. The generated `edition-*.tex` and `.pdf` files are not tracked.
