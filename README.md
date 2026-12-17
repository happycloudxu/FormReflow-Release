# FormReflow

**FormReflow** turns a flat PDF form into a fillable PDF. It finds the blanks,
ruled lines, checkboxes, answer boxes and labelled table cells already drawn on
the page and overlays real fillable fields that any PDF reader can fill. It is a
Windows desktop app.

## Install

FormReflow is distributed through the Microsoft Store. The install link will be
added here when the listing is published. The Store package carries everything
the app needs, so nothing else has to be installed first: no Python, no separate
runtime, no unsigned-executable prompt, and the Store keeps it updated.

FormReflow runs on 64-bit Windows 10 or 11.

## What it does

- Detects underscore blanks, ruled lines, drawn and bracket checkboxes, answer
  boxes, and blank cells in labelled tables, then puts transparent AcroForm
  fields over them so the page looks unchanged but can be typed into.
- Keeps the printed form's font size for single-line answers, matches drawn
  answer boxes and table cells to their label size, and lets long text scroll
  instead of shrinking.
- Preserves existing form fields, clears stale input-validation scripts so they
  accept typing, and gives auto-sized legacy fields a readable size.
- Supports page ranges, drag-and-drop, a prefilled Save-to path beside each PDF
  and an overwrite control. The original PDF is never modified.
- Runs fully offline: no upload, no account, no telemetry and no network access.

## Support and privacy

Bugs, feature requests and questions belong in
[Issues](https://github.com/happycloudxu/FormReflow-Release/issues). There is no
email address and no ticketing system.

FormReflow collects nothing and makes no network connection; the
[privacy policy](privacy.html) says exactly what stays on your machine.
