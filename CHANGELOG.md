# Changelog

## 1.5.2 (2026-11-29)

- The dialog refuses a file that already contains a delayed start (an earlier `_startHHMM` file)
  right away, instead of only when you press Plan.

## 1.5.1 (2026-11-29)

Tested on a P2S: plan from a saved project with automatic send, accepted by the printer, cold wait,
start 3 s after the calculated time.

- Fix: a project sliced by the command line opened in Bambu Studio as a project that had to be
  sliced again (Print plate disabled). The 3D objects are now removed, as in Studio's own
  *Export plate sliced file*, so Studio opens it ready to print.
- Automatic send uses a short lead (`auto_send_lead_seconds`, 5 s): it took about 20 s from
  confirming to the printer running, so the 60 s for sending by hand made it start almost a
  minute early.
- The late-send warning in the dialog replaces itself instead of piling up.

## 1.5.0 (2026-11-27)

- Plan straight from a saved project (`.3mf`): PrintLater slices the chosen plate with Bambu Studio's
  command line, so the manual export step is gone. Plates are listed by their names. Projects set
  up for another printer are refused when `printer_model` is set.
- The empty `printer_model_id` that the command line writes is filled in for known printers (P2S).
- Experimental: *Send automatically* presses Print plate and Send in the Bambu Studio window. The
  file and its filaments are shown for a check first; on any problem the Studio window is left open
  and an optional Home Assistant `notify` service gets a message. The choice is remembered.
- `run.py make` takes a project with `--plate N`.

## 1.4.0 (2026-11-27)

- Third timing choice: *the print is finished*. The start is Bambu's estimated print time plus a
  margin (`finish_margin_minutes`, default 10) before the chosen time; the file is named after the
  real start, and the dialog shows the expected finish once the job is accepted.
- `run.py make ... --finish` for the same on the command line.
- Transfer time grows with file size (`transfer_seconds_per_mb`, 1.6 s per MB above 10 MB),
  calibrated on a 74 MB file that took about 125 s from Send to running.

## 1.3.0 (2026-11-27)

- After planning, the Bambu Studio window with the delayed file is maximized and brought to the
  front, and the dialog no longer stays on top of it.
- The dialog shows the exact file it created and warns when Bambu Studio was already open (a new
  Studio window is opened for the file).
- When nothing has reached the printer after 2 minutes, the dialog says so every minute and shows
  the start time you would get by sending now, so a late send is not a silent shift.

## 1.2.0 (2026-11-11)

- Planning status in Home Assistant: job name (`plan_name`) and status (`plan_status`:
  none, planned, waiting, started, failed).
- Print queue in a Home Assistant to-do list (`queue_todo`): *Add to queue* in the dialog,
  `run.py queue` and `run.py next`, Start menu entries for both.
- No silent planning without Home Assistant: when it is enabled but unreachable, or a configured
  entity is missing, PrintLater stops (`continue_without_ha = true` restores the old behaviour).
- The busy message names the running job and any planned start.
- Stops when the printer does not come online after switching the plug on.
- No confirmation within 15 minutes: the plan is marked failed and the planned flag is cleared.
- Example package `homeassistant/printlater_status_queue_example.yaml`.

## 1.1.0 (2026-11-01)

- Windows installer (`PrintLater-Setup-1.1.0.exe`): no Python needed, per-user install, uninstall
  via Settings → Apps, settings and token kept on update and uninstall.
- Start menu entries: set Home Assistant token, check settings, edit settings file.
- Packaged exe logs command output to `printlater.log` in the settings folder.
- Installer replaces the program files of an earlier `install.ps1` install.
- Installer built and smoke-tested on Windows by a GitHub Actions workflow.

## 1.0.0 (2026-11-01)

- Low-power delayed start inserted into sliced `.gcode.3mf` files, checksum updated.
- Right-click dialog (English/Dutch) with "printer starts" or "first layer starts" timing.
- Optional Home Assistant link: plug on, busy check, planned-start helpers, start confirmation.
- Home Assistant blueprint: chamber light off while waiting, notifications.
- Timing calibrated on a P2S: dwell accurate to about 1 s over 11 h; Send to file start 15-25 s;
  preparation before the first layer about 8 min.
