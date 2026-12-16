# T20 Collar Protocol Specification

> **Disclaimer — this research is incomplete and might not be correct.**
> Everything below is reverse-engineered from passive radio observation of a
> single T20 collar, mostly recorded at one location. The checksum law in §2.6
> is only partially solved (rank 21 of 50 data columns), several status-word
> bits are unidentified, and no claim here has been verified against a second
> unit or a moving capture. Treat it as a working hypothesis, not a spec.

An unofficial, reverse-engineered specification of the 155.475 MHz radio
protocol of the Garmin Alpha T20 dog-tracking collar and the Alpha 100
handheld that commands it, derived entirely from passive radio observation.
It defines the physical layer, the collar's 79-bit uplink frame - position,
status word, acknowledgment frames, and GF(2)-affine checksum - and the
handheld downlink command format. Field names and command identifiers are
assigned by this document.

The T20 is a sibling of the [T5x collar](https://github.com/gujjdo/t5x-protocol): same
modulation family, same 2.5 s slot cadence, same windowed-semicircle position
system, same downlink grammar. The differences are in the details - a channel
25 kHz higher, a different bit layout, a richer status word, and explicit
command acknowledgments, which the T5x never sends.

> **Disclaimer - the checksum is only partially solved.** The checksum law in
> §2.6 is a fit from a single collar recorded almost entirely at one spot:
> the position bits have barely varied, the fit corpus spans rank 21 of 50
> data columns, and each new recording regime has exposed new constant
> offsets the fit could not predict. The matrix below certifies every frame
> recorded so far, but a moving capture (a drive) is needed before it can be
> trusted on arbitrary data.

## 1. Physical layer

![One real burst: demodulated frequency and decoded symbols](assets/t20-phy-layer.png)

|Parameter | Value |
|---|---|
| Carrier frequency | 155.4750 MHz (T5x channel + 25.0 kHz exactly) |
| Modulation | 2-FSK, tones fc ± 3.0 kHz |
| Symbol rate | 1500 baud, NRZ |
| Burst | ~75 ms: ramp-up, ~103 symbols, ramp-down |
| Slot period | 2.5 s, one frame per slot |
| First TX after power-on | ≈ 32 s (boot + radio init + GPS fix) |

Every frame is self-contained: position, status, and checksum travel in each
transmission.

Like the T5x, the T20 has no dedicated sync word: the alternating preamble
runs directly into the first ID bit, and the boundary is tone-invisible (the
preamble ends on `0`, the ID starts with `1`, and the first alternation break
is one symbol later). A receiver locates the frame by counting symbols from
modulation start or by ID correlation.

## 2. Uplink frame (79 bits)

![Frame layout](assets/t20-frame-layout.png)

| Bits | Field | Content |
|---|---|---|
| 0–13 | ID | Collar identifier (14 bits) |
| 14 | 0 | Constant zero |
| 15–29 | N15 | Northing position window (15 bits) |
| 30–48 | E19 | Easting position window (19 bits) |
| 49–50 | 00 | Constant zero pair |
| 51–64 | STATUS | Status word (§2.3) or ACK code (§2.4) |
| 65–78 | CK | Checksum (§2.6) |

### 2.1 Collar ID

Bits 0–13 carry the collar ID. The handheld's downlink frames address the
collar by exactly these 14 bits (plus one - see §3), which is what certifies
the field. The handheld's USB collar database uses a separate id namespace
(`0x000B713B` for this unit) that is not derivable from the RF ID.

### 2.2 Position encoding

Position is transmitted as windowed slices of the Garmin semicircle unit,
`sc = 180° / 2³¹` - the same system as the T5x, with one fewer latitude bit
and a coarser longitude step:

```
N15 = ( sc_lat >> 8 ) mod 2^15     LSB = 2^8 sc ≈ 2.39 m
E19 = ( sc_lon >> 8 ) mod 2^19     LSB = 2^8 sc ≈ 1.21 m at 59.6°N
```

![Windowed position encoding](assets/t20-position-explainer.png)

The identification is cross-device: recorded at the same property as the
calibrated T5x, the T20's static bits match the T5x's home windows semicircle
for semicircle, and the implied separation between the two collars (32.5 m at
bearing 59°) agrees with the RF-based distance estimate.

- Windows wrap every 2²³ sc = **0.703125° latitude** (~78 km) and 2²⁷ sc =
  **11.25° longitude** (~630 km at 60°N) - absolute windows anchored to 0°,
  resolved by the receiver's own GPS fix, exactly as on the T5x.
- Both coordinates share the LSB 2⁸ sc: every frame carries ~1–2.4 m
  resolution on both axes (the T5x instead spends its bits asymmetrically:
  4.78 m N / 3.8 cm E).
- N15 increases northward, E19 eastward.
- At rest the low bits wander a few counts (live navigation noise); the high
  bits are frozen. In motion the fields track the collar's position live
  (first observed on a moving capture; the wrap rates are inferred from the
  semicircle model and await drive certification).

### 2.3 Status word (bits 51–64)

Normal frames carry a 12-bit status word at bits 51–62 with bits 63–64
constant `00`, on a 4-frame (10 s) superframe schedule: mode → empty → F →
empty. Observed classes:

| Class | Word form | n | Content |
|---|---|---|---|
| mode | `0011 mm xx xxx` | 197 | bits 4–5 `mm` = light mode: `00` off, `01` blink slow, `10` blink fast, `11` continuous |
| F | `1111 00 xx xxx` | 184 | bit 8 tracks the light state (0 off, 1 on); remaining content unidentified |
| empty | `000000000000` | 382 | no status payload (paired collar) |
| X | `000000000001` | 21 | the unpaired collar's empty word |

The mode word is the collar's running light state: after each handheld
command the next mode frame carries the commanded value (latency 1.1–2.1 s),
and it persists until the next command. The **update rate** (2.5 s / 5 s /
10 s / 30 s / 2 min) is also commandable and takes effect on the collar's
next slot - the rate itself is read from the frame cadence, not from the
word. The mapping of battery and GPS status into the word set is open (no
variation was captured).

### 2.4 Acknowledgment frames (ACK)

The single frame following each command is a distinct class: checksum-valid,
with the position and status fields replaced by

- bits 27–28: the commanded light mode, `11`/`01`/`10`/`00` = continuous /
  blink slow / blink fast / off
- bits 61–64: a per-command code (see table below)
- bits 51–60 and the position fields read `0`

| Command | bits 27–28 | bits 61–64 |
|---|---|---|
| light continuous (T1) | `11` | `1110` |
| light blink slow (T2) | `01` | `1111` |
| light blink fast (T3) | `10` | `0010` |
| light off (T4) | `00` | `0011` |

The ACK is a one-frame transient: position reporting resumes on the next
frame with the new mode persisted. The T5x sends nothing comparable - on the
T5x the collar ignores commands on-air entirely.

### 2.5 Superframe

The status-word schedule is a 4-slot (10 s) superframe in both the paired
and unpaired state: mode → empty → F → empty (paired) or X on even slots /
status words on odd slots (unpaired). The schedule survives motion.

### 2.6 Checksum

CK (bits 65–78) is a 14-bit GF(2)-affine check over frame bits 15–64:

```
CK = ( H · x ) ⊕ c            x = bits 15..64 (50 bits, MSB first)
```

Each matrix row below contains 50 coefficients: the leftmost applies to
frame bit 15, the rightmost to bit 64. A `1` includes that frame bit in the
row XOR. To validate: compute `H · x`, XOR with the received CK, and require
the syndrome (with the correct constant `c`, see below) to be zero. Rows
CK77–CK78 are all-zero on all data so far: bits 77–78 read `00`.

```
CK65:  00001000000000000000000000000000000000000000100000
CK66:  10000000000000000000000000000000100000000000000000
CK67:  00000000001001000000000000000011000000101000000001
CK68:  10001000000001100000000000010011100010000000101001
CK69:  10000000001010000000000000000001110010101000100001
CK70:  00001000001011000000000000010000110010100100000001
CK71:  10000000000001100000000000000010010000100000101000
CK72:  10001000001011100000000000010011000010100100101000
CK73:  10000000000011100000000000010001100000100000101001
CK74:  00001000001001100000000000010000110010101000001000
CK75:  00000000001001100000000000010000010010000000001000
CK76:  10001000000010100000000000010000000000001000001000
CK77:  00000000000000000000000000000000000000000000000000
CK78:  00000000000000000000000000000000000000000000000000
      |--------- coefficients for frame bits 15..64 ----------|
```

**State of the solve.** The tail is deterministic in bits 15–64 on any
single recording (683 consecutive-frame comparisons, zero mismatches) and
GF(2)-affine. But the recordings span only rank 21 of the 50 data columns -
the position bits have barely varied - and each new recording regime has
surfaced a new constant offset (`c = 0` on most frames, `00110110101100` on
unpaired-word frames, `10010011001000` on one session's F frames, four more
on the moving capture). No selector (word, position, slot index, pairing
state) picks the offset; the offsets are what an under-determined matrix
looks like when data crosses undetermined columns. The matrix above
certifies every frame recorded so far; a drive capture is required to
determine the remaining 29 column-directions.

### 2.7 Worked example

```
1010000111100001100011010101010111100000101000000000000000000000001111101011000

ID    = 10100001111000 (0x2878)
N15   = 25429          -> (25429·2^8 + 84·2^23)·sc = 59.6081° N
E19   = 246080         -> (246080·2^8 + 1·2^27)·sc = 16.5303° E
STATUS = 000000000000  (empty word, paired collar)
CK    = 01111101011000 -> syndrome 00000000000000 ✓
```

## 3. Downlink (handheld to collar)

![Downlink burst: demodulated frequency and decoded symbols](assets/t20-dl-layer.png)

| Property | Value |
|---|---|
| Carrier | 155.47481 MHz (T20 channel − 165 Hz) |
| Modulation | 2-FSK ± 3 kHz, 1500 baud NRZ |
| Burst | 43 ms, ~65 symbols |
| Cadence | Clusters; intra-cluster spacing = multiples of 0.125 s (8 Hz scheduler tick) |

Frame layout - the same grammar as the T5x downlink:

```
[ ~27 alternating sync symbols ][ address (14 bits) ][ command word (17 bits) ]
```

The address is the target collar's uplink ID **plus one** (observed on both
collar models: T5x 10646→10647, T20 10360→10361). The +1 likely marks
"command" addressing; the T5x's poll frames instead transmit the ID with bit
13 inverted.

