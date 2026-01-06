
# KiCAD Automation — Autorouting & Placement Plugin
***(To be Updated)***

A KiCad plugin prototype to automate component placement and PCB autorouting workflows. This repository contains the plugin scaffold, notes, and example files to help prototype automated layout flows for KiCad boards.

**Status:** Prototype / Early development

**Goals:**
- Provide automated placement strategies for common component families.
- Invoke autorouting passes (integrating with KiCad routing tools or external routers where applicable).
- Expose a simple UI and a scripting API for batch processing.

Features
- Component placement presets (grid, constraints-based placement, manual anchors).
- Autoroute orchestration that runs one or more routing backends and imports results.
- Scripting-friendly functions to integrate into CI or batch flows.

Requirements
- KiCad 6.x or newer with scripting support enabled.
- Python 3.7+ used by KiCad's scripting environment.
- Optional: External autorouters (FreeRouting or other third-party tools) if you want advanced routing.

Installation

1. Copy the plugin folder (the plugin script/entrypoint you are developing) into KiCad's Action Plugins directory for your KiCad version or into the user plugins/scripts path documented by KiCad.
	 - On Windows this is typically under your KiCad user data or AppData paths for the installed KiCad version; consult KiCad docs for the exact path for your version.
2. Restart KiCad (PCB Editor) so the plugin is discovered.
3. The plugin will appear in the PCB Editor under Tools → External Plugins (or the Action Plugins menu). Run it from there.

Usage

- From the PCB Editor: Tools → External Plugins → KiCAD Automation → Choose an action (Place Components, Run Autoroute, or Batch Script).
- From the Scripting Console: import the plugin module and call the exposed helper functions. Example (adapt to actual module names created during development):

```python
# Open the board from the running PCB Editor instance
import pcbnew
board = pcbnew.GetBoard()
# Call into the plugin's API
# from kiCad_automation import place_components, run_autoroute
# place_components(board, strategy='grid')
# run_autoroute(board, backend='internal')
```

Development notes
- Repository layout (overview):
	- `Pilot/` — KiCad board files and in-repo assets used during development.
	- `Resources/` — Notes, research and design decisions (Implementation.txt, Research.txt).
	- `Pilot-backups/` — Backup files created by KiCad while iterating.
- Design considerations: keep placement logic deterministic and rule-driven so results are reproducible. Provide hooks to export/import constraints to keep placement/routing decisions auditable.
- Testing: exercise the plugin against small example boards in `Pilot/` before running on complex designs.

Contributing
- Please open issues for feature requests or bugs.
- Fork, add tests and send pull requests. Include a short description of the placement/routing strategy implemented and any external tools required.

License
- MIT — see the LICENSE file (or add one) for details.

Contact
- For questions or help, open an issue in this repository.

