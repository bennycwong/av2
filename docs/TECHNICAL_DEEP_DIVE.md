# Technical Deep Dive

Advanced concepts for the engineer who wants deeper understanding. Goes beyond basics into theory and technique.

## Table of Contents

1. [When to Read This](#when-to-read-this)
2. [Advanced EQ Theory](#advanced-eq-theory)
3. [Compression and Dynamics Deep Dive](#compression-and-dynamics-deep-dive)
4. [Acoustics and Room Interaction](#acoustics-and-room-interaction)
5. [Psychoacoustics](#psychoacoustics)
6. [Digital Audio Concepts](#digital-audio-concepts)
7. [Advanced Mixing Techniques](#advanced-mixing-techniques)
8. [System Design and Optimization](#system-design-and-optimization)

---

## When to Read This

**Read this guide when**:
- You've mastered the basics (Month 4-6+)
- You want deeper understanding of "why"
- You're curious about the theory behind techniques
- You want to optimize and refine your approach
- You're ready to go beyond cookbook recipes

**Don't read this first** - master the basics in BEGINNERS_GUIDE first. This is for deepening knowledge, not starting.

---

## Advanced EQ Theory

### The Science of Equalization

**What EQ actually does**:
- Changes the amplitude of specific frequency ranges
- Creates phase shifts (more on this later)
- Reshapes the frequency spectrum of a sound

**Why it works**:
- Different instruments occupy different frequency ranges
- By carving out space, you prevent masking
- By boosting presence frequencies, you make sounds more intelligible

### Filter Types in Depth

#### High-Pass Filter (HPF) / Low-Cut Filter

**Transfer function**: First or second-order filter
- **Slope**: How steeply it cuts
  - 6 dB/octave (gentle, first-order)
  - 12 dB/octave (moderate, second-order)
  - 18 dB/octave (steep, third-order)
  - 24 dB/octave (very steep, fourth-order)

**Your DL32 likely uses**: 12 dB/octave (Butterworth response)

**What this means**:
- Frequency you set is -3 dB point (not complete cutoff)
- One octave below = -12 dB (for 12 dB/octave slope)
- Gentle rolloff, not brick wall

**Phase impact**:
- HPF introduces phase shift
- More noticeable with steeper slopes
- Generally not audible in live sound context

**Practical application**:
- Vocal HPF at 100 Hz:
  - 100 Hz is -3 dB
  - 50 Hz is -15 dB
  - 25 Hz is -27 dB
- Still passes some low frequency energy, just attenuated

#### Parametric EQ

**Three controls**:

1. **Frequency (Center Frequency)**
   - What frequency is the center of boost/cut

2. **Gain**
   - How much to boost or cut (in dB)

3. **Q (Quality Factor / Bandwidth)**
   - How wide or narrow the affected range
   - Higher Q = narrower (more surgical)
   - Lower Q = wider (more musical)

**Q values explained**:
- Q = 0.5: Very wide (2+ octaves affected)
- Q = 1.0: Wide (about 1.3 octaves)
- Q = 2.0: Medium (about 0.65 octaves)
- Q = 4.0: Narrow (about 0.32 octaves)
- Q = 8.0: Very narrow (surgical)

**When to use narrow Q**:
- Removing feedback frequencies
- Cutting specific resonances
- Surgical problem fixing

**When to use wide Q**:
- Musical tone shaping
- General tonal balance
- Broad frequency range adjustments

**Constant-Q vs Proportional-Q**:
- **Constant-Q**: Q stays same regardless of boost/cut amount
- **Proportional-Q**: Q narrows with boost, widens with cut (more musical)
- Your DL32 likely uses proportional-Q

#### Shelving EQ

**High Shelf**:
- Affects all frequencies above set point
- Gentle slope up to maximum boost/cut
- Good for overall brightness adjustments

**Low Shelf**:
- Affects all frequencies below set point
- Good for overall warmth adjustments

**Shelf slope**:
- Typically 6 dB/octave
- Gradual transition, not abrupt

### Phase and EQ

**The hidden effect**:
- All EQ introduces phase shift
- Boost = phase lead
- Cut = phase lag

**Why it matters**:
- Multiple EQ cuts/boosts accumulate phase shift
- Can affect transient response
- Can affect stereo imaging (if L/R EQ'd differently)

**In practice**:
- Small phase shifts generally inaudible
- Extreme EQ (lots of cuts/boosts) more noticeable
- Another reason to EQ conservatively

### Masking and the Critical Band

**Masking**: When one sound prevents you from hearing another

**Critical bands**: Frequency ranges where masking occurs
- Roughly 1/3 octave wide
- Sounds within same critical band compete for space
- Sounds in different critical bands coexist better

**Example**:
- Male vocal fundamental: 100-150 Hz
- Bass guitar fundamental: 80-120 Hz
- They overlap critical bands = masking
- Solution: Cut 100-150 Hz from bass, or vice versa

**Practical mixing application**:
- Identify instruments in same frequency range
- Cut one to make space for the other
- Create frequency "pockets" for each instrument

### EQ Strategies for Common Sources

#### Vocals

**Problem frequencies**:
- 200-300 Hz: Mud, thickness
- 400-600 Hz: Boxiness, nasality
- 2-3 kHz: Harshness (but also clarity!)
- 6-8 kHz: Sibilance

**Enhancement frequencies**:
- 3-5 kHz: Presence, intelligibility
- 8-12 kHz: Air, sparkle

**Typical vocal EQ curve**:
```
HPF at 80-100 Hz (remove rumble)
Cut 250-300 Hz by -2 to -4 dB (clarity)
Boost 3-5 kHz by +2 to +4 dB (presence)
Optional: Boost 10-12 kHz by +1 to +2 dB (air)
```

#### Acoustic Guitar

**Problem frequencies**:
- 250-400 Hz: Boominess, mud
- 1-2 kHz: Harshness

**Enhancement frequencies**:
- 3-5 kHz: Pick attack, definition
- 8-12 kHz: Sparkle, shimmer

#### Kick Drum

**Key frequencies**:
- 60-80 Hz: Fundamental, thump
- 2-5 kHz: Beater attack, click

**Common approach**:
- HPF at 40-50 Hz (only extreme lows)
- Boost 60-80 Hz for thump
- Cut 200-400 Hz (cardboard sound)
- Boost 3-5 kHz for attack

#### Bass Guitar

**Key frequencies**:
- 80-120 Hz: Fundamental power
- 200-300 Hz: Often muddy (cut)
- 1-2 kHz: Pick/finger attack, definition

**Common approach**:
- HPF at 40-60 Hz
- Boost 80-100 Hz for power
- Cut 200-300 Hz for clarity
- Boost 1-2 kHz for definition

### The "Notch and Sweep" Technique

**For finding problem frequencies**:

1. **Boost a parametric band by +10 dB**
2. **Set Q narrow** (Q = 4-8)
3. **Sweep frequency slowly** while source plays
4. **Listen for worst-sounding frequency** (harshness, resonance, mud)
5. **Stop at that frequency**
6. **Cut by -3 to -6 dB instead of boost**
7. **Widen Q slightly** (Q = 2-4)
8. **Listen to result**

**Why it works**:
- Exaggerating the problem makes it obvious
- Your ears identify the issue
- Then you fix it surgically

---

## Compression and Dynamics Deep Dive

### What Compression Actually Does

**The transfer function**:
- Input signal → Compressor → Output signal
- Above threshold: Gain reduction applied
- Below threshold: No change (or gentle change with soft knee)

**The math**:
- Ratio of 4:1 means:
  - For every 4 dB above threshold
  - Output only increases 1 dB
  - 3 dB of gain reduction

**Example**:
- Threshold: -20 dB
- Ratio: 4:1
- Input signal: -10 dB (10 dB above threshold)
- Without compression: Output -10 dB
- With compression: Output -17.5 dB (2.5 dB increase instead of 10 dB)
- Gain reduction: 7.5 dB

**Then makeup gain**:
- Add +7.5 dB to output
- Now peaks at -10 dB again
- But quiet parts also brought up +7.5 dB
- Result: Reduced dynamic range

### Compression Parameters in Detail

#### Attack Time

**What it controls**: How fast compressor engages after signal crosses threshold

**Fast attack (0-5 ms)**:
- Catches transients immediately
- Good for: Controlling peaks, limiting
- Bad for: Can dull transient, sound unnatural
- Use on: Bass (control peaks), limiting

**Medium attack (10-30 ms)**:
- Lets some transient through
- More natural sound
- Good for: Vocals, most sources
- Use on: Vocals, acoustic guitar, most instruments

**Slow attack (40-100 ms)**:
- Lets full transient through
- Compresses sustain only
- Adds punch
- Use on: Drums (preserve attack)

**Attack time and transients**:
- Transients are first 10-50 ms of sound
- Fast attack reduces transients
- Slow attack preserves transients
- Choose based on whether you want punch or control

#### Release Time

**What it controls**: How fast compressor disengages after signal drops below threshold

**Fast release (50-150 ms)**:
- Compressor stops working quickly
- Can sound pumpy or choppy
- Follows music rhythmically
- Use on: Drums, bass in uptempo music

**Medium release (150-300 ms)**:
- Natural sound
- Most versatile
- Use on: Vocals, most sources

**Slow release (300-1000 ms)**:
- Smooth, gentle compression
- Can sound sluggish on fast material
- Use on: Pads, slow ballads, anything sustained

**Auto release**:
- Adjusts release time based on signal
- Usually a safe bet
- Intelligent algorithm
- Good starting point

**Release and "breathing"**:
- Too fast release = pumping (you hear compression working)
- Too slow release = compression doesn't reset between notes
- Match release to song tempo

#### Threshold

**What it controls**: Level where compression starts

**Lower threshold**:
- More of signal gets compressed
- More gain reduction
- More effect

**Higher threshold**:
- Only peaks get compressed
- Less gain reduction
- Subtle effect

**Setting threshold**:
- Watch gain reduction meter
- Goal: -3 to -6 dB GR on loud parts for vocals
- Adjust threshold to achieve this

#### Ratio

**Common ratios**:

**1:1**: No compression (unity gain)

**2:1**: Gentle compression
- Very subtle
- Natural sound
- Use on: Sources that need light touch

**4:1**: Moderate compression
- Sweet spot for vocals
- Noticeable but not obvious
- Most common ratio

**6:1**: Heavy compression
- Strong effect
- Can sound unnatural if over-applied
- Use on: Sources needing strong control

**8:1**: Limiting territory
- Very strong control
- Use on: Peak limiting, broadcast

**∞:1**: True limiting
- Brick wall limiter
- Signal cannot exceed threshold
- Use on: Master bus protection (rarely in church context)

#### Knee

**Hard knee**:
- Compression starts abruptly at threshold
- More obvious compression
- Good for: Transparent compression of consistent sources

**Soft knee**:
- Compression starts gradually before threshold
- More musical
- Good for: Vocals, acoustic instruments, most sources

**Your DL32 likely offers soft knee** - use it for most sources

#### Makeup Gain

**What it does**: Boosts output after gain reduction

**Why needed**:
- Compression reduces level
- Makeup gain brings it back up
- Result: Same peak level, but higher average level

**Auto makeup**:
- Automatically compensates for gain reduction
- Usually works well
- Good starting point

**Manual makeup**:
- You dial in the amount
- Bypass compression and adjust so compressed and uncompressed are same loudness
- More precise but requires more work

### Advanced Compression Techniques

#### Parallel Compression (New York Compression)

**Not typically done on church FOH systems**, but understand the concept:

1. Send vocal to compressor (via aux send)
2. Compress heavily (8:1, lots of GR)
3. Blend compressed signal with uncompressed (via FX return)
4. Result: Retains transients but has compressed sustain

**Effect**: Vocal sounds powerful and consistent but natural

**In your DL32**: Not easily implemented, but you can approximate with careful serial compression settings

#### Sidechain EQ (Frequency-Conscious Compression)

**What it is**: Compressor responds only to specific frequencies

**Example use**: De-essing
- Compressor triggered by 5-8 kHz range
- When sibilance occurs, compressor reduces level
- Rest of vocal unaffected

**Your DL32 may or may not have this** - check manual. If not, use manual gain reduction on harsh "S" sounds or use narrow EQ cut at sibilant frequencies.

### When to Use Compression

**Always**:
- Vocals (lead and backing)
- Bass (consistent low end)

**Usually**:
- Acoustic instruments with wide dynamic range

**Sometimes**:
- Drums (adds punch, but can also kill dynamics)
- Keys/pads (gentle compression for glue)

**Rarely**:
- Drum overheads (cymbals sound unnatural compressed)
- Already-consistent sources

### Compression vs Limiting

**Compression**: Reduces dynamic range, musical

**Limiting**: Prevents signal from exceeding level, protective

**Ratio difference**:
- Compression: 2:1 to 8:1
- Limiting: 10:1 to ∞:1

**In live sound**:
- Compression for vocals, bass, instruments
- Limiting for master output protection (advanced)

---

## Acoustics and Room Interaction

### How Sound Behaves in Rooms

**Direct sound**: From speaker to your ears, no reflections
- First sound to arrive
- Most important for clarity

**Early reflections**: First reflections off walls/ceiling
- Arrive within 50ms of direct sound
- Can enhance or muddy sound
- Depend on room geometry

**Late reflections / Reverberation**: Multiple reflections creating decay
- Arrive after 50ms
- Creates sense of space
- Too much = muddy mix

### Room Modes and Standing Waves

**What they are**: Resonant frequencies of the room
- Based on room dimensions
- Certain frequencies get amplified
- Others get canceled

**Calculating room modes** (simple formula):
- Fundamental frequency = 1130 / (2 × dimension in feet)
- Example: 40-foot room = 1130 / 80 = 14.1 Hz fundamental

**Why it matters**:
- Bass frequencies sound uneven in room
- Some spots boomy, others weak
- Can't fix with EQ alone (different at every location)

**What you can do**:
- Position speakers to minimize excitation of modes
- Use subwoofers strategically (if you have them)
- EQ can help but won't solve completely
- Accept that bass response varies by location

### The Inverse Square Law

**The principle**: Sound level decreases with distance
- Double the distance = 6 dB quieter (in free field)

**In practice**:
- 10 feet from speaker: X dB
- 20 feet from speaker: X - 6 dB
- 40 feet from speaker: X - 12 dB

**Why it matters**:
- Back of room much quieter than front
- Stage volume competes with PA
- If drums are loud on stage, back of room hears mostly drums, not mix

**Solution**:
- Keep stage volume down
- PA louder than stage
- Position speakers for good coverage

### Critical Distance

**Definition**: Point where direct sound equals reflected sound
- Closer than critical distance: Direct sound dominates (good clarity)
- Farther than critical distance: Reverb dominates (muddy)

**Formula** (don't memorize, just understand concept):
- Depends on room size, absorption, speaker directivity

**Practical implication**:
- Want congregation within critical distance
- Smaller, deader rooms = larger critical distance (good)
- Large, reverberant rooms = smaller critical distance (challenging)

### Speaker Placement

**Height**:
- Higher = better coverage
- Lower = less natural

**Aiming**:
- Aim at audience, not over their heads
- Cover back row without being too loud in front

**Distance from walls**:
- Speakers near walls get bass boost (boundary effect)
- Can be good or bad depending on speaker and room

**Stereo spacing**:
- Wider = more stereo effect but less mono compatibility
- Church context: Moderate spacing usually best

### Managing Stage Volume

**The problem**: Loud amps and drums on stage compete with your PA

**Solutions**:

1. **Amp positioning**: Raise amps off floor, angle toward musician (not congregation)
2. **Amp volume**: As low as musicians can tolerate
3. **In-ear monitors**: Drastically reduces stage volume
4. **Isolation**: Drum shields, amp isolation boxes (advanced)
5. **Mic placement**: Close-mic technique captures direct sound, less stage bleed

**Why it matters**: If you can hear band clearly without PA, you've lost mix control

---

## Psychoacoustics

### How We Perceive Sound

**Loudness perception (Fletcher-Munson curves)**:

At low volumes:
- We're less sensitive to bass and treble
- Midrange dominates

At high volumes:
- We're more sensitive to bass and treble
- More balanced perception

**Implication**:
- Mix at performance volume (not louder or quieter)
- If you mix quiet, will sound bass-heavy when turned up
- If you mix loud, will sound thin when turned down

### The Haas Effect (Precedence Effect)

**The principle**: First sound to arrive determines perceived direction
- Even if later sound is louder

**Example**:
- Guitar amp on stage (40ms to audience)
- Guitar through PA (20ms to audience)
- PA arrives first = sound seems to come from PA
- Even if amp is louder!

**Why it matters**:
- As long as PA arrives first, you control the image
- Keep delay under 30-40ms (speed of sound issue)
- Properly placed PA dominates perception

### Masking

**Temporal masking**: Loud sound masks softer sounds immediately before/after

**Frequency masking**: Loud sound in one frequency range masks nearby frequencies

**Practical application**:
- Turn down competing instruments rather than turning up buried instrument
- Create frequency space for each source

### The Cocktail Party Effect

**What it is**: Ability to focus on one sound in noisy environment

**Why it matters**:
- Clear, prominent vocals help brain lock onto them
- Even in loud mix, intelligibility possible
- But requires proper vocal level and clarity

---

## Digital Audio Concepts

### Sample Rate and Bit Depth

**Your DL32 operates at**:
- 48 kHz sample rate (48,000 samples per second)
- 24-bit resolution (16,777,216 possible values per sample)

**What this means**:
- Can capture frequencies up to 24 kHz (Nyquist theorem: sample rate / 2)
- 144 dB theoretical dynamic range (way more than needed)
- Essentially perfect audio fidelity

**You don't need to worry about this** - your mixer handles it

### Latency

**What it is**: Delay between input and output in digital system

**Your DL32 latency**: Around 1-2 milliseconds
- Imperceptible
- Much faster than speed of sound (1 foot = 1ms)

**When latency matters**: Complex routing, external processors (which you probably aren't using)

### Digital vs Analog

**Digital advantages** (your DL32):
- Scene recall
- No noise floor increase with EQ/processing
- Repeatable settings
- Remote control (iPad)
- Advanced processing built-in

**Analog advantages** (traditional mixers):
- Faster hands-on control (physical knobs)
- No learning curve for digital interface
- Some argue "warmer" (debatable)

**You have digital - embrace its strengths**

---

## Advanced Mixing Techniques

### Mix Bus Processing

**What it is**: Processing on the master output (affects entire mix)

**Your DL32 has master EQ/compression available**

**Use carefully**:
- Light compression (2:1, slow attack/release) can "glue" mix
- Master EQ to compensate for room acoustics
- But easy to overdo - less is more

### Stereo Field Management

**Panning strategy**:
- Center: Vocals, kick, snare, bass (core elements)
- Slight off-center: Guitars (L/R), keys (L/R)
- Wider: Pads, ambient elements

**Don't hard pan** (full L or R) - sounds disconnected in live context

**Mono compatibility**: Check mix in mono occasionally (sounds same everywhere)

### Subtractive Mixing

**Philosophy**: Turn things down rather than up

**Why**:
- Prevents mix from getting too loud
- Maintains headroom
- Cleaner sound
- Less listener fatigue

**Practice**:
- Start with everything down
- Bring up what's needed
- If something's loud enough, stop there

### Reference Mixing

**Use professional worship recordings as reference**:
- How loud are vocals vs band?
- How much bass?
- How bright?
- How much reverb?

**Try to match those balances in your live mix**

### Dynamic Range Management

**Loud = Compressed**
**Dynamic = Wide range**

**Church context**:
- Need enough dynamic range to feel musical
- But enough compression to maintain consistency
- Balance between life and control

**Typical approach**:
- Vocals: Moderate compression (4:1)
- Instruments: Light to moderate compression
- Master: None or very light

---

## System Design and Optimization

### Speaker Coverage

**Goal**: Even coverage throughout congregation

**Challenges**:
- Front rows too loud
- Back rows too quiet
- Dead spots

**Solutions**:
- Proper speaker placement and aiming
- Consider speaker height and angle
- May need multiple speakers (delayed, advanced topic)

### System Gain Structure

**Not just channel gain structure - entire system**:

1. **Microphone output**: Weak signal (millivolts)
2. **Mixer preamp**: Boost to line level (volts)
3. **Mixer processing**: EQ, compression, etc.
4. **Mixer output**: Line level signal
5. **Powered speaker input**: Boost to speaker level
6. **Speaker output**: Moving air

**Each stage needs proper level**:
- Too low anywhere = noise
- Too high anywhere = distortion
- Just right = clean and powerful

### Feedback Management Beyond Basics

**Advanced techniques**:

1. **Frequency shifting**: Slightly shift pitch (some systems have this)
2. **Notch filtering**: Automated feedback detection and suppression
3. **Speaker placement**: Away from mics
4. **Mic selection**: Use cardioid patterns (reject rear sound)
5. **Proper gain structure**: Single most important factor

### Room Treatment (Advanced)

**If you have input on room design**:
- Absorptive panels on walls reduce reflections
- Diffusers scatter reflections (better than absorption for some uses)
- Carpet or padded chairs absorb sound
- Hard surfaces reflect (can be good or bad)

**In existing rooms**:
- Work with what you have
- EQ to compensate
- Speaker placement for best response

---

## Where to Go Deeper

**Books**:
- "The Mixing Engineer's Handbook" by Bobby Owsinski
- "Sound Reinforcement Handbook" by Yamaha (comprehensive)
- "Live Sound Reinforcement" by Dennis Bohn

**Online resources**:
- Sound on Sound magazine (soundonsound.com)
- YouTube channels: Dave Rat, Mixing Live Sound

**Practice**:
- Most important teacher
- Hands-on experience beats book knowledge
- Experiment, make mistakes, learn

---

**This guide provides the theory. Now go apply it. Understanding "why" makes you a better engineer.**

**Next**: For visual understanding of signal flow, see [SIGNAL_FLOW.md](SIGNAL_FLOW.md).
