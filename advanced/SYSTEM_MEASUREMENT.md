# System Measurement and Optimization

Advanced techniques for measuring and optimizing your FOH sound system. For engineers who want to go beyond basic mixing.

## Table of Contents

1. [Why Measure Your System](#why-measure-your-system)
2. [Tools and Software](#tools-and-software)
3. [Acoustic Measurement Basics](#acoustic-measurement-basics)
4. [Room EQ Wizard (REW) Tutorial](#room-eq-wizard-rew-tutorial)
5. [System Tuning Process](#system-tuning-process)
6. [Speaker Alignment and Time Delay](#speaker-alignment-and-time-delay)
7. [Frequency Response Optimization](#frequency-response-optimization)
8. [Feedback Analyzer](#feedback-analyzer)
9. [Interpreting Measurements](#interpreting-measurements)
10. [Practical Application for Church Context](#practical-application-for-church-context)

---

## Why Measure Your System

### Beyond "Sounds Good to Me"

**The problem with subjective mixing**:
- Your ears adapt to room problems
- You assume issues are "just the room"
- You EQ channels to compensate for system problems
- Results are inconsistent

**What measurement reveals**:
- Actual frequency response in the room
- Speaker coverage problems
- Delay and phase issues
- Feedback frequencies before they happen
- Room resonances and modes

**The goal**: Optimize the system first, then mix

---

## Tools and Software

### Free Tools (Recommended Starting Point)

#### Room EQ Wizard (REW)
**Cost**: Free
**Platform**: Windows, Mac, Linux
**Download**: https://www.roomeqwizard.com/

**What it does**:
- Measures frequency response
- Analyzes room acoustics
- Identifies feedback frequencies
- Generates correction filters
- SPL metering

**What you need**:
- Laptop (Mac or Windows)
- USB audio interface (your Mackie DL32 can work)
- Measurement microphone (see below)
- Generator and analyzer software

#### Measurement Microphones

**Budget option** ($75-150):
- **Dayton Audio UMM-6** ($75)
  - USB measurement mic
  - Factory calibrated
  - Works with REW directly
  - Good accuracy for church context

- **MiniDSP UMIK-1** ($100)
  - USB measurement mic
  - Calibration file included
  - Better accuracy than Dayton
  - Industry standard for home users

**Pro option** ($350-500):
- **Earthworks M30** ($350)
  - Extremely flat response
  - Industry standard for professional use
  - Requires audio interface
  - Better for critical applications

**For church context**: Dayton UMM-6 or MiniDSP UMIK-1 are sufficient

### Professional Tools (Optional)

#### Smaart v8
**Cost**: $749 (perpetual license)
**Platform**: Windows, Mac

**What it offers over REW**:
- Real-time analysis during service
- Dual-channel FFT (compare reference to mic)
- Transfer function measurement
- Industry standard for professionals

**Worth it if**:
- You're serious about system optimization
- You work professionally in audio
- You have budget for professional tools

**Not necessary if**:
- REW does everything you need for free
- Church budget is limited
- You're still learning basics

---

## Acoustic Measurement Basics

### What We're Measuring

#### Frequency Response
**Definition**: How loud each frequency is at the measurement position

**What good response looks like**:
- Relatively flat (±3 dB) from 100 Hz to 10 kHz
- Smooth rolloff below 100 Hz and above 10 kHz
- No major peaks or dips

**What problems look like**:
- Large peaks (resonances, room modes)
- Deep notches (cancellation, reflections)
- Excessive bass or treble
- Ragged, inconsistent response

#### Phase Response
**Definition**: Time alignment of different frequencies

**Why it matters**:
- Affects clarity and intelligibility
- Can indicate speaker alignment issues
- Reveals reflections and comb filtering

**What good phase looks like**:
- Smooth, linear phase (frequencies arrive together)
- No wild swings

**What problems look like**:
- Phase wrapping and jumps (misaligned speakers)
- Comb filtering (reflections)

#### Impulse Response
**Definition**: How the room responds to a sudden sound

**What it reveals**:
- Early reflections (first 50ms)
- Reverberation time (RT60)
- Room decay characteristics

**Why it matters**:
- Shows room acoustics
- Identifies reflection problems
- Helps understand intelligibility issues

---

## Room EQ Wizard (REW) Tutorial

### Setup

#### 1. Download and Install REW
- Visit https://www.roomeqwizard.com/
- Download for your platform
- Install (no special configuration needed)

#### 2. Connect Measurement Mic
**If using USB mic (Dayton UMM-6 or UMIK-1)**:
- Plug into USB port
- REW should detect automatically
- Load calibration file if provided

**If using pro mic (Earthworks M30)**:
- Connect to audio interface
- Connect interface to computer
- Set interface as input device in REW

#### 3. Connect to Sound System
**Output from computer to mixer**:
- Connect laptop output (headphone jack or audio interface) to mixer input channel
- Or use the Mackie DL32 as your audio interface via USB

#### 4. REW Preferences
**File > Preferences**:

**Soundcard Tab**:
- Output: Your audio interface or Mackie DL32
- Input: Measurement microphone
- Sample Rate: 48 kHz
- Buffer Size: 8192 samples

**Calibration Tab**:
- Load mic calibration file if you have one
- Check "Use acoustic reference"

**SPL Tab**:
- Calibrate SPL meter if you have reference mic

### First Measurement

#### Step 1: Position Measurement Mic
**Where to measure**:
- **Primary position**: Center of congregation, typical listening height (seated)
- **Multiple positions**: Take measurements across the room to see consistency

**Mic positioning**:
- Pointing straight up (0° incidence)
- On mic stand at head height when seated
- Away from walls (at least 3 feet)

#### Step 2: Set Levels
**In REW**:
- Click "Check Levels" button
- Adjust output level on computer
- Adjust input level on measurement mic (or interface)
- Goal: Peak around -12 to -6 dB

**On the mixer**:
- Set measurement channel gain properly
- Fader at 0 dB
- Route to main outputs
- Master fader at your typical performance level

#### Step 3: Run Measurement
**Generate > Measure**:
- Measurement type: "Measurement"
- Start frequency: 20 Hz
- End frequency: 20 kHz
- Length: 256k (good balance of speed and accuracy)
- Click "Start" button

**What happens**:
- REW plays sine sweep through your speakers
- Measurement mic captures the response
- REW analyzes and displays results

**During measurement**:
- Stay quiet (no talking)
- Don't move
- Let it complete (takes 10-15 seconds)

#### Step 4: Analyze Results
**Frequency Response Graph**:
- X-axis: Frequency (Hz)
- Y-axis: Level (dB SPL)
- Trace shows how loud each frequency is

**What to look for**:
- Overall shape (flat, bassy, bright?)
- Peaks (resonances)
- Dips (cancellations)
- Low frequency rolloff
- High frequency rolloff

---

## System Tuning Process

### The Systematic Approach

#### Phase 1: Measurement
**Multiple measurement positions**:
1. Center of congregation
2. Front row center
3. Back row center
4. Left side mid-room
5. Right side mid-room
6. Front corners (optional)

**Why multiple positions**:
- Reveals consistency across room
- Shows coverage problems
- Identifies where EQ helps vs hurts

**Take all measurements**, then analyze

#### Phase 2: Analysis
**Look for patterns**:
- **Consistent peaks/dips across all positions**: Room acoustics, fix with system EQ
- **Inconsistent peaks/dips**: Speaker positioning, reflection issues, may not be fixable with EQ
- **Coverage problems**: Some positions much quieter, need speaker adjustment

**Identify priorities**:
1. Major peaks (>6 dB above average)
2. Consistent dips (if they appear everywhere)
3. Overall tonal balance

#### Phase 3: EQ Application
**Use Master EQ on Mackie DL32**:
- Not channel EQ
- This adjusts the entire system

**Approach**:
- **Cut peaks, don't boost dips**
- Use parametric EQ bands
- Q = 2-4 (narrow enough to target, wide enough to be musical)
- Start with largest problems

**Example corrections**:
- Peak at 125 Hz (+8 dB): Cut 125 Hz by -6 dB, Q = 3
- Peak at 3 kHz (+5 dB): Cut 3 kHz by -4 dB, Q = 2.5
- Overall too bright: Shelving cut above 8 kHz by -2 dB

#### Phase 4: Verification
**Re-measure after EQ**:
- Same positions as before
- Compare before/after
- Verify improvements

**What success looks like**:
- Major peaks reduced
- Smoother response
- More consistent across room
- Better overall balance

**What to avoid**:
- Chasing perfection (diminishing returns)
- Boosting dips (adds gain before feedback)
- Excessive EQ (more than 5-6 bands)

---

## Speaker Alignment and Time Delay

### Why Speaker Alignment Matters

**The problem**:
- Multiple speakers in room
- Sound arrives at different times
- Creates comb filtering (peaks and dips)
- Reduces clarity

**Common scenarios**:
- Main L/R speakers
- Front fills
- Delay speakers (if you have them)

**The solution**: Time delay alignment

### Measuring Speaker Delay

**In REW**:
- Measure impulse response
- Look at arrival time of first peak
- Compare between speakers

**What you're looking for**:
- How much earlier does one speaker arrive than another?
- That's the delay you need to add to the earlier speaker

### Applying Delay (If Your Mackie DL32 Supports It)

**Check your mixer**:
- Some digital mixers have output delay
- Mackie DL32 may or may not have this feature
- Check manual

**If available**:
- Add delay to earlier-arriving speaker
- Match arrival times
- Re-measure to verify

**If not available**:
- This is an advanced feature
- May require external processor
- Probably not necessary for basic church setup

---

## Frequency Response Optimization

### Understanding Your Target Curve

**"Flat" isn't always best**:
- Flat response on-axis (at mic)
- May sound bright in real room
- Personal preference matters

**Common target curves**:
- **Harman curve**: Slight bass lift, gentle HF rolloff
- **House curve**: Custom curve based on genre and preference
- **B&K curve**: Slight rolloff above 2 kHz

**For church worship**:
- Slight bass lift below 80 Hz (+2 to +3 dB)
- Flat from 80 Hz to 2 kHz
- Gentle rolloff above 2 kHz (-1 dB per octave)
- Steeper rolloff above 10 kHz

### Using REW's EQ Function

**After measurement**:
1. **EQ > EQ Filters**
2. **Auto EQ > Generic**
3. Set target curve
4. Set max boost/cut limits
5. Set number of filters available
6. Click "Match Range to Target"

**REW generates suggested EQ settings**:
- Frequency
- Gain
- Q

**Copy these to your Mackie DL32 master EQ**

### Manual EQ Approach

**If you prefer manual control**:
1. Identify major peaks (>6 dB)
2. Use parametric EQ to cut
3. Frequency = peak center
4. Gain = -(peak height / 1.5)
5. Q = 2-4

**Iterate**:
- Apply EQ
- Re-measure
- Adjust if needed

---

## Feedback Analyzer

### Using REW to Find Feedback Frequencies

**Before it happens**:
1. Set up system as for service
2. Increase gain slowly until feedback starts
3. REW's RTA (Real-Time Analyzer) shows which frequency
4. Note that frequency
5. Lower gain, notch that frequency with EQ
6. Repeat until system is "rung out"

### Real-Time Analyzer (RTA) in REW

**Measure > RTA**:
- Shows live frequency response
- Updates in real-time
- Useful for seeing feedback build up

**During ring-out**:
- Watch for peaks building
- Note exact frequency
- Apply narrow cut

### Creating Feedback Notch Filters

**On Mackie DL32**:
- Use parametric EQ on master output
- Narrow Q (Q = 8-12)
- Cut by -6 to -9 dB
- At exact feedback frequency

**Example**:
- Feedback at 512 Hz
- Master EQ band: 512 Hz, -6 dB, Q = 10
- This notches out that specific frequency
- Barely audible in music, kills feedback

---

## Interpreting Measurements

### What Different Graphs Tell You

#### SPL vs Frequency (Frequency Response)
**Reading the graph**:
- Peaks = too much energy at that frequency
- Dips = not enough energy
- Flat = even response

**Problem signatures**:
- **Room modes**: Large peaks below 200 Hz (e.g., 80 Hz, 160 Hz)
- **Reflections**: Ragged response, lots of small peaks/dips
- **Speaker issues**: Major peaks in midrange (resonances)

#### Phase vs Frequency
**Reading the graph**:
- Smooth = good
- Jumps and wraps = problems

**Problem signatures**:
- **Comb filtering**: Phase wrapping, corresponding frequency response dips
- **Polarity issues**: 180° phase shift across all frequencies
- **Misaligned speakers**: Phase changes at specific frequencies

#### Waterfall Plot (Decay Over Time)
**What it shows**: How long each frequency takes to decay

**Reading the graph**:
- X-axis: Frequency
- Y-axis: Time
- Z-axis (color): Level

**Problem signatures**:
- **Long decay times**: Resonant frequencies ring out
- **Short decay times**: Well-damped, good for intelligibility

---

## Practical Application for Church Context

### Realistic Approach for Volunteers

**You don't need to measure every week**:
- Measure once when system is installed
- Apply correction EQ to master output
- Save that as your baseline scene
- Re-measure if you change speakers or room

**What's worth the effort**:
- Initial system optimization (one-time)
- Ring-out for feedback prevention (one-time or when changes occur)
- Periodic checks if sound seems to have changed

**What's probably overkill**:
- Measuring during soundcheck
- Real-time analysis during service
- Obsessing over ±1 dB differences

### Step-by-Step First-Time Measurement

**Preparation** (30 min):
- Download and install REW
- Purchase/borrow measurement mic
- Set up laptop and connections

**Measurement Day** (2 hours):
- Set up measurement rig
- Take measurements at 5-7 positions
- Analyze results
- Apply EQ corrections
- Re-measure to verify
- Save corrected system EQ as default scene

**Ongoing** (10 min quarterly):
- Quick spot-check measurement
- Verify system hasn't changed
- Adjust if needed

### When to Get Professional Help

**Consider hiring a pro if**:
- Your room has serious acoustic problems
- You need speaker repositioning or replacement
- Your measurements show problems you can't fix with EQ
- You want to add delay speakers or distributed system
- Budget allows for professional tuning

**What a pro brings**:
- Experience interpreting measurements
- Professional measurement tools (Smaart)
- Acoustic treatment recommendations
- Speaker placement optimization
- Time delay alignment expertise

---

## Learning Resources

### REW Tutorials
- Official REW guide: https://www.roomeqwizard.com/help/help_en-GB/html/
- Home Theater Shack forums: https://www.hometheatershack.com/
- YouTube: Search "REW tutorial"

### Books
- "Sound System Engineering" by Don and Carolyn Davis
- "Live Sound Reinforcement" by Dennis Bohn
- "Audio Measurement Handbook" by Bob Metzler

### Online Courses
- Rational Acoustics "SIA-Smaart" courses (professional level)
- YouTube channels: Audioholics, Home Theater Gurus

---

## Summary

**Key takeaways**:
1. Measurement reveals problems your ears can't identify
2. Fix the system first, then mix
3. REW is free and powerful enough for church context
4. Cut peaks, don't boost dips
5. Multiple measurement positions show consistency
6. One-time optimization, not weekly tweaking
7. Know when to call a professional

**The goal**: Create the best possible starting point for your mix. Once the system is optimized, your channel EQ and mixing decisions become more effective and predictable.

**Remember**: Perfect is the enemy of good. Get your system reasonably optimized, then focus on your mixing skills.

---

**Next**: [ADVANCED_MIXING.md](ADVANCED_MIXING.md) for advanced mixing techniques beyond basics.
