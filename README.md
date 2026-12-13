# Indoor Positioning (BLE + Wi-Fi RSSI)

A tag (nRF52833 / ESP32 / phone) measures signal strength from fixed beacons and Wi-Fi routers and sends
it to the laptop. The laptop estimates position (KNN fingerprinting + trilateration), cross-checks with
Wi-Fi, and shows it on a map with an A* route.

## Quick start (no hardware needed)
```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m pytest -q                      # everything should pass
python scripts/run_survey.py --auto-grid # simulated survey -> fingerprints in data/ips.db
python scripts/evaluate.py               # accuracy vs data/ground_truth/points.csv
python scripts/run_ui.py                 # window: left-click = destination, right-click = move sim tag
```

## Going real
1. `config/anchors.yaml`: put your real beacon MACs and positions (metres, origin = top-left of the map).
2. `config/map_room1.txt`: redraw your room (`#` = obstacle, `.` = free). `cell_size_m` in settings.yaml.
3. `config/settings.yaml`: set `source: serial` (+ port) or `udp`.
4. Make the tag print/send messages in the format of `docs/data-format.md`.
5. `python scripts/run_survey.py` -> stand at known spots, type `x y`. Do ~20+ points.
6. `python scripts/evaluate.py` then `python scripts/run_ui.py --record`.

## Layout
| Path | What it does |
|---|---|
| `server/schema.py` | the one message format + validation |
| `server/ingest/` | sources: `simulator`, `serial_reader`, `udp_listener`, `replay` |
| `server/preprocess/` | median smoothing of RSSI |
| `server/positioning/` | `path_loss`, `trilateration`, `knn`, `fusion` (Wi-Fi check + smoothing) |
| `server/navigation/` | text-map grid + A* |
| `server/survey/` | fingerprint collection |
| `server/storage/db.py` | SQLite (see `docs/database.md`) |
| `server/pipeline.py` | `Engine`: message in -> position out |
| `server/ui/app.py` | Pygame window |
| `firmware/`, `mobile/` | code that runs on the tags (to be written) |
| `scripts/` | run_survey, run_live, run_ui, evaluate |
