# Setup

## Install
| Tool | Version |
|---|---|
| Git + Git LFS | latest |
| CMake | 3.16 or newer |
| Visual Studio | 2026 (v18), "Desktop development with C++" |
| Python | 3.x |
| Unity (Studio) | 6000.6.0f1 |
| Unity (app) | 6000.0.70f1 + Android Build Support |
| Docker | optional |

## Get the code
```
git lfs install
git clone <repo URL>
git lfs pull
```

## Build (close Unity first)
```
wayforge\core\script_build_and_run.bat
```
Should end with `100% tests passed out of 7` and `=== OK ===`. The DLL is copied into Unity automatically.

## Open the Studio
Unity Hub → Add → `wayforge/unity` → menu **Wayforge → Studio**.