# Build and Test

**Windows:** `wayforge\core\script_build_and_run.bat`
**Linux/Mac:** `./wayforge/core/script_build_and_run.sh`
**Docker:** `docker compose run --rm test`

## Tests (7)
| Test | Checks |
|---|---|
| wf_core_test | maths, ids, files |
| wf_doc_test | building data, save and load |
| wf_image_test | image threshold, straightening, PNG |
| wf_vector_test | SVG, line tracing, clean-up, room loops |
| wf_read_test | walls, doors, rooms |
| wf_graph_test | navigation graph |
| wf_api_test | DLL loads |