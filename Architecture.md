# Architecture

| Part | Job |
|---|---|
| wf_core | basics: errors, logging, maths, files |
| wf_doc | building data + save/load .wfb |
| wf_image | load picture, find ink vs paper |
| wf_vector | picture → straight lines, SVG import |
| wf_read | lines → walls, doors, rooms |
| wf_graph | navigation graph (not used yet) |
| wf_api | the DLL that Unity calls |
| Unity Studio | the editor tool |
| Android app | the phone app prototype |

The C++ engine has no Unity code, so it also runs on Linux, Docker and Android.

**Libraries:** nlohmann::json (save files), pugixml (SVG), stb (images, tools only). All are on the approved list. No OpenCV.