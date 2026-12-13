# Tag -> laptop message format (v1)

Every tag, whatever the hardware, sends this. Serial: **one JSON object per line**. UDP: **one per datagram**.

```json
{"v":1,"tag_id":"tag01","source":"nrf52833","seq":1042,
 "ble":      [{"id":"AA:BB:CC:00:00:01","rssi":-67}],
 "wifi":     [{"bssid":"11:22:33:00:00:01","rssi":-55}],
 "rf_energy":[{"ch":1,"rssi":-80},{"ch":6,"rssi":-62}]}
```

| Field | Notes |
|---|---|
| `v` | always 1 |
| `source` | `nrf52833`, `esp32`, `phone` (`sim` = simulator) |
| `seq` | counter, +1 per message (helps spot dropped messages) |
| `ble` | beacons heard in the last scan window; `id` must equal `mac` in `config/anchors.yaml` |
| `wifi` | per-router RSSI. ESP32 and Android phones only (iOS cannot scan Wi-Fi) |
| `rf_energy` | nRF52833 energy sweep: RSSI per Wi-Fi channel (no router identity) |

Any list may be empty or omitted. RSSI is dBm, range -127..20. The laptop adds the timestamp.
Send 5-10 messages per second. Internally signals become keys: `ble:<id>`, `wifi:<bssid>`, `rf:<ch>`.
Fingerprint matching uses `ble:*` for the position and `wifi:*`/`rf:*` for the cross-check.
