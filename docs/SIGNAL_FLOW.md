# Signal Flow Diagrams

Visual representations of audio signal paths. Understanding signal flow is fundamental to troubleshooting and optimization.

## Table of Contents

1. [Complete System Signal Flow](#complete-system-signal-flow)
2. [Channel Strip Detail](#channel-strip-detail)
3. [Monitor Path](#monitor-path)
4. [Effects Path](#effects-path)
5. [Multiple Microphone Setup](#multiple-microphone-setup)
6. [Troubleshooting with Signal Flow](#troubleshooting-with-signal-flow)

---

## Complete System Signal Flow

### Basic Signal Path (Main Mix)

```
MIC/INSTRUMENT
       |
       | (XLR Cable)
       |
       ↓
┌──────────────────┐
│  MIXER INPUT     │ ← Phantom Power (+48V if needed)
│  (Preamp/Gain)   │
└──────────────────┘
       |
       | (Analog/Digital Signal)
       |
       ↓
┌──────────────────┐
│  CHANNEL STRIP   │
│  - Gate          │
│  - HPF           │
│  - EQ            │
│  - Compressor    │
│  - Aux Sends     │
└──────────────────┘
       |
       ↓
┌──────────────────┐
│  FADER           │ ← You control level here
└──────────────────┘
       |
       ↓
┌──────────────────┐
│  PAN             │ ← Left / Center / Right
└──────────────────┘
       |
       ↓
┌──────────────────┐
│  MIX BUS         │ ← All channels sum here
│  (L + R)         │
└──────────────────┘
       |
       ↓
┌──────────────────┐
│  MASTER FADER    │ ← Overall volume
└──────────────────┘
       |
       | (XLR Cable)
       |
       ↓
┌──────────────────┐
│  POWERED         │ ← RCF Active Speakers
│  SPEAKER         │    (Built-in amplifier)
└──────────────────┘
       |
       | (Sound waves)
       |
       ↓
     EARS
```

### Key Insight

**Signal flows in ONE direction**:
- MIC → PREAMP → PROCESSING → FADER → MIX BUS → MASTER → SPEAKER → AIR

**If sound stops anywhere in this chain, everything after that point is silent**

---

## Channel Strip Detail

### The Complete Processing Chain for One Channel

```
┌─────────────────────────────────────────────────┐
│             CHANNEL STRIP (Channel 1)           │
│                                                 │
│  INPUT                                          │
│  ┌────────────┐                                │
│  │ MIC INPUT  │ ◄──── XLR Cable from Mic       │
│  └────────────┘                                │
│        │                                        │
│        │ [Phantom Power +48V] (if condenser)   │
│        │                                        │
│        ↓                                        │
│  ┌────────────┐                                │
│  │  PREAMP    │ ◄──── GAIN CONTROL (Critical!) │
│  │  (GAIN)    │       Set this first!           │
│  └────────────┘                                │
│        │                                        │
│        ├──→ [INPUT METER] (Watch this!)        │
│        │                                        │
│        ↓                                        │
│  ┌────────────┐                                │
│  │   GATE     │ ◄──── Threshold, Attack, Release│
│  │            │       (Reduce noise)            │
│  └────────────┘                                │
│        │                                        │
│        ↓                                        │
│  ┌────────────┐                                │
│  │    HPF     │ ◄──── High-Pass Filter          │
│  │            │       (80-100 Hz typical)       │
│  └────────────┘                                │
│        │                                        │
│        ↓                                        │
│  ┌────────────┐                                │
│  │     EQ     │ ◄──── 4-6 Band Parametric      │
│  │            │       (Tone shaping)            │
│  │  - Low     │                                │
│  │  - Low-Mid │                                │
│  │  - Hi-Mid  │                                │
│  │  - High    │                                │
│  └────────────┘                                │
│        │                                        │
│        ↓                                        │
│  ┌────────────┐                                │
│  │ COMPRESSOR │ ◄──── Threshold, Ratio, etc.   │
│  │            │       (Dynamics control)        │
│  └────────────┘                                │
│        │                                        │
│        ├──→ [AUX SEND 1] ──→ To Monitor 1      │
│        ├──→ [AUX SEND 2] ──→ To Monitor 2      │
│        ├──→ [FX SEND 1] ───→ To Reverb         │
│        ├──→ [FX SEND 2] ───→ To Delay          │
│        │                                        │
│        ↓                                        │
│  ┌────────────┐                                │
│  │   FADER    │ ◄──── You adjust during mix    │
│  │            │       (-∞ to +10 dB)            │
│  └────────────┘                                │
│        │                                        │
│        ↓                                        │
│  ┌────────────┐                                │
│  │    PAN     │ ◄──── L ←→ C ←→ R              │
│  └────────────┘                                │
│        │                                        │
│        ↓                                        │
│  ┌────────────┐                                │
│  │ MUTE/SOLO  │ ◄──── Silence or isolate       │
│  └────────────┘                                │
│        │                                        │
│        ↓                                        │
│   TO MIX BUS                                   │
│                                                 │
└─────────────────────────────────────────────────┘
```

### Critical Control Points

1. **GAIN**: Sets foundation - get this right first!
2. **EQ**: Tone shaping - cut problems, gentle boosts
3. **FADER**: Balance - adjust constantly during mix

---

## Monitor Path (IEM System)

### How Aux Sends Feed Your Sennheiser G4 IEM System

**Your church uses In-Ear Monitors (IEMs)**, not stage wedges. This changes the signal path:

```
CHANNEL 1 (Vocal)                    CHANNEL 2 (Guitar)
     |                                    |
     | [Channel Processing...]           | [Channel Processing...]
     |                                    |
     ├──→ Aux 1 Send: 0 dB               ├──→ Aux 1 Send: -10 dB
     |    (Drummer IEM Mix)               |    (Drummer IEM Mix)
     |                                    |
     ├──→ Aux 2 Send: -6 dB              ├──→ Aux 2 Send: 0 dB
     |    (Guitarist IEM Mix)             |    (Guitarist IEM Mix)
     |                                    |
     ↓                                    ↓
[TO MAIN MIX]                       [TO MAIN MIX]

         │                                │
         │                                │
         └────────┬───────────────────────┘
                  │
                  ↓
         ┌──────────────────┐
         │   AUX 1 BUS      │ ← All Aux 1 sends sum here
         │  (Drummer IEM)   │    (Stereo: L + R)
         └──────────────────┘
                  │
                  ↓
         ┌──────────────────┐
         │ AUX 1 MASTER     │ ← Overall volume for Aux 1
         │   (L + R)        │
         └──────────────────┘
                  │
                  │ (XLR Cables: L + R)
                  ↓
         ┌────────────────────┐
         │ SENNHEISER G4      │ ← IEM Transmitter 1
         │ TRANSMITTER 1      │    (Rack-mounted at FOH)
         │ (Drummer's Mix)    │
         └────────────────────┘
                  │
                  │ (RF Signal - Wireless)
                  ↓
         ┌────────────────────┐
         │ BODYPACK RECEIVER  │ ← Drummer wears this
         │ (Channel 1)        │    (On belt/in pocket)
         │ AA Batteries       │
         └────────────────────┘
                  │
                  │ (Earphone Cable)
                  ↓
         ┌────────────────────┐
         │    EARPHONES       │ ← Drummer hears this
         │  (In-Ear)          │    ONLY what you send
         └────────────────────┘


         ┌──────────────────┐
         │   AUX 2 BUS      │ ← All Aux 2 sends sum here
         │ (Guitarist IEM)  │    (Stereo: L + R)
         └──────────────────┘
                  │
                  ↓
         ┌──────────────────┐
         │ AUX 2 MASTER     │
         │   (L + R)        │
         └──────────────────┘
                  │
                  │ (XLR Cables: L + R)
                  ↓
         ┌────────────────────┐
         │ SENNHEISER G4      │ ← IEM Transmitter 2
         │ TRANSMITTER 2      │    (Rack-mounted at FOH)
         │ (Guitarist's Mix)  │
         └────────────────────┘
                  │
                  │ (RF Signal - Wireless)
                  ↓
         ┌────────────────────┐
         │ BODYPACK RECEIVER  │ ← Guitarist wears this
         │ (Channel 2)        │
         └────────────────────┘
                  │
                  │ (Earphone Cable)
                  ↓
         ┌────────────────────┐
         │    EARPHONES       │ ← Guitarist hears this
         │  (In-Ear)          │    ONLY what you send
         └────────────────────┘
```

**Key difference from wedge monitors**: IEMs provide complete isolation. Musicians hear ONLY what you send in their aux mix, not stage sound.

### Pre-Fader vs Post-Fader Sends

**Pre-Fader** (Typical for IEM Monitors):
```
CHANNEL
   │
   ├──→ Aux Send (PRE) ──→ IEM Transmitter ──→ Musician's Ears
   │                       (Independent of fader)
   │
   ├──→ Fader
   │
   └──→ Main Mix
```
**Why**: You can turn channel down in main mix without affecting IEM mix

**Critical for IEMs**: Pre-fader sends ensure musicians hear consistent levels regardless of FOH mix changes

**Post-Fader** (Typical for Effects):
```
CHANNEL
   │
   ├──→ Fader
   │     │
   │     ├──→ Main Mix
   │     │
   │     └──→ FX Send (POST) ──→ Reverb
   │                             (Follows fader)
```
**Why**: Effect amount follows main mix level

---

## Effects Path

### Reverb Send and Return

```
CHANNEL 1 (Lead Vocal)
     |
     | [Processing: Gain, EQ, Comp...]
     |
     ├──→ FX 1 Send: -12 dB ───┐
     |                          │
     ├──→ Fader: -3 dB          │
     |                          │
     └──→ Main Mix (L/R)        │
                                │
CHANNEL 2 (Backing Vocal)       │
     |                          │
     | [Processing...]          │
     |                          │
     ├──→ FX 1 Send: -15 dB ───┤
     |                          │
     ├──→ Fader: -8 dB          │
     |                          │
     └──→ Main Mix (L/R)        │
                                │
         [Other channels        │
          can also send         │
          to FX 1...]           │
                                │
                                ↓
                    ┌─────────────────────┐
                    │    FX 1 BUS         │ ← All FX 1 sends sum
                    └─────────────────────┘
                                │
                                ↓
                    ┌─────────────────────┐
                    │  REVERB PROCESSOR   │ ← Hall Reverb
                    │                     │    Decay: 2.0 sec
                    │  Settings:          │    Mix: 100% wet
                    │  - Type: Hall       │
                    │  - Decay: 2.0s      │
                    │  - Pre-delay: 30ms  │
                    │  - Mix: 100% wet    │
                    └─────────────────────┘
                                │
                                ↓
                    ┌─────────────────────┐
                    │  FX 1 RETURN        │ ← Wet signal only
                    │  Fader: -5 dB       │    (You control amount)
                    └─────────────────────┘
                                │
                                ↓
                          MAIN MIX (L/R)
                                │
                                ↓
                            SPEAKERS
```

### Key Points

- **FX sends**: How much signal goes TO the effect
- **FX return**: How much processed signal comes BACK
- **100% wet mix**: Return contains ONLY processed signal (no dry)
- **Control**: Adjust send level AND return level for desired amount

---

## Multiple Microphone Setup

### Full Band Signal Flow

```
                    ┌─────────────────────────────────────┐
                    │      MACKIE DL32 MIXER              │
                    │                                     │
┌─────────┐         │  ┌──────┐                          │
│ Kick    ├─────────┼─→│ Ch 1 ├──┐                       │
│ Mic     │ XLR     │  └──────┘  │                       │
└─────────┘         │             │                       │
                    │             │                       │
┌─────────┐         │  ┌──────┐  │                       │
│ Snare   ├─────────┼─→│ Ch 2 ├──┤                       │
│ Mic     │         │  └──────┘  │                       │
└─────────┘         │             │                       │
                    │             │                       │
┌─────────┐         │  ┌──────┐  │                       │
│Overhead ├─────────┼─→│ Ch 6 ├──┤                       │
│ L       │         │  └──────┘  │                       │
└─────────┘         │             ├──→ [DRUM SUBGROUP]   │
                    │             │    (Optional)         │
┌─────────┐         │  ┌──────┐  │                       │
│Overhead ├─────────┼─→│ Ch 7 ├──┤                       │
│ R       │         │  └──────┘  │                       │
└─────────┘         │             │                       │
                    │             │                       │
┌─────────┐         │  ┌──────┐  │                       │
│ Bass    ├─────────┼─→│ Ch 9 ├──┘                       │
│ DI      │         │  └──────┘                          │
└─────────┘         │             ↓                       │
                    │                                     │
┌─────────┐         │  ┌──────┐   ┌──────────────┐      │
│Guitar 1 ├─────────┼─→│Ch 10 ├──→│   MIX BUS    │      │
│ Mic     │         │  └──────┘   │              │      │
└─────────┘         │              │  All channels│      │
                    │  ┌──────┐   │  combine here│      │
┌─────────┐         │  │Ch 11 ├──→│              │      │
│Guitar 2 ├─────────┼─→└──────┘   │  (L + R)     │      │
│ Mic     │         │              └──────┬───────┘      │
└─────────┘         │                     │              │
                    │                     ↓              │
┌─────────┐         │  ┌──────┐   ┌──────────────┐      │
│ Keys L  ├─────────┼─→│Ch 13 ├──→│ MASTER FADER │      │
└─────────┘         │  └──────┘   └──────┬───────┘      │
                    │                     │              │
┌─────────┐         │  ┌──────┐          │              │
│ Keys R  ├─────────┼─→│Ch 14 ├──────────┘              │
└─────────┘         │  └──────┘                         │
                    │                     │              │
┌─────────┐         │  ┌──────┐          │              │
│ Lead    ├─────────┼─→│Ch 17 ├──────────┤              │
│ Vocal   │         │  └──────┘          │              │
└─────────┘         │                     │              │
                    │  ┌──────┐          │              │
┌─────────┐         │  │Ch 18 │          ↓              │
│Backing  ├─────────┼─→└──────┘   ┌──────────────┐      │
│Vocal 1  │         │              │ MAIN OUTPUT  │      │
└─────────┘         │              │   (L + R)    │      │
                    │              └──────┬───────┘      │
┌─────────┐         │  ┌──────┐          │              │
│Backing  ├─────────┼─→│Ch 19 │          │              │
│Vocal 2  │         │  └──────┘          │              │
└─────────┘         │                     │              │
                    └─────────────────────┼──────────────┘
                                          │
                            ┌─────────────┴─────────────┐
                            │                           │
                       XLR Cable                   XLR Cable
                            │                           │
                            ↓                           ↓
                    ┌────────────────┐      ┌────────────────┐
                    │ RCF SPEAKER L  │      │ RCF SPEAKER R  │
                    │  (Active)      │      │  (Active)      │
                    └────────────────┘      └────────────────┘
                            │                           │
                       Sound Waves                  Sound Waves
                            │                           │
                            └────────────┬──────────────┘
                                         │
                                         ↓
                                   CONGREGATION
```

---

## Troubleshooting with Signal Flow

### No Sound from One Channel - Trace the Path

```
Problem: Channel 17 (Lead Vocal) - No sound

Troubleshooting path:

[1] MIC
    ├─ Is mic plugged in? ☑ YES
    ├─ Is cable good? ☑ YES
    └─ Signal reaching mixer? → Check next stage

[2] INPUT METER
    ├─ Does meter show signal? ☐ NO
    └─ → Problem is at input stage

[3] GAIN
    ├─ Is gain set to minimum? ☑ YES ← FOUND IT!
    └─ Turn up gain → FIXED

OR if meter shows signal:

[3] GATE
    ├─ Is gate threshold too high? → Try disabling

[4] FADER
    ├─ Is fader at -∞? → Bring up

[5] MUTE
    ├─ Is channel muted? → Unmute

[6] ROUTING
    ├─ Is channel routed to main? → Check routing

[7] MASTER FADER
    ├─ Is master at -∞? → Bring up

[8] OUTPUT CABLE
    ├─ Is XLR connected? → Check connections

[9] SPEAKER
    ├─ Is speaker powered? → Turn on

Trace signal from INPUT → OUTPUT until you find where it stops.
```

### Feedback - Identify the Loop

```
Feedback Loop:

SPEAKER
   │
   │ Sound waves
   │
   ↓
MICROPHONE (picks up speaker sound)
   │
   │ Electrical signal
   │
   ↓
MIXER (amplifies signal)
   │
   │ Amplified signal
   │
   ↓
SPEAKER (outputs louder)
   │
   │ LOOP CONTINUES → SQUEAL!
   │
   └──→ [BACK TO MICROPHONE] ← FEEDBACK LOOP


Break the loop:
1. Lower GAIN (reduce amplification)
2. Lower FADER (reduce level to speaker)
3. Move MIC away from SPEAKER (less pickup)
4. Point MIC away from SPEAKER (cardioid rejection)
5. Cut FEEDBACK FREQUENCY with EQ (reduce that specific frequency)
```

---

## Mental Model Summary

### The Big Picture

```
SOURCES (Mics, Instruments)
        ↓
   [INPUT GAIN] ← Set levels correctly
        ↓
  [PROCESSING] ← Shape tone, control dynamics
        ↓
    [FADERS] ← Balance mix
        ↓
   [MAIN MIX] ← All sources combined
        ↓
  [MASTER OUT] ← Overall volume
        ↓
   [SPEAKERS] ← Convert electrical to sound
        ↓
      [AIR] ← Sound waves to ears
        ↓
     [EARS] ← Perception
```

### Key Takeaways

1. **Signal flows ONE direction** (can't go backwards)
2. **Each stage affects the next** (problems cascade)
3. **Gain structure is foundation** (set it right first)
4. **Trace the path to troubleshoot** (find where signal stops)
5. **Parallel paths** (monitors and effects) **branch off main path**

---

**Understanding signal flow transforms you from "button pusher" to "engineer who knows what they're doing."**

**Next**: Navigate the entire learning system with [INDEX.md](INDEX.md).
