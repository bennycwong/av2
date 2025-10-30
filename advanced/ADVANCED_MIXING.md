# Advanced Mixing Techniques

Beyond basic gain, EQ, and compression. For engineers ready to refine their craft.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Mix Bus Processing](#mix-bus-processing)
3. [Parallel Compression](#parallel-compression)
4. [Sidechain Techniques](#sidechain-techniques)
5. [Advanced EQ Strategies](#advanced-eq-strategies)
6. [Multiband Dynamics](#multiband-dynamics)
7. [Stereo Field Management](#stereo-field-management)
8. [Reference Mixing](#reference-mixing)
9. [Dynamic EQ and Context-Aware Processing](#dynamic-eq-and-context-aware-processing)
10. [Mix Automation and Scenes](#mix-automation-and-scenes)
11. [Genre-Specific Approaches](#genre-specific-approaches)
12. [Critical Listening Development](#critical-listening-development)

---

## Prerequisites

**Before reading this guide**:
- Mastered BEGINNERS_GUIDE.md and MACKIE_DL32_GUIDE.md
- 6+ months of consistent mixing experience
- Can create good mixes reliably
- Understand gain structure, EQ, compression fundamentals
- Want to move from "good" to "great"

**This guide assumes**:
- You hear problems in your mix
- You want tools to fix them
- You're ready for nuanced techniques
- You're willing to experiment

---

## Mix Bus Processing

### What is Mix Bus Processing?

**Definition**: Processing applied to the master output (entire mix), not individual channels

**Your Mackie DL32 has**:
- Master EQ (parametric and shelving)
- Master compressor (if available)
- Master limiter (if available)

**Why use it**:
- "Glues" mix together
- Creates cohesive sound
- Compensates for room acoustics
- Adds polish and professionalism

**Why be careful**:
- Affects everything
- Easy to overdo
- Can't undo during service
- Mistakes are magnified

### Mix Bus Compression

**Purpose**: Gently control dynamics across entire mix

**Settings for worship mix**:
- Threshold: -6 to -3 dB
- Ratio: 2:1 to 3:1 (gentle)
- Attack: 30-50 ms (slow, preserves transients)
- Release: Auto or 200-300 ms
- Makeup gain: 0-2 dB

**What it does**:
- Makes loud parts slightly quieter
- Makes quiet parts slightly louder
- Creates sense of cohesion
- Makes mix sound "finished"

**How to set it**:
1. Bypass master compressor
2. Create mix as usual
3. Engage compressor with above settings
4. Adjust threshold until you see 2-3 dB gain reduction on loud parts
5. A/B bypass to hear difference
6. Aim for subtle, not obvious

**Common mistakes**:
- Too much gain reduction (>6 dB)
- Fast attack (kills transients)
- High ratio (sounds squashed)
- Obvious pumping

**Rule**: If you can clearly hear it working, it's too much

### Mix Bus EQ

**Purpose**: Correct for room acoustics, fine-tune overall tone

**Approach**:
1. **Measure first** (see SYSTEM_MEASUREMENT.md)
2. **Cut problems, not boost deficiencies**
3. **Use gentle curves** (wide Q, modest cuts/boosts)

**Common master EQ moves**:

**Low end cleanup**:
- HPF at 30-40 Hz (remove rumble)
- Low shelf cut if room is boomy (80 Hz, -2 to -3 dB)

**Midrange clarity**:
- Cut mud if accumulated (200-300 Hz, -1 to -2 dB, Q = 1.5)
- Boost presence if vocals buried (3-4 kHz, +1 to +2 dB, Q = 1.5)

**High end sheen**:
- High shelf boost for air (10 kHz, +1 to +2 dB)
- Or high shelf cut if too harsh (8 kHz, -1 to -2 dB)

**Golden rule**: No more than ±3 dB on any master EQ band

**When to use master EQ**:
- After individual channel EQ
- To compensate for room acoustics
- For final tonal shaping

**When NOT to use master EQ**:
- To fix problems that should be fixed at channel level
- To make up for poor gain structure
- As a first resort (always fix at the source)

### Mix Bus Limiting

**Purpose**: Prevent clipping, protect speakers, maximize loudness

**If your Mackie DL32 has a limiter**:
- Threshold: -1 to 0 dB
- Release: Fast (10-50 ms)
- This is a safety net, not a creative tool

**It should almost never engage**:
- Only catches peaks
- Gain reduction meter barely moves
- Most of the time showing 0 dB GR

**If it's working constantly, your mix is too loud**

---

## Parallel Compression

### The Concept

**Traditional compression**: Signal goes through compressor, comes out compressed

**Parallel compression**:
- Original uncompressed signal continues
- Copy of signal goes through heavy compression
- Both signals mixed together

**Result**:
- Retains transients and dynamics (from uncompressed signal)
- Adds power and sustain (from compressed signal)
- Best of both worlds

### Implementing on Mackie DL32

**Method 1: Aux Send to Compressor (if you have spare aux and effects)**:
1. Send vocal to Aux 5 (post-fader)
2. Route Aux 5 to internal FX or external compressor
3. Heavy compression: 8:1 ratio, lots of gain reduction
4. Return compressed signal to FX return or spare channel
5. Blend compressed signal with original
6. Adjust FX return fader for desired amount

**Method 2: Duplicate Channel**:
1. Split vocal mic with Y-cable to two channels
2. Channel A: Normal compression (4:1, moderate)
3. Channel B: Heavy compression (8:1, -10 dB GR)
4. Blend both channels
5. More fader control, but uses two channels

**Settings for parallel compression**:
- Main channel: Normal compression or none
- Parallel channel:
  - Threshold: Very low (hitting hard)
  - Ratio: 8:1 to 10:1
  - Attack: Fast (5-10 ms)
  - Release: Medium (100-150 ms)
  - Makeup gain: Bring level up

**Blend amount**:
- Start with parallel channel at -∞
- Slowly bring up until you hear more power and sustain
- Typical: Parallel channel 6-10 dB below main channel
- Subtle is better

**Use cases**:
- Lead vocals (adds power without killing dynamics)
- Drums (adds punch and sustain)
- Bass (consistency without squashing)

### Limitations on Church FOH Systems

**Reality check**:
- You may not have spare auxes for parallel compression
- You may not have spare channels for duplicates
- Monitors may take all your auxes

**Priority**: Get monitors right first, then experiment with parallel compression if you have resources

---

## Sidechain Techniques

### What is Sidechaining?

**Concept**: Compressor listens to one signal but processes another

**Example**:
- Compressor on bass guitar
- Triggered by kick drum
- Every kick hit ducks the bass slightly
- Creates pocket for kick, tighter low end

### De-Essing via Sidechain

**What it is**: Compressor triggered only by specific frequencies

**Purpose**: Control sibilance (harsh "S" sounds) without affecting entire vocal

**If your Mackie DL32 has sidechain EQ on compressor**:
1. Insert compressor on vocal
2. Set compressor sidechain HPF to 4-5 kHz
3. Set compressor to respond only to 5-8 kHz range
4. Threshold: Just catching "S" sounds
5. Ratio: 4:1 to 6:1
6. Fast attack, fast release

**Result**: When singer says "S", compressor reduces level. Rest of vocal unaffected.

**If your mixer doesn't have sidechain EQ**:
- Use narrow EQ cut at sibilant frequency (6-8 kHz, Q = 4, -2 to -4 dB)
- Or manually ride vocal fader on harsh "S" sounds

### Ducking for Clarity

**Common use**: Duck music slightly when pastor speaks

**Method**:
1. Pastor mic triggers compressor on music group
2. When pastor talks, music ducks by -3 dB
3. Creates space for speech intelligibility

**Implementation on Mackie DL32**:
- May not be feasible without external processor
- Alternative: Create separate scenes for music vs speech
- Manually lower music by -3 dB when transitioning to sermon

---

## Advanced EQ Strategies

### Surgical vs Musical EQ

**Surgical EQ**:
- Narrow Q (Q = 6-12)
- Removing specific problems
- Feedback notches
- Resonances
- Harsh frequencies

**Musical EQ**:
- Wide Q (Q = 0.5-2)
- Tonal shaping
- Warmth, presence, air
- Broad frequency adjustments

**When to use which**:
- Start surgical (fix problems)
- Finish musical (shape tone)

### Dynamic EQ Concepts

**What it is**: EQ that only engages when signal crosses threshold

**Example**: Cut 200 Hz on vocal only when singer gets loud

**If your mixer doesn't have dynamic EQ**:
- Use multiband compressor (if available)
- Or manually adjust EQ during loud sections

### Mid/Side EQ

**Concept**:
- Mid = center of stereo field
- Side = edges of stereo field
- Process them separately

**Purpose**:
- Widen stereo image
- Or mono important elements (bass, vocals)
- Advanced technique

**Likely not on Mackie DL32**: Most FOH mixers don't have M/S processing

**Alternative**: Use panning creatively
- Center: Vocals, kick, snare, bass
- Slight off-center: Guitars (L/R), keys (L/R)
- Wider: Pads, effects

### EQ Matching

**Concept**: Match the EQ of a reference mix

**Process**:
1. Load professional worship recording
2. Listen critically to tonal balance
3. How much bass vs vocals vs highs?
4. Try to match that balance in your live mix

**Tools**:
- Your ears
- Spectrum analyzer (if available)
- Reference tracks on phone or laptop

**Goal**: Not to sound identical, but to use as calibration

---

## Multiband Dynamics

### What is Multiband Compression?

**Concept**: Split signal into frequency bands, compress each independently

**Example**:
- Low band (20-250 Hz): Heavy compression for tight bass
- Mid band (250 Hz-4 kHz): Moderate compression for vocals
- High band (4-20 kHz): Light compression for air

**Why it's powerful**:
- Bass doesn't trigger compression on vocals
- Vocals don't affect bass compression
- Independent control

**If your Mackie DL32 has multiband compression**:
- Use on master bus sparingly
- Or on specific problem channels (bass, vocals)

**Settings for master bus multiband** (if available):
- Low: Ratio 3:1, threshold catching peaks
- Mid: Ratio 2:1, very gentle
- High: Ratio 2:1, barely touching

**Common mistake**: Over-compressing each band, sounds unnatural

### Multiband Expansion (De-Noise)

**Concept**: Opposite of compression, expands quiet signals to silence

**Purpose**: Reduce noise between vocal phrases, drum hits, etc.

**If available**:
- Set threshold just above noise floor
- Ratio: 2:1 to 4:1
- Attack: Fast
- Release: Medium

**Result**: When channel is quiet (below threshold), level drops further, reducing noise

---

## Stereo Field Management

### Panning for Clarity

**Frequency masking review**: Sounds in same frequency range compete for space

**Solution**: Pan competing instruments to different sides

**Example stereo image for worship band**:
```
       LEFT                CENTER              RIGHT

   Acoustic Guitar 1    Lead Vocal         Acoustic Guitar 2
   (9 o'clock)          (12 o'clock)       (3 o'clock)

   Keys Left            Kick Drum          Keys Right
   (10 o'clock)         (12 o'clock)       (2 o'clock)

   Overhead Left        Snare Drum         Overhead Right
   (8 o'clock)          (12 o'clock)       (4 o'clock)

                        Bass Guitar
                        (12 o'clock)

   Pad Left             BG Vocal 1         Pad Right
   (9 o'clock)          (11 o'clock)       (3 o'clock)

                        BG Vocal 2
                        (1 o'clock)
```

**Key principles**:
- **Center**: Most important elements (lead vocal, kick, snare, bass)
- **Slight off-center**: Supporting elements (guitars, keys, BG vocals)
- **Wider**: Atmospheric elements (pads, reverb returns, overheads)
- **Balance L/R**: Similar frequency content on both sides

**Don't hard pan**: Full left or full right sounds disconnected in live context

### Mono Compatibility

**The problem**: Some listeners hear only one speaker, or room acoustics sum to mono

**Test**:
1. Sum your mix to mono
2. Does it still sound good?
3. Do any elements disappear?

**How to ensure mono compatibility**:
- Keep important elements centered
- Don't rely on wide panning for balance
- Use panning for clarity, not level

### Stereo Width Techniques

**Narrow stereo image**:
- Pan less aggressively (instruments closer to center)
- More focused, punch, power
- Better for smaller rooms

**Wide stereo image**:
- Pan more aggressively (instruments further out)
- More spacious, enveloping
- Better for larger rooms

**For church context**: Moderate panning usually best (9 o'clock to 3 o'clock range)

---

## Reference Mixing

### Why Use References?

**The problem**: Your ears adapt to your mix, you lose perspective

**The solution**: Compare your mix to professional recordings

**What references provide**:
- Calibration for tonal balance
- Benchmark for loudness
- Goal for clarity and separation
- Reality check

### Choosing Reference Tracks

**Criteria**:
- Same genre (worship/contemporary Christian)
- Same instrumentation (band + vocals)
- Similar energy level
- Professional recording/mix

**Recommended artists for church worship**:
- Elevation Worship
- Bethel Music
- Hillsong United
- Maverick City Music
- Phil Wickham
- Chris Tomlin

**Get familiar with 2-3 reference tracks**, know them intimately

### How to Use References

**Before service** (at home):
1. Listen to reference track on good headphones
2. Note tonal balance:
   - How loud are vocals vs instruments?
   - How much bass?
   - How bright is it?
   - How much reverb?
3. Listen to your recording from last week
4. Compare

**During soundcheck**:
1. Create your mix
2. Play reference track through system briefly
3. A/B compare (switch back and forth)
4. Adjust your mix to closer match

**What to match**:
- **Vocal level**: Usually loudest element
- **Bass level**: Clear but not overwhelming
- **Overall brightness**: Not too dull, not too harsh
- **Space/reverb**: Appropriate amount

**What NOT to match**:
- Don't expect identical sound (live vs studio)
- Don't copy exactly (serve your service, not the reference)
- Don't obsess (use as guide, not law)

### Critical Listening Checklist

**Use this to evaluate your mix**:

**Vocal intelligibility**:
- Can you understand every word?
- Vocals clearly on top?

**Frequency balance**:
- Too muddy (too much 200-400 Hz)?
- Too thin (not enough 80-200 Hz)?
- Too harsh (too much 2-4 kHz)?
- Too dull (not enough 4-8 kHz)?

**Instrument separation**:
- Can you hear each instrument distinctly?
- Or are things mushed together?

**Dynamics**:
- Does mix breathe and move?
- Or is it flat and lifeless?
- Or too wild and inconsistent?

**Space**:
- Right amount of reverb?
- Sounds natural or too dry/too wet?

**Loudness**:
- Loud enough for congregation to engage?
- Not so loud it's uncomfortable?

**Compare to reference**: How close are you?

---

## Dynamic EQ and Context-Aware Processing

### What is Dynamic EQ?

**Static EQ**: Always cuts/boosts same amount

**Dynamic EQ**: Amount of cut/boost changes based on signal level

**Example**: Cut 3 kHz on vocal only when singer gets loud and harsh

**If your mixer doesn't have dynamic EQ**: Use multiband compressor or manual fader rides

### Context-Aware Mixing

**The principle**: Your mix should change based on the song

**Example**:
- Slow ballad: More reverb, intimate vocal level, less aggressive
- High-energy anthem: Less reverb, powerful vocal, driving rhythm

**Implementation**:
- Create scene for different song types
- Adjust reverb, compression, levels per song
- Don't use exact same settings for everything

**Practical approach**:
- Scene 1: "Ballad" (intimate, more reverb, softer)
- Scene 2: "Anthem" (powerful, less reverb, louder)
- Scene 3: "Moderate" (in-between)

---

## Mix Automation and Scenes

### Using Scenes Effectively

**What scenes are**: Snapshots of all your settings

**Beyond basic use**:
- Not just for different bands
- Use for different song styles
- Use for different parts of service

**Scene strategy**:
1. **Base scene**: Your default, starting point
2. **Ballad scene**: More reverb, intimate levels
3. **Anthem scene**: Powerful, driving
4. **Sermon scene**: Music down, speech prioritized

**During service**:
- Recall appropriate scene for each song
- Make adjustments as needed
- Save updates for next time

### Snapshot Mixing

**Concept**: Save specific parameter changes per song section

**Example**:
- Verse: Normal vocal level
- Chorus: Vocal +2 dB
- Bridge: Vocal +3 dB, more reverb

**If your Mackie DL32 supports snapshots**:
- Program changes ahead of time
- Recall during song

**If not**:
- Manual adjustments
- Note what changes you typically make
- Prepare mentally for those adjustments

---

## Genre-Specific Approaches

### Contemporary Worship

**Characteristics**:
- Vocals prominent (loudest element)
- Driving rhythm (drums and bass)
- Atmospheric pads and keys
- Moderate to heavy reverb on vocals

**Mix priorities**:
1. Lead vocal intelligibility
2. Kick and bass foundation
3. Energy from guitars/keys
4. Supportive background vocals
5. Space from pads and reverb

**Typical frequency allocation**:
- Bass and kick: 40-100 Hz
- Low mids: 100-300 Hz (careful, can get muddy)
- Mids: 300 Hz-2 kHz (clarity, body)
- Upper mids: 2-6 kHz (presence, intelligibility)
- Highs: 6-12 kHz (air, sparkle)

### Hymns / Traditional

**Characteristics**:
- Organ or piano focus
- Vocals less prominent
- Congregation singing important
- Less reverb, more natural

**Mix priorities**:
1. Organ/piano clarity
2. Congregation audible
3. Choir balance
4. Natural room sound

### Gospel / Soulful Worship

**Characteristics**:
- Very prominent, powerful vocals
- Heavy rhythm section
- Hammond organ often present
- Call-and-response style

**Mix priorities**:
1. Vocal power and presence
2. Heavy bass and drums
3. Organ punch
4. Energy and dynamics

---

## Critical Listening Development

### Building Your Ears

**The most important skill**: Hearing what needs to change

**Daily practice** (15-30 minutes):
1. Listen to reference mixes on good headphones
2. Focus on one element (e.g., just the vocal)
3. Describe what you hear (bright, warm, compressed, etc.)
4. Switch to another element (e.g., bass)
5. Notice relationships between elements

**Frequency training**:
- Use tone generator or EQ sweep
- Learn what each frequency sounds like
- Practice identifying frequencies by ear

**Apps for ear training**:
- SoundGym (web-based, freemium)
- Quiztones (iOS, paid)
- TrainYourEars (PC/Mac, paid)

### Listening Environments

**Multiple perspectives**:
1. **At the mixer**: Your primary position
2. **Front of house**: How's the front row experience?
3. **Back of room**: How's coverage back there?
4. **Sides**: Is stereo image working?
5. **Outside room**: Leakage check

**During service**:
- Walk around briefly during songs
- Note inconsistencies
- Adjust for best average coverage

### Recording and Self-Critique

**Record every service**:
- Stereo mix off mixer outputs
- Simple recorder or phone app
- Listen back critically

**Self-critique checklist**:
- Vocal level consistent?
- Frequency balance good?
- Mix changes smooth?
- Moments of feedback?
- Anything distracting?

**Track progress**:
- Compare recordings week-to-week
- Hear your improvement
- Identify persistent problems

---

## Summary

**Key advanced techniques**:
1. Mix bus processing for cohesion
2. Parallel compression for power without sacrificing dynamics
3. Reference mixing for calibration
4. Context-aware mixing (different songs, different approaches)
5. Stereo field management for clarity
6. Critical listening development (never stops)

**Philosophy**:
- Serve the song, not your ego
- Subtle is often better than obvious
- Know when to do less
- Keep learning

**The goal**: Move from competent to excellent. From good mixes to great worship experiences.

---

**Next**: [STREAMING_RECORDING.md](STREAMING_RECORDING.md) for capturing and broadcasting your mix.
