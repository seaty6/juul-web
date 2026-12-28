# JUUL2 Bluetooth protocol

This guide describes everything the companion at [4acb0eb](https://github.com/seaty6/juul-web/blob/4acb0eb/index.html) sends and interprets. It covers an already provisioned JUUL2. Account login, initial device registration, issuance of keys and firmware updates are outside this client's implementation. The examples below use synthetic data and have been checked against the JavaScript codec. Hardware and firmware compatibility still need testing.

For a first implementation, import a credential, subscribe to notifications, read `/juul/info` and check the hardware ID. Then try Find and wait for the authenticated response. Add observations and history after those two exchanges work.

## Credential and token

There are two different values that might be called a token.

* The **CoAP token** correlates requests and responses. Generate eight random bytes per attempt with the OS secure RNG. Copy the same bytes into both headers. In an inner header, read the low four bits of byte 0 as TKL and take TKL bytes starting at offset 4. In an outer frame, skip the length field including its extensions and the one-byte code, then take TKL bytes. Use the authenticated inner token for routing.
* The **device credential** contains a secret AES key, a public four-byte key ID and a four-byte nonce prefix. The web client's input is an existing owner-provided ring encryption record. Its source is the official web client's local encryption operation. The record includes the raw key separately from the Bluetooth message. Neither the token, key ID, telemetry export nor a BLE recording supplies this key. This guide covers importing an authorized record and does not give instructions for intercepting private keys.

### Importing juulKeyCapture.json

Accept a single JSON object, an array or an object with a `samples` array. Select the last sample with a string `sharedSecretHex`. The web client caps the file at 1 MiB. Decode hex in written byte order, two digits per byte, with no separators. This complete synthetic file doubles as a test vector. Never use its key on a real device.

```json
{
  "sharedSecretHex": "000102030405060708090a0b0c0d0e0f",
  "keyIdHex": "01020304",
  "ivHex": "41424344000000000000002a",
  "tagBits": 128,
  "aadHex": "4803ffff0001020304050607b46a75756c0a66696e646d796a75756c613cff",
  "plaintextHex": "bf616165737461727463647572191770ff",
  "ciphertextAndTagHex": "f9365d7064d6f5ca2a699f499b81f87706e1ee213320e2cf07b5ab121b74752ec5"
}
```

1. Import `sharedSecretHex` directly as 16, 24 or 32 AES key bytes. Require a 12-byte IV and a 128-bit tag (default if omitted). Split the last 16 bytes of `ciphertextAndTagHex` off as the tag.
2. Authenticate and decrypt with AES-GCM using the exact IV and `aadHex` bytes. Require byte equality with `plaintextHex`. Parse the AAD as the inner header below. Require PUT, eight token bytes, path `/juul/findmyjuul` and a payload marker. Decode the plaintext as CBOR and require `a = "start"` and integer `dur = 6000`.
3. Take IV bytes 0–3 as the prefix and bytes 4–11 as a big-endian unsigned counter. The example yields ASCII ABCD and 42. The next candidate is 43. Use four bytes from `keyIdHex`, otherwise the user's configured ID (web default `9d87ca9f`). The sample decryption does not validate this ID.
4. The web storage ID is hex SHA-256 of the concatenated raw key, prefix and key ID. Keep a durable next counter per credential. Store secrets in iOS Keychain or protected Android storage backed by Keystore. Exclude credentials from logs, analytics, backups and telemetry exports.

**Counter safety.** Never reuse an IV with the same key. A sample alone cannot establish whether later counters have already been used. Use a single writer with known current state. Avoid alternating independent clients or restoring stale state. The web importer keeps the larger of the saved next value and sample counter plus one. Forgetting the credential preserves that high-water mark. If continuity is lost, obtain fresh provisioning before sending.

Reserve each counter in one serialized transaction. Choose the maximum of next and any retry floor, persist chosen + 1 and commit **before** encryption. Burn the reservation even on failure. Stop at unsigned 64-bit maximum. Use lossless integers throughout. Changing a key ID alone does not create a new AES key or nonce space.

## BLE transport

Wake the device by shaking until it pulses blue. Scan for names beginning with JUUL, allow manual selection, connect and discover these UUIDs. Expand each short value as `0000xxxx-0000-1000-8000-00805f9b34fb`.

| UUID | Role |
| --- | --- |
| FE18 | Primary service |
| 1000 | Client writes under FE18, prefer write without response, otherwise with response |
| 1001 | Device notifications under FE18, enable before first request |
| 2A19 | Optional standard battery level, first byte in percent |
| 2A24, 2A25, 2A26, 2A29 | Optional model, serial, firmware and manufacturer text |

On iOS use Core Bluetooth, wait for notification enablement to succeed and respect the selected write type's maximum length and flow control. On Android use BluetoothGatt, enable local notifications and complete the CCCD (2902) subscription before writing. Serialize GATT operations. Check the negotiated write payload limit (typically ATT MTU minus three for a single ordinary write). The web client sends one complete frame per write. The sample ring needs 105 bytes. Outgoing fragmentation support is unverified. If a frame exceeds capacity, negotiate sufficient capacity or report the limitation.

Treat incoming characteristic values as an ordered byte stream. Buffer partial frames and consume all complete frames, retaining any tail. Discard connection state on disconnect, cancel timers, reject pending requests and resubscribe on reconnect.

## Wire format

Offsets start at zero. All multibyte integers are big-endian. Hex literals below represent bytes. The apparent CoAP datagram and stream formats are carried entirely over BLE.

### CBOR and options

Encode shortest-width CBOR integers, booleans, null, definite byte strings and UTF-8 text. Match the web encoder's indefinite maps (`bf … ff`) and arrays (`9f … ff`), preserving the listed field order for exact vectors. Map keys are text. Decode definite and indefinite collections and strings, signed and unsigned integers, floats, tagged values (unwrap), booleans, null and undefined. Reject truncation and trailing data. The reference limits nesting to 32 and items to 20,000.

Sort options by number, preserving equal-number order. Start previous number at zero. Each first byte holds delta from previous number in the high nibble and value length in the low nibble. For each nibble use 0–12 directly, 13 plus one byte representing value minus 13, or 14 plus two bytes representing value minus 269. Append delta extension, length extension, then value. Reject 15 except for the standalone payload marker `ff` at an option boundary.

| Number | Value |
| --- | --- |
| 6 Observe | Empty bytes for registration, omit for ordinary requests |
| 11 Uri-Path | One UTF-8 value per nonempty segment, no slashes |
| 17 Accept | One byte `3c` (CBOR), even on PUT and the outer POST |

For example, ordinary `/juul/info` options are `b4 6a75756c 04 696e666f 61 3c`. With Observe they become `60 54 6a75756c 04 696e666f 61 3c`. No Content-Format option is added.

### Constructing a request

```text
P = empty bytes for a read without body, otherwise CBOR(command)
H = 48 || method || ff ff || token[8] || inner options
if P is nonempty append ff to H
IV = prefix[4] || uint64be(reserved counter)
D, T = AES-GCM-seal(key, IV, plaintext=P, additionalData=H, tagBytes=16)
E = CBOR({c: counter, k: keyID, d: D, t: T, h: H})
B = b3 73 65 63 61 3c ff || E
frame = lengthAndTKL(size(B), 8) || 02 || token[8] || B
```

Here `||` concatenates bytes. Inner header byte `48` encodes version 1, confirmable type and TKL 8. Method is `01` GET or `03` PUT. The message ID is fixed at `ffff`. Only P is encrypted. Preserve H verbatim, including any marker. In E, c is an unsigned CBOR integer and all other values are CBOR byte strings. A bodyless GET still has an empty d and a full tag. With CryptoKit use the separate ciphertext and tag. With Android AES/GCM/NoPadding split the final 16 bytes from the encryption result. Do not prepend an IV to d.

The outer request is always POST (`02`) to `/sec`. **Length counts only options, marker and payload.** Exclude code, token and length bytes. The first byte is `(kind << 4) | TKL`. Reject TKL above 8.

| Body length N | kind | Following length bytes |
| --- | --- | --- |
| 0–12 | N | none |
| 13–268 | 13 | N − 13 as uint8 |
| 269–65804 | 14 | N − 269 as uint16 |
| 65805 and up | 15 | N − 65805 as uint32, receive only in this client |

Total stream frame size is 2 + extension size + TKL + N. Enforce a 1 MiB receive buffer and frame limit. Wait for the complete extension before calculating N.

### Receiving, routing and retry

1. Parse the outer code, token, options and optional payload. Decode a present payload as CBOR. An empty payload or a map without byte-string h is unauthenticated.
2. For a secure message require matching k, unsigned c, byte strings d and h, and 16-byte t. Use the **received** c with the same prefix. Authenticate and decrypt d with t and exact AAD h. Reject failure before dispatch. Parse h as a version 1 datagram header with its own code, two-byte message ID, token and options. Require a marker for nonempty d. Decode nonempty plaintext as CBOR, otherwise return null.
3. Drop duplicate authenticated counters (web keeps the last 256 per connection). Match the inner token to a pending request or retained observation. Use the stored path even if the response omits it. A code's class is its top three bits and detail its low five. Only authenticated class 2 counts as success.
4. Queue one request at a time. Install the token route and an eight-second timeout before writing. On 4.01 (129) carrying a valid integer c, the web client uses c as a lower bound for the next reservation, with fresh token and counter, up to three total attempts. It also accepts this hint in a plain outer error. Treat plain hints as untrusted, never roll back, and guard against jumps that exhaust the counter. This retry cannot guarantee nonce uniqueness after state loss.
5. On 4.02 (130) for Observe, retry once as ordinary GET. Surface other errors. Clear one-shot routes after completion. Keep successful Observe routes for subsequent notifications. A write completion alone provides no command confirmation. On timeout reconnect and check state before repeating a command.

## Commands and live data

All paths in this table are inner paths. Objects show CBOR maps in JSON notation. GETs have zero plaintext bytes.

| Action | Method and path | Body or behavior |
| --- | --- | --- |
| Find / buzz / ring | PUT `/juul/findmyjuul` | `{"a":"start","dur":6000}` requests six seconds |
| Lock | PUT `/juul/control` | `{"a":"lock"}` |
| Unlock | PUT `/juul/control` | `{"a":"unlock"}` |
| Device | GET `/juul/info` | Initial authenticated readiness check |
| Pod | GET `/juul/pod` | Pod identity and usage |
| Session | GET `/juul/session` | Session snapshot |
| History signal | GET `/juul/newlogs` | Schedule history sync even for null data |
| Management | PUT `/omgr` | Encapsulated SMP reads below |

After lock or unlock, GET info to confirm `lock_state`. The repo implements no separate buzz opcode, stop command, validated range of durations or write for `buzz_at_eoc`. Ordinary lock control is distinct from the reported age verification state.

At startup, watch info first. If `hwid` is a string, compare the **last four UTF-8 bytes** to the nonce prefix and abort on mismatch. Then watch pod, session and newlogs in order. These three are optional. Read firmware images and schedule history. Every ten seconds while visible and idle, GET info, pod and available session data and schedule history. Coalesce history triggers with a 1.2-second delay and one active sync. These timings are web client choices.

### Response field dictionary

Treat fields as optional and preserve unknown values. Raw means the client does not establish a unit or complete enumeration.

| Resource | Fields and interpretation |
| --- | --- |
| info | `battery`, `battery_health` percent, `battery_cycles` count, `charger` nonzero interpreted as charging, `ntc_temp` and `time_to_charge` raw |
| info | `lock_state` nonzero interpreted as locked. Raw `lock_tmo`, `av_locked`, `passport`, `buzz_at_eoc`, `varvape`, `pod`, `shell` |
| info | Identity and firmware fields `name`, `hwid`, `model_name`, `serial_no`, `sw_version`, `hwrev`, `target_name`, `device_type`, `serial_mfg`, `serial_shell`, `mfghash` |
| pod | `uid_byte` and `lot_id_byte` identifiers, `recipe` ID, `usage` percent used, `tpm` raw, `fill_date` and `last_puff` Unix seconds |
| pod | `status` bits 0 through 7 respectively mean inserted, can communicate, authenticated, recalled, refilled, expired, incompatible and corrupted. Test insertion before showing authentication. |
| session | `state` 0 idle, 1 started, 2 ready. `end_ts` Unix microseconds |
| newlogs | Notification body retained as received. No required fields |

For live counts, identify the pod by device prefix plus pod UID. Establish a baseline from the first positive last_puff value. Count one when it advances for the same inserted pod, deduplicating by device, pod and timestamp. Clear the baseline when removed or disconnected. Multiple puffs can fall between updates. Keep retained history separate to avoid double counting.

## Management reads and retained history

PUT `/omgr` with a CBOR map containing the request fields followed by `_h`, an eight-byte byte string. For an empty set of fields use length zero. Otherwise measure the entire encoded fields map **before** adding `_h`, including map delimiters.

```text
_h = 00 00 || uint16be(length) || uint16be(group) || sequence || command
```

The first byte means SMP READ, the second flags zero. Sequence starts at zero and increments modulo 256. Require eight reply header bytes, operation 1, matching group, sequence and command, and absent or zero `rc`.

| Group | Command | Fields before _h | Result |
| --- | --- | --- | --- |
| 1 | 0 | none | Firmware image map, retained raw |
| 4 | 5 | none | `log_list` array of names |
| 4 | 0 | `{"log_name":name,"index":index}` | `logs` groups and `next_index` |

For example the first image request plaintext is `bf625f68480000000000010000ff`. The web snapshot labels `/omgr/images` and `/omgr/log-list` are local labels only.

* Validate names as strings up to 128 characters. The web client processes up to 64 names and 16 pages per automatic sync. Start each log at saved index or 1. Persist cursors per credential and log.
* Flatten `logs[].entries[]` while keeping each group's `name`. Deduplicate by (name, index, ts, module). Store events before advancing to the returned `next_index`. Stop on an empty page. A nonempty page without a strictly advancing positive integer cursor is an error. Sort by `ts` then `index`. The browser retains the latest 1,000 events.
* Entry fields include `index`, `ts` (Unix microseconds), `module`, `level`, `type` and `msg`. For byte-string msg decode `cbor` as CBOR or `json` as UTF-8 JSON according to type. Preserve unrecognized or malformed messages as bytes. Already decoded objects can be used directly.

Modules 64 and 70 can contain puff records. Require nonnegative integer `ln` (duration in ms), numeric `to` (total particulate matter in µg) and integer `sr` (stop reason). Optional arrays `pw` (coil power in mW) and `bl` (loaded battery in mV) contain nonnegative samples in order. No sample interval is established. The web client counts reasons **0, 2, 4 and 5** in puff summaries.

| sr | Meaning | sr | Meaning |
| --- | --- | --- | --- |
| 0 | Normal stop | 8 | False puff |
| 1 | Pod removed | 9 | Invalid pod resistance |
| 2 | Charger inserted | 10 | Ambient temperature anomaly |
| 3 | Battery undervoltage | 11 | Coil temperature cap exceeded |
| 4 | Heater timeout | 12 | Energy delivery cap exceeded |
| 5 | Puff timeout | 13 | Parasitic resistance limit exceeded |
| 6 | Heater short circuit | 14 | Heater watchdog expired |
| 7 | Heater error | | |

## Offline interoperability tests

Use the synthetic JSON above. Concatenate hex lines within each block. These are complete values for characteristic 1000 without ATT headers. Never transmit test vectors to a device.

**Ring, 105 bytes.** Reproduce the sample offline with counter 42 and token `0001020304050607`. The first two bytes encode body length 13 + 81 = 94 and TKL 8. The final two ff bytes are the authenticated payload marker inside h and the envelope map break.

```hex
d851020001020304050607b3736563613cff
bf6163182a616b4401020304616451f9365d7064d6f5ca2a699f499b81f87706
617450e1ee213320e2cf07b5ab121b74752ec5
6168581f4803ffff0001020304050607b46a75756c0a66696e646d796a75756c613cffff
```

**Observe info, 82 bytes.** After importing the sample, use counter 43 and token `08090a0b0c0d0e0f`. Check the empty ciphertext (`61 64 40`) and absence of a payload marker inside h.

```hex
d83a0208090a0b0c0d0e0fb3736563613cff
bf6163182b616b44010203046164406174504e17741f871f2f5ffd2c4358b9188d5b
616858194801ffff08090a0b0c0d0e0f60546a75756c04696e666f613cff
```

Feed both frames back through the stream decoder one byte at a time and in one concatenated buffer. Expect two outer POSTs to /sec. Unwrap to recover PUT and GET respectively. Flip one tag bit and require rejection. These loopback inputs exercise request decoding only. A real successful reply must have an authenticated class 2 inner code.

For implementation cross-checks in [index.html](index.html), see `J2.makeCredential`, `J2.requestPacket`, `J2.FrameStream`, `J2.unwrap`, `reserveCounter`, `JUUL2Client`, `applyJUUL2Data` and `puffRecord`.
