## GATT protocol
UUID: `5d56xxxx-f2a3-4b60-9645-c6794235f426`. Firmware and web page must match.
- `0001` service
- `0002` SSID, write, 1-32 bytes
- `0003` password, write, 8-63 bytes, empty or unwritten for an open network
- `0004` command, write, text `1` or byte 0x01 to connect
- `0005` status, read/notify, text: `Waiting for WiFi`, `Connecting`, `Connected`,
  `Wrong password`, `Network not found`, `Connection failed` (max 20 bytes)
