---
name: protocol-facts
description: Condensed mySPIN wire facts for the V4 (RFCOMM service, control JSON, UDP 8158, TCP header, handshake, frames, joystick, keep-alive)
metadata:
  type: reference
---

Full detail: `REAdocs/myspin-protocol.md`. Phone side observed; dashboard side inferred until 1 Dec 2026, observed on
the bike since then for the control channel, Wi-Fi join, announcement and 2.0.9 session ([[re-method]]).

- **Bluetooth:** phone publishes SDP `MySpinBluetooth`, UUID `31fd954e-8138-4367-a201-0276b9716fb1`, RFCOMM
  channel 22; the bike is the client. Newline-terminated JSON `{"id":uuid4,"type":...,"payload":{...}}`, control
  revision 3. Phone: phoneDetectRequest -> phoneInitRequest -> phoneWlanStateRequest -> phoneWlanP2PPinConnectionRequest;
  bike answers iviInitResponse (connectionType P2P/AP, authenticationType PIN/PBC), then deviceName + pin.
- **The bike opens channel 22 only if the mySPIN UUID was in the phone's EIR when it paired** (bike, ESP32,
  1 Dec 2026). The V4 never browses the phone's SDP records. On a link it makes, it first searches six fixed
  UUIDs (HFP AG 0x111F, A2DP source 0x110A, AVRCP target 0x110C, PBAP server 0x112F, DUN 0x1103, PnP 0x1200); just
  before opening channel 22 it searches for the mySPIN UUID itself (13:02 capture). So the EIR decides whether it
  tries mySPIN, and SDP gives it the channel. BlueZ puts
  every registered profile's UUID in the EIR, which is why MTS Pi worked. A changed EIR needs a new pairing from
  the dashboard's Pairing > Phone search; after that the bike opens channel 22 at every key-on.
- **phoneOS (bike, ESP32, 1 Dec 2026):** `"Android"` -> `iviInitResponse` P2P + PIN; the
  `iviWlanP2PPinConnectionResponse` payload is `{"deviceName":"WLAN DUCATI#<nnnn>","frequencyBand":"2.4","pin":"<8
  chars>"}`. `"iOS"` (exact case) -> AP + `authenticationType` `PSK`, but every `phoneWlanAPConnectionRequest`
  (empty payload) is answered `iviErrorNotification` `{"iviError":"INTERNAL"}` while the bike's Wi-Fi flips
  DISABLED/READY. A real iPhone reaches mySPIN through iAP2, not this channel. Use Android.
- **Wi-Fi:** V4 = Wi-Fi Direct group owner (2.4 GHz, WPS on), joined with WPS PIN (keypad). `deviceName` is the
  bike's P2P device name `WLAN DUCATI#<nnnn>`; the group SSID (seen: `DIRECT-OWp2p-mw-myspin`; session.py comment:
  `DIRECT-..-p2p-mw-myspin`) changes at every key-on. A legacy (non-P2P) WPS-PIN enrollee gets the passphrase
  (64 chars) and a DHCP address in about 7 s, but is dropped ~5 s after `CONNECTED`: see "Wi-Fi Direct client"
  below (answered 1 Dec 2026).
- **Discovery:** UDP broadcast to port 8158, JSON with `hostname` (or `hostname_v6`), `port`, `version` (int),
  `identification`. Phone then connects TCP. V4 (bike, 1 Dec 2026): hostname = the group's gateway (the
  dashboard), port 7195, version 2, every 2 s from ~1 s after CONNECTED. `identification` contents not recorded
  in writing.
- **TCP header:** u8 opcode, u32 reserved (0), u32 body length, little-endian. Dashboard speaks first (HELLO).
- **Setup (1.2; the V4 runs 2.0.9 and sends no PIXEL_SET/CODING_SET):** HELLO->HELLO_OK; DISPLAY_INFO->DISPLAY_OK+IDENTITY+PHONE_READY; DASH_READY->(time customs,
  PHONE_STATE 4/1, SUBSCRIBE); PIXEL_SET->PIXEL_OK; CODING_SET->CODING_OK; FRAME_WANTED->FRAME.
