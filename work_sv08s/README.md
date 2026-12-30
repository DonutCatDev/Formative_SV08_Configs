# Formative SV08 Configs

[Configuration and macro reference](documentation/README.md) includes line-by-line
explanations. Follow [the documentation workflow](documentation/WORKFLOW.md) when
changing macros.

This repository contains the shared SV08 configuration and per-machine entry
points prepared for deployment. It is maintained independently from the
development workspace and its baseline and validation records.

On a printer, the active configuration starts at its local `printer.cfg`. That
file is the per-machine boundary: it retains the two MCU USB identities and
Klipper's auto-generated `SAVE_CONFIG` block. It includes `machine.cfg`, which
owns the shared static machine definition and the rest of the active include
tree. Fleet updates replace the shared files without replacing `printer.cfg` or
its machine-specific generated calibration data. The numbered
`config/printer-*.cfg` files are reference entry points for their corresponding
machines; the installer does not link or copy them over a printer's local
`printer.cfg`.

Custom orchestration is split into explicit includes under `config/macros/`;
Mainsail owns pause, resume, and cancellation. The manual filament workflow adds
end/cancel withdrawal, M600 motor release, and a final purge after preparation.

## Print preparation and tap recovery

`START_PRINT` uses a guarded native Eddy tap for its measured Z reference.
The optional `print_prep_retry` plugin from Formative SV08 Plugins allows
up to two retries for `Probe samples exceed samples_tolerance` during an active
virtual SD print before extrusion. It requires the matching plugin module
and its activation file under `custom_plugins/`. With the plugin absent,
the same slicer command runs the original single attempt.

After a rejected tap the printer checks the retracted position and lifts
to Z10, repeats preflight, homing, bed temperature wait, leveling, Z homing,
cleaning and a fresh tap. Both retries skip the timed soak. Original bed and
nozzle targets stay in effect for the job. Only a valid tap permits the
adaptive mesh, final heat and purge. A third disagreement or another
error passes to the existing cancellation handler. Standalone `TAP_REFERENCE`
remains a single supervised operation after homing, QGL and nozzle cleaning.

Validate normal starts, recovery and terminal cancellation under supervision
on SV08-15 before fleet use. See the plugin README for the pilot checks.

## Install on a printer

The repository includes an idempotent installer that clones or fast-forwards this
repository, links the shared `machine.cfg`, `macros/`, `options/`, and `scripts/`
paths into `~/printer_data/config`, and registers the repository with Moonraker's
Update Manager:

```bash
git clone https://github.com/DonutCatDev/Formative_SV08_Configs.git
cd Formative_SV08_Configs
./install-sv08.sh
```

The existing `printer.cfg` is never changed and must already contain an active
`[include machine.cfg]` line. Existing shared paths are moved to a timestamped
`~/printer_data/config/.formative-sv08-backups/` directory before linking. Run
`./install-sv08.sh --no-restart` to defer the Moonraker restart.

## Tag a release

Include `[release]` in the final commit message pushed to `main` to have
GitHub Actions create and push an annotated timestamp tag. Tags use the
Moonraker-compatible numeric form `vYEAR.MONTH.DAYHHMMSS`; the annotation
records the UTC timestamp and complete commit ID. The workflow can also be run
manually from GitHub Actions. `./tag-release.sh` remains available as a local
fallback.
