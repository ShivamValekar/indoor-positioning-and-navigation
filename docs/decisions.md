# Decision log (one line per change of mind)
- Local-only transport (serial/UDP). MQTT/cloud deferred.
- Single message format for all tags; hardware differences live in adapters (`server/ingest`).
- KNN fingerprinting = primary, trilateration = comparison/fallback, Wi-Fi/RF-energy = cross-check only.
- EKF deferred; exponential smoothing in `positioning/fusion.py` for now.
- Floors: `floor` field everywhere, always 0 for now.
- Future ideas (not built): BT 6.0 channel sounding, Wi-Fi RTT, AoA, multi-floor, image maps, MQTT, EKF.
