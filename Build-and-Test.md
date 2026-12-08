# Build and Test

| Where | Command (from `wayforge/`) |
|---|---|
| Windows | `cmake -S core -B build/desktop` · `cmake --build build/desktop --config Release` · `ctest --test-dir build/desktop -C Release` |
| Windows, one step (Visual Studio 2026) | `core\script_build_and_run.bat Release` |
| Mac / Linux | `bash core/script_build_and_run.sh Release` |
| Docker (from the repo root) | `docker compose build` · `docker compose run --rm test` |

All 7 tests should pass: `100% tests passed out of 7`.

## Engine tests
| Test | Checks |
|---|---|
| `wf_core_test` | maths, ids, files |
| `wf_doc_test` | building data, save and load `.wfb` |
| `wf_image_test` | ink vs paper, straightening, PNG |
| `wf_vector_test` | SVG, line tracing, clean-up, room loops |
| `wf_read_test` | walls, doors, rooms |
| `wf_graph_test` | walking paths and routes |
| `wf_api_test` | the DLL loads |

## Golden-file tests
`tools/run_golden.py` converts known floor plans and `tools/compare_golden.py` checks the result against saved answers, so a change to the engine can't quietly change what it finds.

## On every push (GitHub Actions)
- Engine built and tested on **Windows** and **Ubuntu**: unit tests, a `wf_cli` smoke run, golden-file tests
- The same build in **Docker**
- The **websites**: Studio and Navigator built, Studio server checked

## Trying the engine by hand
```
wf_cli build mybuilding.wfb L1.png L2.png --name "My Building" --scale 0.02 --floor-height 4.5
wf_cli info mybuilding.wfb
wf_cli route mybuilding.wfb L1-05 L2-02 --step-free
wf_cli debug L1.png out/        (a picture of every step, to see where a plan goes wrong)
```
Every command and option: `wayforge/docs/wf_cli.md`.
