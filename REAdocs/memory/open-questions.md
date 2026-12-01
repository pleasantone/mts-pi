---
name: open-questions
description: Facts about the real V4 S still unknown as of 18 Nov 2026 and the log line or test that answers each
metadata:
  type: project
---

Unknown as of 18 Nov 2026 (nothing has been run on the bike in this research):

1. Protocol revision in the dashboard HELLO (1.1/1.2/2.0) -> Pi log `hello_received`. REPORTED 30 Nov 2026 by
   another person working on mySPIN: the V4 S opens with HELLO ("ClientProtocolVersion") 02 00 00 00 09 00 = 2.0.9.
   So IDENTITY ("ServerInit") is the 2.0 layout: no product name; system text "iOS"; features 14 (Pi's 2.0 value).
2. `coding_mask`, pixel format, byte order -> Pi log `display_described`.
3. Real announcement address/port/identification -> first UDP 8158 datagram, or Pi log `tcp_connected`.
4. Does the group passphrase survive key-off? -> capture it (sha256 fingerprints only) across key-ons.
5. Does the group owner accept a legacy (non-P2P) WPS-PIN client? -> Pi experiment: plain wpa_supplicant,
   `wpa_cli wps_pin <bssid> <pin>`. Decides the ESP32 Wi-Fi level ([[platform-decisions]]).
6. Which optional phone messages the dashboard requires (time customs, launcher state, SUBSCRIBE, BT-profile text).
7. ~~Band of the bike's group~~ ANSWERED: 2.4 GHz (README "Things we learned": "Wi-Fi to the dashboard is on
   2.4 GHz"; bench runs "Wi-Fi on 2.4 GHz as on the bike"). The ESP32 is not ruled out.
8. (30 Nov 2026) Does the bike open the mySPIN RFCOMM channel without an HFP connection? MTS Pi always runs an HFP
   AG, and its ESP32 "pro variant" treated HFP SLC as "bike connected" (`system/wifi-mode.sh`). -> ESP32 with a
   minimal HFP AG stub that can be switched off.
9. (30 Nov 2026) The bike does not open the Bluetooth link by itself: the phone must page it at key-on
   (`system/wifi-mode.sh`: "the bike does not open it by itself"; it looks for mySPIN and PBAP only when it
   connects). The ESP32 must reconnect to the bonded bike on its own.

10. (30 Nov 2026) Does `phoneOS` other than "Android" (e.g. "iOS") make the bike answer `connectionType`
   AP, sending `ssid` + `password` over Bluetooth? iPhones run Ducati Connect but cannot do Wi-Fi Direct/WPS, so
   likely yes. The recovered myspin strings contain only "Android". If yes, no WPS is needed at all.
    OBSERVED 30 Nov 2026 (user, on the bike): with an iPhone, Ducati Connect asks to join a Wi-Fi network named
    DUCATI#<nnnn>: AP mode exists on the V4 S (a plain AP, not the DIRECT- group). Trigger (user, 30 Nov 2026): the phone
    must send phoneOS "iOS", exactly that case (case-sensitive).

Since 30 Nov 2026 no Pi will be used (see [[platform-decisions]]): every question above must be answered by the
ESP32 itself, which is why its firmware records them as "facts" in NVS and on a diagnostics page.

**How to apply:** when a bike session happens, update this file and the Open questions table in
`REAdocs/myspin-protocol.md`.
