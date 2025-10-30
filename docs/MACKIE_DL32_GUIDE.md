# Mackie DL32 Digital Mixer Complete Guide

Everything you need to know about your specific equipment. This guide assumes you've read the Beginners Guide and understand basic audio concepts.

## Table of Contents

1. [DL32 Overview](#dl32-overview)
2. [Physical Setup](#physical-setup)
3. [Master Fader App Basics](#master-fader-app-basics)
4. [Complete Channel Strip Walkthrough](#complete-channel-strip-walkthrough)
5. [Common Tasks Step-by-Step](#common-tasks-step-by-step)
6. [Saving and Recalling Your Mix](#saving-and-recalling-your-mix)
7. [Effects and Processing](#effects-and-processing)
8. [Monitor Mixing (Aux Sends)](#monitor-mixing-aux-sends)
9. [Troubleshooting](#troubleshooting-dl32-specific)
10. [Tips and Tricks](#tips-and-tricks)
11. [Recommended Settings for Church Worship](#recommended-settings-for-church-worship)

---

## DL32 Overview

### What You Have

**Mackie DL32R (or DL32S)**:
- 32 input channels
- 14 aux/monitor sends
- 6 FX buses with built-in effects
- iPad/tablet wireless control via Master Fader app
- Built-in WiFi router
- Onboard recording capability (depending on model)
- Comprehensive EQ, compression, and gating on every channel

### Strengths

1. **Wireless mixing**: Mix from anywhere in the room (huge advantage)
2. **Scene recall**: Save complete mix settings for different services/bands
3. **Built-in effects**: Professional reverbs and delays included
4. **Clean preamps**: Excellent audio quality
5. **Compact**: 32 channels in rack-mountable unit
6. **Easy to learn app**: More intuitive than many digital mixers

### Limitations

1. **iPad dependent**: If iPad dies or WiFi fails, you're stuck
2. **Menu diving**: Everything is in the app (no physical knobs)
3. **Learning curve**: Takes time to navigate quickly
4. **WiFi can be finicky**: Needs good iPad/mixer connection
5. **Can't adjust multiple things at once**: Unlike analog mixer with multiple hands

### Mitigating the Limitations

**iPad battery**:
- Keep iPad plugged in during service
- Have backup iPad or emergency phone with app installed
- Know where physical panic controls are (master volume on unit)

**WiFi issues**:
- Stay relatively close to mixer
- Avoid interference from other WiFi networks (change channel if needed)
- Reset mixer WiFi if connection drops

**Learning curve**:
- Practice during the week
- Use scene recall for consistent starting point
- Keep cheat sheet handy

---

## Physical Setup

### Back Panel Connections

#### Inputs (32 XLR/TRS Combo Jacks)

**Typical church setup**:

**Channels 1-8: Drum Kit**
- 1: Kick (inside)
- 2: Snare (top)
- 3: Hi-hat
- 4: Rack tom
- 5: Floor tom
- 6: Overhead L
- 7: Overhead R
- 8: Room mic (optional)

**Channels 9-12: Bass and Guitars**
- 9: Bass DI
- 10: Electric guitar 1
- 11: Electric guitar 2
- 12: Acoustic guitar

**Channels 13-16: Keys/Tracks**
- 13: Keys L
- 14: Keys R
- 15: Backing tracks L
- 16: Backing tracks R

**Channels 17-24: Vocals**
- 17: Lead vocal
- 18: Lead vocal (backup/speaking)
- 19-24: Backup vocals/choir

**Channels 25-32: Spare/Congregation**
- 25-28: Additional instruments (horns, strings, etc.)
- 29-30: Congregation/ambient mics
- 31-32: Spare for guests

**Label everything!** Use tape and label maker on mixer and on stage ends of cables.

#### Outputs (Main Outputs - XLR)

**Main L/R**: Connect to your main RCF speakers

**Connection**:
1. XLR cable from Main L output → RCF speaker (left side of stage/congregation)
2. XLR cable from Main R output → RCF speaker (right side of stage/congregation)

**RCF speaker settings**:
- Input gain: Start at 12 o'clock (unity)
- Input selector: Set to XLR/balanced
- Can be adjusted if mixer output is too hot or too quiet

#### Aux Outputs (For Monitors)

**Aux 1-6**: Typically used for monitor sends
- Aux 1: Drummer monitor
- Aux 2: Bass player monitor
- Aux 3: Guitar player monitor
- Aux 4: Keys player monitor
- Aux 5: Vocalist monitor
- Aux 6: Extra/side-fill

**Aux 7-14**: Additional monitor or effects sends

**Connection**: XLR out to powered monitors on stage

#### Other Connections

**Dante** (if your model has it): Network audio - likely not needed for basic church use

**USB**: For firmware updates or recording (model dependent)

**Talkback mic input**: Built-in or external mic for talking to musicians

### Power Up Sequence (Critical!)

**Always power on in this order**:

1. **Phantom power off** (if you have condenser mics that will be plugged in)
2. **Mixer on** (power switch on back, wait 30 seconds for full boot)
3. **Connect iPad** (wait for Master Fader app to connect)
4. **Set all faders to -∞** (off)
5. **Turn on phantom power** (for condenser mics that need it)
6. **Speakers on last** (power on main PA)

**Why this order matters**:
- Prevents loud pops through speakers
- Prevents damage to powered speakers
- Prevents mic pop when phantom power turns on

**Power down sequence** (reverse):

1. Speakers off first
2. Turn phantom power off
3. Mixer off last

### Physical Controls on Unit

The DL32 has minimal physical controls:

**Front panel**:
- Meters showing input/output levels
- Possibly headphone jack (model dependent)

**Back panel**:
- Power switch
- WiFi reset button
- All audio connections

**Everything else is in the app!**

---

## Master Fader App Basics

### Initial Setup

1. **Download Master Fader app**:
   - iOS: App Store (Master Fader 5.0 or later)
   - Android: Google Play
   - Free download

2. **Connect to DL32 WiFi**:
   - DL32 creates its own WiFi network
   - Network name: Usually "DL32R-XXXX" or similar
   - Password: Check mixer documentation or may be on label
   - Go to iPad Settings → WiFi → Select DL32 network

3. **Launch app**:
   - Should auto-connect to mixer
   - If not, tap "Connect" and select your mixer

4. **Verify connection**:
   - Top bar should show mixer name
   - Should see live metering
   - Test by moving a fader (should hear change if speaker on)

### App Layout Overview

**Main mixer view** (this is where you'll spend most of your time):

```
┌─────────────────────────────────────┐
│  [Mixer Name]   [Master] [More]     │  ← Top bar
├─────────────────────────────────────┤
│                                     │
│  [Master Meters]                    │  ← Shows output levels
│                                     │
├─────────────────────────────────────┤
│  Chan 1  Chan 2  Chan 3  Chan 4    │
│  [===  ] [====] [=   ] [=====]     │  ← Channel meters/faders
│   Lead   BVox1   BVox2   Keys      │  ← Channel names
│    │       │       │       │        │
│   [-5]   [-8]   [-10]   [-3]      │  ← Fader positions
└─────────────────────────────────────┘
```

**Swipe left/right**: Navigate through channels (shows 4-8 at a time depending on iPad orientation)

**Tap channel**: Opens detailed channel view

**Tap Master**: Opens master output controls

### Navigation

**Main screens** (access via bottom tabs or top menu):

1. **Mixer View** (main screen):
   - See faders for multiple channels
   - Quick access to most-used controls
   - Where you'll spend most of your time during service

2. **Meters View**:
   - See input metering for all channels
   - Good for checking which mics are active
   - Quick gain staging

3. **Channel View** (tap any channel):
   - Detailed controls for one channel
   - EQ, compression, gate, effects sends
   - Most detailed editing

4. **Master View**:
   - Main output controls
   - Master fader
   - Master EQ/compression (if you use it)
   - Effects returns

5. **Routing**:
   - Advanced input/output routing
   - Usually set once and left alone

6. **Scenes**:
   - Save/recall complete mix settings
   - Essential for week-to-week consistency

### Quick Gestures

**Single tap on fader**: Opens channel view (detailed controls)

**Long press on fader**: Enables fader automation (advanced)

**Swipe left/right**: Navigate through channels

**Two-finger pinch/expand**: Zoom number of visible faders (some app versions)

**Tap meters**: Sometimes cycles metering mode

**Tap channel name**: Opens naming dialog

---

## Complete Channel Strip Walkthrough

Let's walk through every control for a single channel.

### Accessing Channel Controls

1. In mixer view, **tap the channel** you want to edit
2. Channel detail view opens
3. You'll see multiple sections

### Input Section

#### Preamp/Gain

**Where**: Top of channel view, usually labeled "Gain" or "Input Gain"

**What it does**: Sets microphone preamp level

**How to adjust**:
1. Have musician play/sing at loudest volume
2. Watch input meter (usually on left side of channel view)
3. Adjust gain so peaks hit -18 to -12 dB (green, occasional yellow)
4. **Never should hit red (0 dB)**

**Visual cue**: Most apps show color meter:
- Green: Good
- Yellow: Approaching limit
- Red: Clipping (too high!)

**Touch and drag** or **use +/- buttons** to adjust

**Typical settings**:
- Vocals: 12 o'clock to 3 o'clock (varies with singer)
- Acoustic guitar: 9 o'clock to 12 o'clock
- Drum overheads: 10 o'clock to 1 o'clock
- Bass DI: 9 o'clock to 11 o'clock
- Electric guitar mic: 9 o'clock to 12 o'clock

#### Phantom Power (+48V)

**Where**: Usually near gain control, labeled "+48V" or "Phantom"

**What it does**: Provides power to condenser microphones

**When to use**:
- Condenser mics (acoustic guitars, overheads, choir mics)
- DI boxes (some, not all)

**When NOT to use**:
- Dynamic mics (SM58, SM57, etc.) - won't hurt them but unnecessary
- Ribbon mics (can damage them!)

**How to engage**:
- **Important**: Turn fader down first
- Tap phantom power button to enable
- Turn fader back up
- (Prevents loud pop)

#### Pad

**Where**: Near gain control, labeled "Pad" or "-20dB"

**What it does**: Reduces input signal by 20 dB

**When to use**:
- Very loud sources (kick drum mic right next to beater)
- If gain is all the way down and signal is still too hot

**Most church sources won't need this**

#### High-Pass Filter (HPF)

**Where**: Usually in EQ section or input section

**What it does**: Cuts all frequencies below selected frequency

**Settings**: Usually adjustable from 20 Hz to 200 Hz

**When to use**: On almost everything except kick, bass, floor tom

**Typical settings**:
- Vocals: 80-100 Hz (removes rumble, mic handling, plosives)
- Acoustic guitar: 80-100 Hz (removes boominess)
- Electric guitar: 100-120 Hz (removes low mud)
- Snare: 80-100 Hz (removes kick bleed)
- Overheads: 100-150 Hz (cymbals don't need low end)

**How to adjust**:
- Tap HPF button to enable
- Adjust frequency with slider
- Listen while adjusting - should sound cleaner, not thin

### Gate/Dynamics Section

**Where**: Usually section labeled "Gate" or "Dynamics" or "Expander"

**What it does**: Silences channel when signal drops below threshold

**Why you use it**:
- Reduce drum bleed into vocal mics
- Clean up ambient noise
- Reduce stage noise in quiet moments

**Parameters**:

**Threshold**: Volume level where gate opens
- Set just below normal playing/singing level
- Too high: Cuts off quiet notes
- Too low: Doesn't reduce noise

**Range (or Depth)**: How much to reduce signal when gate is closed
- Higher = more aggressive
- Start with -20 dB

**Attack**: How fast gate opens
- Fast (0-5 ms): Instruments with sharp attack (drums, staccato)
- Medium (5-10 ms): Vocals
- Slow (10-20 ms): Sustained instruments

**Release**: How fast gate closes after signal drops below threshold
- Fast (50-100 ms): Tight, choppy (drums)
- Medium (100-300 ms): Natural (vocals, most instruments)
- Slow (300-500 ms): Smooth (sustained instruments)

**When to use gates**:
- Drums (except overheads): Reduce bleed
- Vocals: Reduce stage noise (use gentle settings)

**When NOT to use gates**:
- Instruments with long sustain (cymbals, keyboards)
- If it makes sound unnatural
- Overheads (cuts off cymbal decay)

**Quick start settings for vocals**:
- Threshold: Set so gate opens when singing, closes during band-only moments
- Range: -20 dB
- Attack: 5 ms
- Release: 200 ms

### EQ Section

**Where**: Usually labeled "EQ", shows frequency graph

**What it is**: 4-band parametric EQ

**The four bands**:

#### Band 1: High-Pass Filter (Covered above)

#### Band 2: Low Frequency (Low shelf or parametric)

**Typical controls**:
- Frequency: 20 Hz - 500 Hz (adjustable center point)
- Gain: -15 dB to +15 dB (cut or boost)
- Q (bandwidth): How wide the boost/cut affects

**Common uses**:
- Cut 100-200 Hz: Reduces boominess
- Cut 250 Hz: Reduces mud
- Boost 100 Hz: Adds warmth (gentle!)

#### Band 3 & 4: Mid Frequencies (Parametric)

**Typical controls**:
- Frequency: 200 Hz - 10 kHz
- Gain: -15 dB to +15 dB
- Q (bandwidth): Narrow to wide

**Common uses**:
- Cut 400-500 Hz: Reduces boxiness
- Cut 250-500 Hz: Reduces mud (common on most sources)
- Boost 3-5 kHz: Adds vocal presence and clarity
- Cut 2-4 kHz: Reduces harshness

#### Band 5: High Frequency (High shelf or parametric)

**Typical controls**:
- Frequency: 2 kHz - 20 kHz
- Gain: -15 dB to +15 dB
- Q (bandwidth): How wide the shelf

**Common uses**:
- Boost 10 kHz: Adds air and sparkle (gentle!)
- Cut 5-8 kHz: Reduces sibilance (harsh "S" sounds)
- Cut 2-4 kHz: Reduces harshness

**How to use EQ controls**:

1. **Tap EQ section** to expand
2. **Visual graph shows frequency response** (line going up/down)
3. **Tap and drag points** on graph to adjust
4. **Or use parameter sliders** below graph for precise control

**EQ workflow**:

1. **Engage HPF first** (cut lows you don't need)
2. **Listen for problems**: Mud? Harshness? Boxiness?
3. **Cut problem frequencies**:
   - Boost that frequency range temporarily (+10 dB)
   - Sweep through frequencies to find the problem
   - Cut that frequency (-3 to -6 dB)
4. **Only boost if needed**: Usually 3-5 kHz on vocals for clarity
5. **Keep Q (bandwidth) medium**: Too narrow sounds weird
6. **Small moves**: 1-3 dB cuts/boosts, rarely more than 6 dB

**Typical vocal EQ**:
- HPF: 80-100 Hz
- Cut 250 Hz by -3 dB (reduce mud)
- Boost 3-5 kHz by +2-3 dB (add clarity/presence)
- Optional: Boost 10 kHz by +1-2 dB (add air)

### Compressor Section

**Where**: Usually labeled "Comp" or "Compressor"

**What it does**: Reduces dynamic range (makes loud parts quieter, then you turn the whole thing up)

**Why you use it**:
- Vocal consistency (quiet parts don't disappear)
- Bass evenness (all notes same volume)
- Control loud moments

**Parameters**:

**Threshold**: Volume level where compression starts
- Lower threshold = more compression
- Higher threshold = less compression
- Set so compression engages during normal singing/playing

**Ratio**: How much compression to apply
- 2:1 = gentle (start here)
- 4:1 = moderate (good for vocals)
- 8:1 = heavy (limiting, for control)
- Higher ratio = more compression

**Attack**: How fast compressor engages after signal crosses threshold
- Fast (0-5 ms): Catches transients (drums, bass)
- Medium (10-20 ms): Vocals (preserves some attack)
- Slow (30-50 ms): Gentle, musical

**Release**: How fast compressor disengages after signal drops below threshold
- Fast (50-100 ms): Punchy (can sound choppy)
- Medium (100-300 ms): Natural (vocals, most sources)
- Slow (300-500 ms): Smooth (bass, pads)
- Auto: Usually a safe bet

**Knee**: How gradual compression engages
- Hard knee: Sudden compression (more obvious)
- Soft knee: Gradual compression (more transparent)
- Use soft knee for most church applications

**Makeup Gain**: Boosts signal after compression
- Auto makeup: Usually fine
- Manual: Adjust so compressed and uncompressed are same loudness

**Gain Reduction Meter**: Shows how much compression is happening
- Goal: -3 to -6 dB of gain reduction on peaks
- More than -10 dB: Probably too much

**Quick start settings for vocals**:
- Threshold: Set so gain reduction shows -3 to -6 dB on normal singing
- Ratio: 4:1
- Attack: 10-20 ms
- Release: Auto or 150 ms
- Knee: Soft
- Makeup: Auto

**When to use compression**:
- Vocals: Always
- Bass: Usually
- Acoustic instruments: Sometimes (gentle settings)
- Drums: Optional (can add punch)

**When to be careful**:
- Don't over-compress (sounds lifeless)
- Watch for "pumping" or "breathing" (too fast release)

### Effects Sends (FX/Aux Sends)

**Where**: Usually section labeled "Sends", "Aux", or "FX"

**What it does**: Sends signal to effects (reverb, delay) or monitors

**Types**:

#### FX Sends (Post-Fader)
- Sends signal to internal effects
- "Post-fader" = send amount follows channel fader
- Used for reverb, delay

#### Aux Sends (Usually Pre-Fader)
- Sends signal to monitor mixes
- "Pre-fader" = send amount independent of channel fader
- Used for stage monitors

**How to adjust**:

1. **Tap Sends/Aux section**
2. **See list of available sends**:
   - FX 1: Reverb 1
   - FX 2: Delay
   - Aux 1: Drummer monitor
   - Aux 2: Vocalist monitor
   - etc.
3. **Adjust send level** for each destination (usually -∞ to +10 dB)

**Typical uses**:

**Vocals**:
- FX 1 (Reverb): -12 to -6 dB (adds space)
- FX 2 (Delay): Off or -18 dB (occasional use)
- Aux sends: As needed for monitors

**Acoustic instruments**:
- FX 1 (Reverb): -15 to -12 dB (gentle)
- Aux sends: As needed

**Drums**:
- FX: Usually none (or very subtle on snare)
- Aux sends: For drummer's monitor

**We'll cover effects and monitors in detail in later sections**

### Channel Fader

**Where**: Bottom of channel view (or in mixer view)

**What it does**: Sets channel level in main mix

**Range**: Usually -∞ (off) to +10 dB

**Goal**: Most faders around -5 to +5 dB (near unity/0 dB)

**How to adjust**:
- Touch and drag fader up/down
- Or use +/- buttons for fine control

**Fader strategy**:
- Start with everything at -∞
- Bring up one at a time
- Set drums first (foundation)
- Add bass (locks with drums)
- Add instruments (supporting role)
- Add vocals last (loudest)

### Pan

**Where**: Usually near fader, labeled "Pan" or "L-R"

**What it does**: Places sound in stereo field

**Range**: Hard left (L) to Center (C) to Hard right (R)

**Strategy for church**:
- Vocals: Center (always)
- Kick: Center
- Bass: Center
- Snare: Center
- Overheads: Wide (L/R for stereo)
- Guitar 1: Slight left (10-20%)
- Guitar 2: Slight right (10-20%)
- Keys: Spread (left side wider left, right side wider right)

**Avoid hard panning** (full left or full right) - sounds unnatural in live context

### Mute/Solo

**Where**: Usually buttons near fader

**Mute button**:
- Silences channel completely
- Use between songs when someone isn't playing
- Or to quickly silence a problem channel

**Solo button**:
- Mutes all other channels (only this channel plays)
- Use during soundcheck to listen to one source in isolation
- Use to diagnose problems
- **Remember to un-solo before service!**

---

## Common Tasks Step-by-Step

### Task 1: Set Gain for a Vocal Mic

1. In **Mixer View**, locate the vocal channel
2. **Tap the channel** to open channel detail view
3. Set **fader to 0 dB** (unity)
4. Ask singer to **sing at their loudest volume**
5. Watch the **input meter** (usually on left side)
6. Adjust **Gain knob** (top of channel view)
7. Goal: Meter peaks at **-18 to -12 dB** (green, occasional yellow)
8. **Never red** (that's clipping/distortion)
9. Once set, **bring fader down** to -∞ and proceed to next channel

### Task 2: Add High-Pass Filter

1. Open **channel detail view**
2. Navigate to **EQ section**
3. Tap **HPF button** to enable
4. Adjust **frequency** (usually 80-100 Hz for vocals)
5. Listen - should sound **cleaner, not thinner**
6. If sounds thin, lower frequency or disable

### Task 3: Basic Vocal EQ

1. Open **channel detail view** for vocal
2. Navigate to **EQ section**
3. Enable **HPF at 80-100 Hz**
4. **Cut mud**:
   - Select Low-Mid band (usually band 2 or 3)
   - Set frequency to 250-300 Hz
   - Cut by -3 dB
   - Adjust Q to medium width
5. **Add clarity**:
   - Select High-Mid band (usually band 4)
   - Set frequency to 3,000-5,000 Hz
   - Boost by +2-3 dB
   - Adjust Q to medium width
6. **Listen and fine-tune**
7. If too harsh, cut 2-4 kHz slightly

### Task 4: Add Compression to Vocal

1. Open **channel detail view** for vocal
2. Navigate to **Compressor section**
3. Set **Ratio: 4:1**
4. Set **Attack: 15 ms**
5. Set **Release: Auto** (or 150 ms)
6. Set **Knee: Soft**
7. Adjust **Threshold**:
   - Have singer sing at normal volume
   - Lower threshold until you see -3 to -6 dB gain reduction
8. Check **Makeup Gain is on** (usually auto)
9. Listen - should sound more consistent, not squashed

### Task 5: Send Vocal to Reverb

1. Ensure **reverb effect is loaded** (covered in Effects section)
2. Open **channel detail view** for vocal
3. Navigate to **Sends section**
4. Find **FX 1** (or whichever bus has your reverb)
5. Set send level to **-12 dB** (start conservative)
6. Go to **Master View** → **FX Returns**
7. Bring up **FX 1 return fader** to -5 to 0 dB
8. Listen - you should hear subtle reverb on vocal
9. Adjust send level to taste (less is more)

### Task 6: Create a Monitor Mix for Drummer

1. Navigate to **Aux Sends** (usually accessed from Master View or dedicated Monitors view)
2. Select **Aux 1** (or whichever aux feeds drummer's monitor)
3. You'll see sends for all channels to this aux
4. Ask drummer what they want to hear
5. Typical drummer monitor mix:
   - Kick: 0 dB (loud)
   - Snare: -3 dB
   - Overheads: -6 dB (cymbals)
   - Bass: -3 dB (locks with drums)
   - Click track: 0 dB (if using)
   - Vocals: -6 dB (reference)
6. Adjust **Aux 1 master send** to set overall monitor volume
7. Ask drummer if they need adjustments

### Task 7: Balance a Basic Mix

Starting from scratch:

1. **Set all faders to -∞** (off)
2. **Start with drums**:
   - Bring up kick fader to -5 dB
   - Add snare to -5 dB
   - Balance kick/snare so both are clear
   - Add overheads to -8 dB (cymbals)
   - Add toms to -10 dB (only if playing)
3. **Add bass**:
   - Bring up to -5 dB
   - Should "lock" with kick drum
   - Hear both kick and bass distinctly
4. **Add guitars/keys**:
   - Bring up to -8 to -10 dB
   - Supporting role
   - Should hear them but not dominate
5. **Add vocals last**:
   - Bring up to -3 to 0 dB
   - Should be clearly loudest element
   - Every word intelligible
6. **Fine-tune balance**:
   - Adjust faders until balanced
   - Check from congregation area

### Task 8: Mute Channels Between Songs

1. In **Mixer View**, identify channels not needed for next song
2. **Tap Mute button** on each channel
3. Channels dim and "M" indicator shows
4. To unmute, tap Mute button again

**Pro tip**: Use Scenes (covered next) to store mute states for different songs

---

## Saving and Recalling Your Mix

This is one of the most powerful features of the DL32.

### What Are Scenes?

**Scenes** are snapshots of your entire mix:
- All fader positions
- All EQ settings
- All compression settings
- All effects sends
- All routing
- All mutes
- Everything!

**Why they're essential**:
- Week-to-week consistency
- Same band sounds the same each week
- Quick setup (recall saved mix instead of starting from scratch)
- Different bands/services can have different scenes

### Creating Your First Scene

1. **Mix your service**:
   - Set gain for all channels
   - EQ everything
   - Set compression
   - Balance faders
   - Add effects
   - Get it sounding good

2. **Save the scene**:
   - Tap **Scenes** button (usually top menu)
   - Tap **Save** or **Store**
   - Name it: "Sunday Morning Main Band" or similar
   - Confirm save

3. **Your scene is now stored**

### Recalling a Scene

Next week, when same band returns:

1. Power up system
2. Connect iPad to mixer
3. Open **Master Fader app**
4. Tap **Scenes**
5. Select **"Sunday Morning Main Band"** scene
6. Tap **Recall** or **Load**
7. All settings instantly restore

**Important**: You'll still need to:
- Set gain (if musicians play at different volumes)
- Fine-tune fader balance
- But all EQ, compression, effects are recalled

### Scene Management Strategy

**Create scenes for**:
- Different bands/worship teams
- Different service types (contemporary, traditional, special events)
- Different musicians (if lead vocalist changes)
- Special events (Christmas, Easter)

**Naming convention**:
- "Sunday Morning - Team A"
- "Sunday Evening - Traditional"
- "Wednesday Night - Youth"
- "Special - Christmas 2024"

**Scene workflow**:

**Week 1**: Create and dial in your mix, save as scene

**Week 2**: Recall scene, make minor adjustments, save changes (update scene or save as new)

**Week 3**: Recall scene, should need minimal changes

**Result**: Consistent sound week after week

### Scene Safelist (Advanced)

You can protect certain parameters from scene recall:
- Example: Don't recall input gain (always set manually)
- Example: Don't recall master fader (preserve room volume setting)

**To set up**:
1. Scenes menu → Settings
2. Select "Safelist" or "Recall Filters"
3. Choose which parameters to protect
4. Those parameters won't change when recalling scene

**Common safelist items**:
- Input gain (set manually each time)
- Master fader position
- Phantom power settings

---

## Effects and Processing

The DL32 has built-in professional effects.

### Effects Buses

Your mixer has **6 FX buses**:
- FX 1-4: Usually reverbs and delays
- FX 5-6: Additional effects or returns

Each FX bus:
- Has an effects processor
- Can load different effects (reverb, delay, chorus, etc.)
- Receives signal from channel FX sends
- Returns to main mix via FX return faders

### Loading Effects

1. Navigate to **FX section** (usually in Master View or dedicated FX view)
2. Select **FX 1**
3. Tap **Effect Type**
4. Choose effect from library:
   - Reverbs (Hall, Room, Plate, Chamber)
   - Delays (Stereo, Ping-Pong, Tape)
   - Modulation (Chorus, Flanger, Phaser)
   - Others
5. Effect loads on that FX bus

### Recommended Effects Setup for Church

**FX 1: Hall Reverb**
- Use for: Vocals, acoustic instruments
- Settings:
  - Pre-delay: 20-40 ms
  - Decay time: 1.5-2.5 seconds
  - High-frequency damping: 5-7 kHz (tames brightness)
  - Mix: 100% (you control send amount from channels)

**FX 2: Plate Reverb**
- Use for: Vocals when you want shorter, tighter reverb
- Settings:
  - Decay time: 0.8-1.5 seconds
  - High-frequency damping: 5-7 kHz

**FX 3: Stereo Delay**
- Use for: Occasional vocal effect, rhythmic delay
- Settings:
  - Time: Sync to song tempo (1/4 note, 1/8 note)
  - Feedback: 20-40% (2-4 repeats)
  - Mix: 100%

**FX 4: Spare**
- Keep available for special effects

### Typical FX Routing for Worship

**Lead Vocal**:
- FX 1 (Hall Reverb) send: -12 to -6 dB
- FX 2 (Plate Reverb) send: Off (or alternative to FX 1)
- FX 3 (Delay) send: Off (or -18 dB for subtle effect)

**Backing Vocals**:
- FX 1 (Hall Reverb) send: -15 to -12 dB
- Creates cohesive vocal blend

**Acoustic Guitar**:
- FX 1 (Hall Reverb) send: -18 to -15 dB (very subtle)

**Electric Guitar**:
- Usually no reverb (guitar amp may have built-in)
- Or very subtle

**Keys/Piano**:
- FX 1 (Hall Reverb) send: -15 to -12 dB

**Drums**:
- Usually no effects
- Or very subtle reverb on snare (-20 dB)

### Effects Best Practices

**Less is more**:
- Start with no effects
- Add gradually until you can just barely hear it
- That's usually the right amount

**High-pass filter your reverb**:
- Many reverb effects have HPF built in
- Set to 100-200 Hz
- Prevents muddy low-end buildup

**Match reverb to room**:
- Large sanctuary: Shorter reverb (room is already reverberant)
- Small dry room: Longer reverb (adds space)

**Vocals should float, not swim**:
- Too much reverb = vocals get lost
- Just enough = vocals sit nicely in mix

**Listen from congregation**:
- Effect balance changes with position
- Mix from where people sit

---

## IEM Mixing with Your Sennheiser G4 System

**Your church uses In-Ear Monitors (IEMs)**, not wedge monitors. This fundamentally changes how you create monitor mixes.

### IEM Philosophy: Complete Isolation

**Critical difference**:
- **Wedge monitors**: Musicians hear stage sound + monitor sound
- **IEMs (what you have)**: Musicians hear ONLY what you send them

**This means**:
- Each IEM mix must be comprehensive and complete
- If it's not in their mix, they don't hear it
- You're creating 6 different complete band mixes
- Much more responsibility on you as engineer

**Benefits of IEMs**:
- Much lower stage volume (cleaner FOH mix)
- No feedback issues (musicians don't point at speakers)
- Better hearing protection
- Each musician gets exactly what they need
- Professional results

### Your Sennheiser G4 6-Channel System

**Physical setup**:
- **6 transmitters** rack-mounted at FOH position
- Connected to Mackie DL32 Aux 1-6 outputs
- **6 bodypack receivers** worn by musicians
- **AA batteries** in bodypacks (4-6 hour life)
- **Earphones** plugged into bodypacks

**Typical channel allocation**:
- **Aux 1**: Drummer IEM mix
- **Aux 2**: Bass player IEM mix
- **Aux 3**: Guitarist 1 IEM mix
- **Aux 4**: Guitarist 2 / Keys IEM mix
- **Aux 5**: Lead vocalist IEM mix
- **Aux 6**: Background vocalists IEM mix (shared)

### Pre-Fader Sends (Critical for IEMs)

**Your aux sends MUST be pre-fader**:
- Send level independent of FOH fader
- You can adjust FOH mix without affecting IEM mixes
- Musicians hear consistent levels

**To verify/set**:
1. Go to **Routing** in Master Fader app
2. Find **Aux Sends** section
3. Verify Aux 1-6 all set to **PRE-FADER**
4. Effects sends (if separate) should be POST-FADER

**Set this once, never change it**

### Creating Complete IEM Mixes

#### The IEM Mix Formula

**Every IEM mix needs these 5 elements**:

1. **Their own instrument** (LOUDEST - they need to hear themselves)
2. **Rhythmic foundation** (Kick, snare, bass - everyone needs rhythm)
3. **Melodic reference** (Vocal, keys, or guitar - pitch reference)
4. **Lead vocal** (So they can sing along and follow lyrics)
5. **Everything else** (At lower levels for musical context)

**If any element is missing, the mix doesn't work**

#### Accessing IEM Mix Mode on Master Fader

1. Open **Master Fader** app on iPad
2. Tap **AUX** button (or swipe to Aux view)
3. Select **Aux 1** (first IEM mix)
4. You now see all input channels with their send levels to Aux 1
5. Each channel fader controls how much goes to THIS aux

**Important**: When in Aux view, faders control AUX SENDS, not main mix

#### Building IEM Mix #1: Drummer

**Ask drummer**: "What do you want to hear?"

**Typical needs**:
- Their own drums loudest (but they hear cymbals acoustically, so overheads quieter)
- Bass loud (lock with rhythm)
- Lead vocal moderate (sing along)
- Everything else for context

**Step by step**:

1. Select **Aux 1** (drummer's IEM)

2. Set send levels for each channel:
   - **Kick drum**: 0 dB (LOUD - main reference)
   - **Snare**: 0 dB (LOUD - main reference)
   - **Rack tom**: -6 dB (moderate - they hear it acoustically)
   - **Floor tom**: -6 dB (moderate)
   - **Overhead L**: -12 dB (quiet - mostly for cymbals they don't hit)
   - **Overhead R**: -12 dB (quiet)
   - **Bass guitar**: -3 dB (LOUD - rhythmic lock)
   - **Lead vocal**: -8 dB (moderate - sing along)
   - **Acoustic guitar 1**: -12 dB (context)
   - **Acoustic guitar 2**: -12 dB (context)
   - **Keys L**: -15 dB (context)
   - **Keys R**: -15 dB (context)
   - **Background vocal 1**: -15 dB (awareness)
   - **Background vocal 2**: -15 dB (awareness)
   - **Click track** (if used): -6 dB (moderate reference)

3. Set **Aux 1 Master** to -5 dB (starting point)

4. Ask drummer: "How's your mix? Can you hear everything?"

5. Adjust based on feedback:
   - "Need more kick" → Increase kick send
   - "Too much guitar" → Decrease guitar sends
   - "Everything too loud" → Lower Aux 1 Master
   - "Everything too quiet" → Raise Aux 1 Master

6. **Verify safe level**: If they need to shout to talk with IEMs in, it's too loud

#### Building IEM Mix #2: Bass Player

**Ask bass player**: "What do you need?"

**Typical needs**:
- Their bass loudest
- Kick drum loud (lock together)
- Drums moderate (rhythmic context)
- Vocal and melodic instruments for reference

**Step by step**:

1. Select **Aux 2** (bass player's IEM)

2. Set send levels:
   - **Kick drum**: -3 dB (LOUD - must lock with kick)
   - **Snare**: -6 dB (moderate - rhythmic pulse)
   - **Toms**: -12 dB (awareness)
   - **Overheads**: -12 dB (cymbals for context)
   - **Bass guitar**: 0 dB (LOUDEST - hear themselves)
   - **Lead vocal**: -6 dB (moderate - melodic reference)
   - **Acoustic guitars**: -10 dB (moderate - harmonic context)
   - **Keys**: -12 dB (harmonic context)
   - **Background vocals**: -15 dB (awareness)

3. Set **Aux 2 Master** to -5 dB

4. Get feedback and adjust

#### Building IEM Mix #3 & #4: Guitarists

**Ask each guitarist**: "What do you need?"

**Typical needs**:
- Their guitar loudest
- Drums and bass moderate (rhythm section)
- Vocals moderate (melodic reference)
- Other guitar moderate (harmony awareness)

**For each guitarist (Aux 3, Aux 4)**:

1. Select their aux (Aux 3 or Aux 4)

2. Set send levels:
   - **Kick**: -6 dB (rhythmic reference)
   - **Snare**: -6 dB (rhythmic reference)
   - **Overheads**: -12 dB (context)
   - **Bass**: -8 dB (rhythmic foundation)
   - **Their guitar**: 0 dB (LOUDEST)
   - **Other guitar**: -6 dB (blend/harmony awareness)
   - **Lead vocal**: -6 dB (melodic reference)
   - **Keys**: -10 dB (harmonic context)
   - **Background vocals**: -12 dB (awareness)

3. Set their Aux Master to -5 dB

4. Get feedback and adjust

#### Building IEM Mix #5: Lead Vocalist

**Ask lead vocalist**: "What do you need?"

**Typical needs**:
- Their vocal loudest (critical - must hear themselves)
- Background vocals loud (blend with)
- Instruments moderate (play/sing to)

**Step by step**:

1. Select **Aux 5** (lead vocalist IEM)

2. Set send levels:
   - **Lead vocal**: 0 dB (LOUDEST - must hear themselves clearly)
   - **Background vocal 1**: -3 dB (LOUD - blend and harmonize)
   - **Background vocal 2**: -3 dB (LOUD - blend and harmonize)
   - **Acoustic guitar 1**: -8 dB (play to)
   - **Acoustic guitar 2**: -8 dB (play to)
   - **Keys**: -10 dB (melodic reference)
   - **Kick**: -10 dB (rhythmic reference)
   - **Snare**: -10 dB (rhythmic reference)
   - **Bass**: -12 dB (rhythmic foundation)
   - **Overheads**: -15 dB (context)

3. Set **Aux 5 Master** to -5 dB

4. Get feedback and adjust

**Important for vocalists**: They're very sensitive to their own vocal level. Start with it very loud, they can ask to turn it down.

#### Building IEM Mix #6: Background Vocalists (Shared)

**If background vocalists share one IEM mix** (common):

**Ask them**: "What do you all need?"

**Typical needs**:
- Their vocals loud (hear each other)
- Lead vocal loud (blend with)
- Instruments moderate (pitch and rhythm reference)

**Step by step**:

1. Select **Aux 6** (background vocals shared IEM)

2. Set send levels:
   - **Background vocal 1**: 0 dB (LOUD)
   - **Background vocal 2**: 0 dB (LOUD)
   - **Lead vocal**: -3 dB (LOUD - blend with)
   - **Acoustic guitars**: -8 dB (melodic reference)
   - **Keys**: -8 dB (melodic/harmonic reference)
   - **Kick**: -10 dB (rhythmic reference)
   - **Snare**: -10 dB (rhythmic reference)
   - **Bass**: -12 dB (foundation)

3. Set **Aux 6 Master** to -5 dB

4. Get feedback from both singers

**Alternative**: If you have spare channels, give each BG vocalist their own IEM mix

### IEM Mixing Tips

#### "More Me" Syndrome

**The problem**: Musicians always want more of themselves

**Why it happens**:
- Too much other stuff in their ears
- Their instrument gets buried in full mix

**Solution**:
1. Try turning everything ELSE down first
2. Only turn them up if still not enough
3. Remember: Balanced mix at comfortable volume is better than loud mix

**Wrong approach**: Turn their instrument way up, everything else buried
**Right approach**: Their instrument appropriately loud, everything else supporting

#### Dealing with "I Can't Hear Myself"

**Diagnostic process**:

1. **Check their IEM mix is selected**: Verify you're adjusting correct aux
2. **Check their send level**: Is their instrument in the mix?
3. **Check Aux Master**: Is overall mix level adequate?
4. **Check bodypack volume**: Is musician's pack turned up?
5. **Check batteries**: Weak batteries = weak signal
6. **Try turning other things down**: Often it's not them being too quiet, it's everything else too loud

#### Stereo IEM Mixes

**Your Sennheiser G4 transmits stereo** (L + R), so you can create stereo IEM mixes

**Benefits**:
- More spacious, less fatiguing
- Better separation of instruments
- More natural sound

**How to create stereo IEM mix**:

1. Pan instruments in the aux send:
   - Center: Their instrument, lead vocal, kick, snare, bass
   - Left: Guitar 1, Keys L, BG Vocal 1
   - Right: Guitar 2, Keys R, BG Vocal 2

2. Don't hard-pan (full L or R) - use moderate panning (9 o'clock to 3 o'clock)

3. Keep most important elements centered

**Mono vs Stereo**:
- Stereo: More sophisticated, better for experienced musicians
- Mono: Simpler, safer if one earpiece fails
- Your choice per musician

#### Safe IEM Levels (Hearing Protection)

**Critical safety concern**: IEMs can permanently damage hearing

**Safe levels**:
- 85 dB for 8 hours maximum
- 88 dB for 4 hours maximum
- 91 dB for 2 hours maximum
- For 2-hour service: Stay below ~90 dB average

**How to ensure safe levels**:

1. **Provide balanced mixes**: Musicians shouldn't need to crank it to hear
2. **Educate musicians**: Volume should be comfortable, not loud
3. **Test rule**: If they need to shout to talk with IEMs in, it's too loud
4. **Watch for signs**: Ears ringing after service = too loud
5. **Encourage breaks**: During rehearsal, take IEMs out periodically

**Your responsibility**: Mix well so they don't need dangerously loud levels

### IEM System Setup (Before Soundcheck)

#### Physical Setup

**Before musicians arrive**:

1. **Power up IEM transmitter rack**
   - Turn on power to rack
   - Verify all 6 transmitters show power (LED indicators)
   - Wait 30 seconds for initialization

2. **Verify transmitter frequencies**
   - Check each transmitter display
   - Should show different frequencies (preset channels)
   - If you see frequency conflicts, re-sync (see troubleshooting)

3. **Check cable connections**
   - Aux 1 → Transmitter 1 (L + R XLR)
   - Aux 2 → Transmitter 2
   - ...
   - Aux 6 → Transmitter 6
   - Verify all connections secure

4. **Prepare bodypacks**
   - Check battery levels (replace if <50%)
   - Have spares ready (at least 12 AA batteries)
   - Note which bodypack goes to which musician (label them!)

#### Bodypack Distribution

**As musicians arrive**:

1. **Hand out bodypacks** to each musician
   - "Here's your IEM pack, channel [X]"
   - Verify they know which channel is theirs

2. **Check earphones plugged in**
   - Ensure earphone cable fully inserted
   - No intermittent connections

3. **Turn bodypacks ON**
   - Power button on each pack
   - Verify display shows correct frequency
   - If wrong frequency, re-sync with transmitter

4. **Quick sound check**
   - Send pink noise or music to their aux
   - Ask: "Do you hear signal?"
   - Verify all 6 packs working

### Common IEM Problems and Solutions

#### "I Can't Hear Anything"

**Troubleshooting checklist**:

1. **Battery dead?**
   - Replace batteries (always have spares!)
   - Weak battery = weak/no signal

2. **Volume turned down?**
   - Check bodypack volume control
   - Musician may have turned it way down

3. **Wrong frequency?**
   - Re-sync bodypack with transmitter
   - Follow Sennheiser G4 sync procedure

4. **Earphones unplugged?**
   - Check earphone jack fully inserted
   - Try different earphones

5. **Is signal going to their aux?**
   - Check your aux sends in Master Fader
   - Send something (pink noise, music) to their aux
   - Verify Aux Master is up

6. **Transmitter off or failed?**
   - Check transmitter power
   - Check transmitter meter shows signal

#### "Sound Keeps Cutting Out"

**Causes and solutions**:

1. **Weak batteries**
   - Replace immediately
   - Check battery indicator on bodypack

2. **RF interference**
   - Run frequency scan on transmitter
   - Select different preset frequency
   - Move away from interference source

3. **Too far from transmitters**
   - Typical range: 300 feet line of sight
   - If musician goes offstage/outside, may lose signal
   - Solution: Stay within range

4. **Bodypack position**
   - Bodypack should be on side facing transmitters
   - Don't bury in pocket
   - Keep antenna visible

5. **Metal objects blocking**
   - Large metal structures can block RF
   - Avoid metal belt buckles over bodypack

#### "One Ear Louder Than Other"

**Causes**:

1. **Panning issue** (you accidentally panned something hard L or R)
   - Check aux send panning
   - Verify centered panning for important elements

2. **Bodypack balance control**
   - Check bodypack L/R balance knob
   - Reset to center

3. **Earphone issue**
   - One earphone driver failed
   - Try different earphones

#### "It Sounds Distorted"

**Causes**:

1. **Aux send too hot**
   - Lower send levels
   - Check Aux Master not clipping

2. **Transmitter input overload**
   - Check transmitter input meters
   - Should peak around -12 to -6 dB
   - If clipping, lower Aux Master

3. **Bodypack volume too high**
   - Lower bodypack volume
   - Distortion protection may be kicking in

### Frequency Coordination (Sennheiser G4)

**Your 6-channel system needs interference-free frequencies**

#### Using Factory Presets (Recommended)

**Easiest method**:

1. Put all transmitters in same frequency band (e.g., Band A: 516-558 MHz)
2. Transmitter 1: Select Channel 1 from preset bank
3. Transmitter 2: Select Channel 2 from preset bank
4. Transmitter 3: Select Channel 3 from preset bank
5. Transmitter 4: Select Channel 4 from preset bank
6. Transmitter 5: Select Channel 5 from preset bank
7. Transmitter 6: Select Channel 6 from preset bank

**These presets are pre-coordinated by Sennheiser** to avoid interference

#### Syncing Bodypacks to Transmitters

**For each bodypack**:

1. Stand near its transmitter (within 3 feet)
2. Press **SYNC** button on transmitter (or use IR sync)
3. Bodypack automatically tunes to transmitter frequency
4. Verify bodypack display shows correct frequency
5. Repeat for all 6 bodypacks

**If sync doesn't work**: Manually enter frequency from transmitter display into bodypack

#### When to Rescan Frequencies

**Run frequency scan if**:
- Experiencing dropouts or interference
- First time setting up system
- Moving to new venue
- Other wireless systems operating nearby

**How to scan**:

1. Turn OFF all 6 transmitters
2. On Transmitter 1: Menu → Scan → Start
3. System scans for clear frequencies
4. Select recommended frequency
5. Repeat for Transmitters 2-6, selecting different frequencies each time
6. Sync bodypacks to new frequencies

### IEM Mix Recall and Scenes

**Save your work**:

1. After creating all 6 IEM mixes, **save scene**
2. Name it: "Sunday Band A IEMs" or similar
3. Note which musician on which channel

**Next time same band**:

1. Recall scene
2. Verify musicians on same IEM channels
3. Quick check with each musician
4. Small adjustments only
5. Much faster than rebuilding from scratch

**Multiple bands**:
- Save separate scene for each band configuration
- Include IEM channel assignments in scene notes

### Advanced: Room Mic for Ambient Sound

**Some musicians feel "disconnected" with IEMs** because they can't hear congregation/room

**Solution**: Add room microphone

1. Place condenser mic at FOH position pointed at congregation
2. Route to spare channel
3. Add this channel to all IEM mixes at -20 to -15 dB (quiet)
4. Musicians hear ambient sound without losing IEM isolation benefits

**Benefit**: Musicians feel more connected while maintaining IEM advantages

---

## Troubleshooting (DL32 Specific)

### Problem: iPad Won't Connect to Mixer

**Symptoms**: Master Fader app won't connect, or "No mixer found"

**Solutions**:

1. **Check mixer WiFi is on**:
   - Look for WiFi indicator on mixer
   - Reset WiFi (button on back panel, hold 5 seconds)

2. **Check iPad WiFi settings**:
   - Settings → WiFi
   - Should be connected to DL32 network (not home WiFi)
   - Forget other WiFi networks if competing

3. **Restart app**:
   - Force quit Master Fader app
   - Relaunch

4. **Restart mixer**:
   - Power cycle mixer (speakers off first)
   - Wait 30 seconds for full boot

5. **Check app version**:
   - Ensure Master Fader app is updated
   - Check mixer firmware is updated

### Problem: No Sound from Specific Channel

**Symptoms**: Meter shows signal but no sound

**Check**:

1. **Fader position**: Is fader at -∞? Bring it up
2. **Mute button**: Is channel muted? Unmute it
3. **Gain**: Is gain set too low? Adjust gain
4. **Phantom power**: Condenser mic needs +48V
5. **Output routing**: Is channel routed to main mix? (Usually yes by default)
6. **Master fader**: Is master fader up?

### Problem: Distortion/Clipping

**Symptoms**: Harsh, distorted sound; meters going into red

**Solutions**:

1. **Check input gain**: Most common culprit - turn down gain
2. **Check channel meter**: If showing red, gain is too high
3. **Check fader isn't too high**: Should be around unity
4. **Check master isn't too high**: Should be at unity

### Problem: Noisy/Hissy Sound

**Symptoms**: Lots of background noise, hiss

**Solutions**:

1. **Check gain is adequate**: Too low = noise floor audible
2. **Engage high-pass filter**: Removes low-frequency noise
3. **Check cable quality**: Bad cables introduce noise
4. **Check for ground loops**: Hum from electrical ground issues
5. **Use gate**: Reduces noise when not playing/singing

### Problem: Feedback

Covered extensively in Troubleshooting guide, but quick hits:

1. **Reduce gain** on problematic channel
2. **Point mics away from speakers**
3. **Use narrow EQ cut** at feedback frequency
4. **Check monitor positioning**

### Problem: Can't Hear Effects

**Symptoms**: Sent signal to reverb but can't hear it

**Check**:

1. **FX return faders**: Are they up? (Master View → FX Returns)
2. **FX send amount**: Is send level adequate? (-12 to -6 dB)
3. **Effect loaded**: Is effect actually loaded on that FX bus?
4. **Effect mix**: Is effect mix set to 100% (wet only)?

### Problem: Changes Aren't Saving

**Symptoms**: Made adjustments, but they're gone after reboot

**Solution**:

1. **Save your scene**: Scenes → Store → Name it
2. **Update existing scene**: Scenes → Update → Confirm
3. **Changes aren't permanent until saved**

### Problem: Monitor Feedback

**Symptoms**: Feedback in stage monitors

**Solutions**:

1. **Reduce monitor send level**
2. **Position monitor away from mic**
3. **Angle monitor up at musician (not straight at mic)**
4. **Ring out monitor** (EQ to reduce feedback frequencies)
5. **Check musicians aren't too close to monitor**

---

## Tips and Tricks

### Tip 1: Use Scene Recall as Starting Point

Don't expect scene recall to be perfect week-to-week:
- Recall last week's scene
- Set gain fresh (musicians vary)
- Fine-tune faders
- Save updates

### Tip 2: Name Everything

In app settings, name every channel:
- "Lead Vocal - John"
- "Acoustic Guitar"
- "Keys Left"

Makes navigation much faster

### Tip 3: Color Code Channels

Master Fader app allows color coding:
- Red: Vocals
- Blue: Drums
- Green: Instruments
- Yellow: Keys/tracks

Visual scanning much easier

### Tip 4: Use Groups/DCAs (If Available)

Group similar channels:
- Drum group: Control all drums with one fader
- Vocal group: Control all vocals with one fader

Faster mixing during service

### Tip 5: Keep Master Fader at Unity

Set master fader to 0 dB and leave it there

Adjust room volume with:
- Individual channel faders (rebalance mix)
- Or speaker output level (same balance, different room volume)

### Tip 6: Mix from the Congregation

Huge advantage of wireless mixing:
- Walk to back of room
- Mix from where people sit
- Hear what they hear
- Adjust accordingly

### Tip 7: Charge Your iPad

Have iPad plugged in during service:
- Use long lightning cable
- Keep at mixer or nearby
- Never risk dead iPad mid-service

### Tip 8: Have Backup Plan

**If iPad dies or WiFi fails**:
- Master fader on mixer unit still works (physical control)
- All mix settings stay in place (just can't adjust)
- Have backup iPad or iPhone with app installed
- Or have emergency cable to connect directly (if your model supports)

### Tip 9: Firmware Updates

Periodically check for updates:
- Mixer firmware
- Master Fader app
- Do updates during the week (not before service!)

### Tip 10: Save Multiple Scene Versions

For each band/service:
- "Sunday Main - Working" (your experiments)
- "Sunday Main - Stable" (known good mix)
- "Sunday Main - Backup" (fallback)

Safety net if you mess something up

---

## Recommended Settings for Church Worship

Here are solid starting points for contemporary worship.

### Vocal Channel Template

**Input**:
- Gain: Set by level (-18 to -12 dB peaks)
- Phantom: On (if condenser), Off (if dynamic like SM58)

**Gate**:
- Threshold: -30 dB (adjust to just above noise floor)
- Range: -20 dB
- Attack: 5 ms
- Release: 150 ms

**EQ**:
- HPF: 80-100 Hz (on)
- Cut 250 Hz by -3 dB, Q: 2.0 (reduce mud)
- Boost 3-5 kHz by +2-3 dB, Q: 2.0 (add presence)
- Optional: Boost 10 kHz by +1-2 dB, Q: 1.5 (add air)

**Compressor**:
- Threshold: Adjust for -3 to -6 dB gain reduction
- Ratio: 4:1
- Attack: 15 ms
- Release: Auto (or 150 ms)
- Knee: Soft
- Makeup: Auto

**FX Sends**:
- FX 1 (Reverb): -12 to -6 dB
- FX 2 (Delay): Off or -18 dB

**Fader**: -3 to 0 dB (loud in mix)

### Acoustic Guitar Template

**Input**:
- Gain: Set by level
- Phantom: On (if condenser)

**Gate**: Usually off

**EQ**:
- HPF: 80-100 Hz
- Cut 250-400 Hz by -2-3 dB (reduce boominess)
- Optional: Boost 5-7 kHz by +1-2 dB (add sparkle)

**Compressor**:
- Threshold: Adjust for -2 to -4 dB gain reduction
- Ratio: 3:1 (gentle)
- Attack: 10 ms
- Release: Auto

**FX Sends**:
- FX 1 (Reverb): -18 to -15 dB (subtle)

**Fader**: -8 to -5 dB

### Drum Overhead Template

**Input**:
- Gain: Set by level
- Phantom: On (if condenser)

**Gate**: Off (don't gate cymbals!)

**EQ**:
- HPF: 100-150 Hz (cymbals don't need low end)
- Optional: Cut 200-300 Hz by -2 dB (reduce drum bleed)
- Optional: Boost 8-12 kHz by +1-2 dB (add shimmer)

**Compressor**: Usually off (or very gentle)

**FX Sends**: Usually off

**Fader**: -10 to -5 dB

### Bass DI Template

**Input**:
- Gain: Set by level
- Phantom: Check DI requirements

**Gate**: Optional (reduces noise)

**EQ**:
- HPF: 40-60 Hz (only cut extreme lows)
- Cut or boost 80-100 Hz for weight (adjust to taste)
- Cut 200-300 Hz by -2-3 dB (reduce mud)
- Boost 1-2 kHz by +1-2 dB (add definition/pick attack)

**Compressor**:
- Threshold: Adjust for -4 to -6 dB gain reduction
- Ratio: 4:1
- Attack: 5-10 ms (catch transients)
- Release: Auto

**FX Sends**: None

**Fader**: -5 to -3 dB

---

## Next Steps

### Immediate Next Steps

1. **Read SUNDAY_MORNING_CHECKLIST** for service day procedures
2. **Practice navigating Master Fader app** on your iPad
3. **Label all your cables and channels**
4. **Create your first scene**

### Practice Tasks

1. **Set gain on all channels** (Practice Exercise 1)
2. **Create basic vocal EQ preset** (Practice Exercise 2)
3. **Ring out your system** (Practice Exercise 3)
4. **Build monitor mixes** (Practice Exercise 4)

### When You're Comfortable

1. **Experiment with compression settings**
2. **Try different reverb types and settings**
3. **Create scenes for different bands**
4. **Start training others** (use Training Others guide)

---

## Additional Resources

### Mackie Resources

- Master Fader app (free download)
- DL32 user manual: mackie.com/dl32-manual
- Video tutorials: mackie.com/tutorials
- Master Fader 5.0 quick start guide

### Reference Materials

- Keep **QUICK_REFERENCE** guide at the mixer
- Keep **TROUBLESHOOTING** guide accessible
- Bookmark helpful YouTube tutorials

---

You now have comprehensive knowledge of your Mackie DL32. The key is practice - get hands-on during soundchecks and services, and you'll become proficient quickly.

**Next**: Read [SUNDAY_MORNING_CHECKLIST.md](SUNDAY_MORNING_CHECKLIST.md) for step-by-step service procedures.