- **Frames:** 848x304 on the V4; coding 1 JPEG, 2 zlib, 4 raw. V4 coding_mask 0x5 (JPEG, raw), pixel_format 3,
  byte_order 2, level 4. Incremental requests are held until the screen
  changes. One request outstanding.
- **Joystick:** DASH_CUSTOM (67) kind 5, `code` = action (1 PRESS, 2 RELEASE, 3 LONG_PRESS, 4 CLICK, 6 ABORT),
  data = key u8 (30 UP, 31 DOWN, 32 LEFT, 33 RIGHT, 12 OK, 14 BACK, 20/21 rotate) + u32 ms. Real V4 on the wire
  (2.0.9 recording, 1 Dec 2026): 9 data bytes (key, u32 timestamp, 4 zero bytes); PRESS + RELEASE for every key,
  LONG_PRESS for UP/DOWN only; BACK 14 belongs to the bike and closes Ducati Connect (probably what holding left
  sends). The README's "clicks only" for LEFT/RIGHT/OK is how the myspin phone code reported them (inferred). DASH_STATE kind 3 value 1 = phone screen hidden, keys dropped.
- **Keep-alive:** PING every 2 s, PONG echoes; phone drops the session after 15 s without a dashboard packet.
- **Wi-Fi Direct client (bike, 1 Dec 2026):** a plain WPS-PIN client is accepted, but the bike keeps the phone on
  its group only if it joins as a P2P client: the P2P IE (Capability + Device Info) in its association request,
  and no disconnect after WPS (the enrollee's own reconnect with the new key must be kept). Then the dashboard
  announces itself 1 s after the phone's CONNECTED (UDP 8158, port 7195, announcement version 2). Tried with the
  ESP32 and seen with MTS Pi (`wpa_supplicant` P2P client).
- **Screen session, phone side (bike, 1 Dec 2026):** an independent implementation (mts-esp32, no myspin
  modules) showed its own picture in Ducati Connect on the V4: HELLO_OK; DISPLAY_OK, IDENTITY 2.0 ("Android"),
  PHONE_READY; after DASH_READY the launcher state, audio profiles and SUBSCRIBE; JPEG frames in DISPLAY_INFO's
  format (no PIXEL_SET/CODING_SET from the V4); PING every 2 s. The joystick arrives as DASH_CUSTOM kind 5.
- **What the V4 needs for Ducati Connect (bike, 1 Dec 2026, one setting off at a time):** the mySPIN UUID in the
  EIR, the Wi-Fi Direct client IE, and probably HFP (the one run without HFP, where the bike reconnected every few
  seconds and never opened channel 22, was confounded by a Bluedroid fault; repeat it). Not needed: PBAP, Device
  ID, A2DP, AVRCP.
- **Frames (bike):** the dashboard displays 4:2:0 JPEGs only (4:2:2 received, not shown). After the phone
  reconnects with Ducati Connect open, no DASH_STATE "shown" is sent again: the dashboard only asks for frames.
- **First link after key-on (bike):** the bike connects to its phone, opens HFP, and closes it itself ~4.5 s later
  (also channel 22, unanswered); a link the phone then makes holds. Not the link role: with the phone central on
  the bike's link (Role Change, success) the drop was the same (13:12). Not who opens HFP either: the phone
  reopening HFP on that link at once keeps the link up, but the bike still probes channel 22 once unanswered
  before opening it for real (13:19). It looks like a fixed routine of the bike's first attempt; the fastest
  recovery found is to call the bike 0.5 s after that link ends (first link to session live 20 s).
- **Sub-rectangle frames (bike, 1 Dec 2026, 14:11):** the V4 always asks for 0,0 848x304 (incremental or not). A
  FRAME for a smaller rectangle (its own JPEG, header carrying that rectangle) is accepted on the wire and the next
  request follows, but it is not displayed: the screen keeps the last whole frame. Send whole frames.

