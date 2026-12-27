# Error Catalog — multigit-com/cleaner

Consumer error catalog required by `wellmanifest/logs` for the standalone Python CLI scripts in `multigit-com/cleaner`.

## Runtime Notes

| Scope | Behavior |
| --- | --- |
| Interactive CLI scripts (`*.py`) | Scripts use standard library filesystem and `subprocess` calls; no structured HTTP or machine error-code taxonomy is emitted. |
| `resolve_folder_differences.py` | Uses `shutil.rmtree(src, ignore_errors=True)` when removing selected duplicate folders interactively. |