The handheld transmits on **the target collar's channel** - during one
session it keyed both 155.475 (T20-directed commands) and 155.450
(T5x-directed commands, including traffic to a paired-but-powered-off T5x).
The handheld also transmits its own 79-bit uplink-style beacon frame on the
collar channel (observed once, ID 448 = 0x1C0).

### 3.1 Command words

Identifiers assigned by this document, T-series "T":

| ID | Word (17 bits) | Function |
|---|---|---|
| T1 | `10110000011110100` | light continuous |
| T2 | `10010001010000000` | light blink slow |
| T3 | `10100001111111100` | light blink fast |
| T4 | `10000000110001000` | light off |

Update-rate commands were also captured (5 s / 10 s / 30 s / 2 min / 2.5 s
return); their 17-bit words are collar-specific - the same semantic rate
produces different bits on the two collar models - so the word encodes the
target (address-derived checksum or model code) in addition to the function.
All observed words share bit 0 = `1` and end in `00`.

The command vocabulary is disjoint from the T5x's D-series: the T20's words
for the same four light functions share no values with the T5x's.

## 4. Observed device behavior

- **Update rate is commandable** and takes effect on the collar's next slot:
  2.5 s (default), 5 s, 10 s, 30 s, 2 min.
- **Boot sequence**: first TX ≈ 32 s after power-on (matching the T5x); the
  first ~180 s show chaotic status words (link establishment) before the
  steady superframe schedule appears.
- **Acknowledgment latency**: each command is ACKed by the very next frame
  (1.1–2.1 s at the default rate).
- **Static accuracy**: low position bits wander ±2 counts latitude / ±8
  longitude around the window position (indoor collar) - live navigation
  noise, like the T5x at home.
- **Near-field saturation**: at ~40 m the bursts clip the receiver's ADC
  ~25% of samples; FSK demodulation survives (phase information is intact).

## 5. Open items

| Item | Status |
|---|---|
| Checksum columns | 29 of 50 data columns never varied - a drive capture is needed to complete the solve (and to certify the position wrap rates) |
| Status word content | Light mode solved (bits 4–5); battery / GPS mapping unidentified (no variation captured); F-class word content open |
| Command word structure | Rate words are collar-specific; the encoding inside the 17-bit word is open (the address +1 and the `00` tail are the only mapped structure) |
| Handheld beacon | One 79-bit handheld frame observed on the collar channel (ID 448) - purpose and schedule unknown |
| Universality | Predicted for any T20; single-unit document |
| Missed slots | Two slots missing in capture 1 - fade vs skipped transmit undecidable |

Related: [T5x protocol spec](https://github.com/gujjdo/t5x-protocol)
