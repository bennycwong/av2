# Troubleshooting Guide

Common problems and how to fix them fast. Keep this handy during services.

## Table of Contents

1. [Diagnostic Framework](#diagnostic-framework)
2. [No Sound Issues](#no-sound-issues)
3. [Feedback Problems](#feedback-problems)
4. [Sound Quality Issues](#sound-quality-issues)
5. [Mixer/iPad Issues](#mixeripad-issues)
6. [Individual Channel Problems](#individual-channel-problems)
7. [Monitor Issues](#monitor-issues)
8. [Hum, Buzz, and Noise](#hum-buzz-and-noise)
9. [Effects Problems](#effects-problems)
10. [Emergency Workarounds](#emergency-workarounds)

---

## Diagnostic Framework

**When something goes wrong, follow this process**:

### Step 1: Identify the Problem Precisely

**Ask**:
- What exactly is wrong? (Be specific)
- When did it start?
- Did anything change?
- Which channel(s) affected?
- Is it constant or intermittent?

### Step 2: Isolate the Source

**Method**: Process of elimination
- Is it all channels or one?
- Is it main PA, monitors, or both?
- Does it happen at a specific gain/volume level?

### Step 3: Test Your Hypothesis

**Try one change at a time**:
- Make a single adjustment
- Test if it fixed the problem
- If not, undo and try next solution

### Step 4: Implement the Fix

Once you know the cause:
- Fix it properly
- Document what worked
- Check it doesn't cause other problems

---

## No Sound Issues

### Problem: No Sound from Entire System

**Symptoms**: Nothing coming from main PA speakers

**Check in this order**:

1. **Master fader**
   - Is it at -∞? → Bring it to 0 dB
   - Still nothing? Continue...

2. **Channel faders**
   - Are all at -∞? → Bring up at least one channel you know is connected
   - Still nothing? Continue...

3. **Speaker power**
   - Walk to speakers
   - Are power LEDs lit?
   - No? → Turn on speakers
   - Yes? Continue...

4. **Speaker connections**
   - Check XLR cables from mixer Main L/R outputs to speakers
   - Reseat both ends (unplug, plug back in firmly)
   - Check cables aren't damaged
   - Try different cables

5. **Mixer output routing**
   - Master Fader app → Routing
   - Verify Main L/R outputs are routed correctly
   - (Usually shouldn't change, but check)

6. **Speaker input gain**
   - Check speaker back panel
   - Input gain knob at zero? → Turn to 12 o'clock
   - Input selector on correct input (XLR/balanced)

7. **Test with known-good source**
   - Plug phone/laptop directly into speaker
   - If speaker works: Problem is mixer or cables
   - If speaker doesn't work: Problem is speaker

**Quick fix for service**:
- If one speaker works, use just that speaker
- Fix other speaker after service

### Problem: No Sound from Specific Channel

**Symptoms**: One mic/instrument not producing sound

**Check in this order**:

1. **Fader position**
   - Is fader at -∞? → Bring to 0 dB
   - Still nothing? Continue...

2. **Mute button**
   - Is channel muted? → Unmute it
   - Check global mute isn't on
   - Still nothing? Continue...

3. **Input gain**
   - Is gain at minimum? → Turn to 12 o'clock
   - Watch meter - is it showing signal?
   - No signal on meter? Continue...

4. **Cable connection**
   - Check XLR at mixer end (firmly seated?)
   - Check XLR at mic/stage end (firmly seated?)
   - Wiggle cable - does sound cut in/out?
   - If yes: Bad cable

5. **Swap cable**
   - Use known-good cable from another channel
   - Sound works now? → Original cable is bad
   - Still doesn't work? Continue...

6. **Swap microphone**
   - Use known-good mic
   - Works now? → Original mic is bad
   - Still doesn't work? Continue...

7. **Swap mixer channel**
   - Plug mic into different input on mixer
   - Adjust scene/routing to use new channel
   - Works now? → Original mixer channel is bad (rare)

**During service quick fix**:
- Swap to different channel immediately
- Note problem for later investigation
- Have backup mics available

### Problem: Intermittent Dropouts

**Symptoms**: Sound cuts in and out randomly

**Causes and fixes**:

1. **Bad cable**
   - Most common cause
   - Swap cable immediately
   - Test old cable later (wiggle test)

2. **Loose connection**
   - Reseat both ends of cable
   - Check mic clip isn't pulling cable
   - Tape cable to stand for strain relief

3. **Wireless system issues** (if applicable)
   - Check battery level
   - Check RF interference
   - Check antenna positioning

4. **Mixer channel cutting out**
   - Check gate isn't set too high (closing during quiet moments)
   - Disable gate temporarily to test

---

## Feedback Problems

Feedback is your most common enemy. Learn to deal with it fast.

### Understanding Feedback

**What's happening**:
```
Mic picks up speaker sound → Mixer amplifies → Speaker outputs louder → Mic picks up louder → LOOP = SQUEAL
```

**Three types**:
1. **Low howl** (100-500 Hz) - Deep rumble that builds
2. **Mid squeal** (1k-4k Hz) - High-pitched squeal (most common)
3. **High ring** (4k-8k Hz) - Very high-pitched ring

### Immediate Response to Feedback

**The second you hear feedback building**:

1. **Instantly pull down the fader** of the offending channel
   - Don't hesitate
   - Drop it 6-10 dB immediately
   - Stops feedback loop

2. **Identify which channel** is feeding back
   - Usually vocals or acoustic instruments
   - Sometimes multiple channels

3. **Reduce input gain** on that channel by 2-3 dB
   - This is usually the real problem

4. **Slowly bring fader back up**
   - Gradually increase
   - Stop just before feedback starts again

5. **Fix the root cause** (see below)

### Root Causes and Permanent Fixes

#### Cause 1: Input Gain Too High

**How to tell**: Feedback starts even with fader at moderate level

**Fix**:
- Reduce input gain by 2-3 dB
- Re-check levels
- Should have more headroom before feedback

#### Cause 2: Mic Pointed at Speaker

**How to tell**: Feedback when musician moves to certain position

**Fix**:
- Point mic away from speakers
- Aim speakers away from mics
- Move musician if possible
- Use cardioid pattern mics (reject rear sound)

#### Cause 3: Specific Frequency Resonance

**How to tell**: Feedback at consistent pitch every time

**Fix - Ring Out Method**:

1. **Bring channel up** until feedback just starts
2. **Listen to pitch** of feedback (low, mid, high?)
3. **Open EQ** for that channel
4. **Identify frequency**:
   - Low rumble: 100-300 Hz
   - Mid squeal: 1k-4k Hz (most common)
   - High ring: 4k-8k Hz
5. **Cut that frequency**:
   - Narrow Q (affects small range)
   - Cut -3 to -6 dB
6. **Bring fader up again** slightly
7. **Repeat** if feedback occurs at different frequency
8. **Usually 2-3 cuts** solves it

**Example**:
- Feedback starts
- Sounds like 2 kHz squeal
- Open vocal EQ
- Cut 2 kHz by -4 dB, Q = 4.0 (narrow)
- Feedback stops
- Can now run channel 3-6 dB louder before feedback

#### Cause 4: Room Acoustics

**How to tell**: Feedback in certain parts of room or at certain volumes

**Fix**:
- Move speakers (if possible)
- Aim speakers differently
- Less volume from stage amps (if competing)
- Accept you can't run as loud in that room

#### Cause 5: Too Much Low-End Boost

**How to tell**: Low-frequency rumble feedback

**Fix**:
- Engage high-pass filter (80-100 Hz)
- Reduce low-frequency boost in EQ
- Check floor/stage rumble isn't being amplified

### Monitor Feedback

**Even more common than main PA feedback**

**Why**: Monitors closer to mics, pointed at mics

**Prevention**:
1. **Position monitors** in front of musician, angled up at ears
2. **Point mics away** from monitors
3. **Use lower monitor volume** (musicians should be close to monitor)
4. **Ring out monitors** separately from main PA

**Quick fix during service**:
- Reduce monitor send for offending channel
- Ask musician if they can deal with less of that source in monitor
- Fix properly after service

### Pro Tips for Feedback Prevention

**Before it starts**:
- Don't over-boost EQ (adds energy)
- Don't run gain hotter than necessary
- High-pass filter everything (except kick/bass)
- Point mics properly (not at speakers)
- Keep stage volume down (less for mics to pick up)

**During soundcheck**:
- Ring out main problem channels (vocals)
- Test at performance volume
- Walk around with mic to find dead spots

---

## Sound Quality Issues

### Problem: Muddy Mix

**Symptoms**: Everything sounds blurry, unclear, indistinct

**Causes and fixes**:

1. **Too much low-mid energy (250-500 Hz)**
   - **Fix**: Cut 250-400 Hz on most channels
   - Vocals: Cut 250 Hz by -3 dB
   - Guitars: Cut 300 Hz by -2-3 dB
   - Keys: Cut 250-400 Hz by -2 dB
   - Drums (except kick): Cut 300 Hz

2. **No high-pass filters engaged**
   - **Fix**: HPF at 80-100 Hz on everything except kick, bass, floor tom
   - Removes low-end mud immediately

3. **Too much reverb**
   - **Fix**: Reduce reverb send levels
   - Less reverb = more clarity
   - Should be subtle, not obvious

4. **Room acoustics**
   - **Fix**: Can't change room, but can EQ to compensate
   - Cut problem frequencies
   - Boost upper-mids for clarity (3-5 kHz)

### Problem: Harsh, Fatiguing Sound

**Symptoms**: Mix sounds sharp, piercing, tiring to listen to

**Causes and fixes**:

1. **Too much 2-5 kHz**
   - **Fix**: Cut 2-4 kHz slightly on harsh channels
   - Especially cymbals, electric guitars
   - -2 to -3 dB can make huge difference

2. **Over-boosting presence** (3-5 kHz)
   - **Fix**: Reduce presence boosts
   - If you boosted 5 kHz by +6 dB, try +2-3 dB instead

3. **Too loud overall**
   - **Fix**: Turn down
   - Loud volumes emphasize high frequencies
   - Lower volume often sounds better

4. **Sibilance in vocals** (harsh "S" sounds)
   - **Fix**: Cut 5-8 kHz by -2-3 dB on vocal channels
   - Or use de-esser if available

### Problem: Thin, Weak Sound

**Symptoms**: No power, no weight, sounds small

**Causes and fixes**:

1. **Too much HPF** (cutting too high)
   - **Fix**: Lower HPF frequency
   - If HPF at 150 Hz, try 80 Hz
   - Or disable on some channels

2. **Cutting too much low end**
   - **Fix**: Reduce low-end cuts in EQ
   - May be cutting 100-200 Hz too aggressively

3. **Bass/kick not loud enough**
   - **Fix**: Bring up bass and kick faders
   - These provide foundation and weight

4. **Over-compression**
   - **Fix**: Reduce compression ratio or raise threshold
   - Over-compression sucks life out of mix

### Problem: Vocals Getting Lost in Mix

**Symptoms**: Can't hear words clearly, vocals buried

**Causes and fixes**:

1. **Vocals not loud enough**
   - **Fix**: Bring up vocal faders
   - Should be LOUDEST element in mix
   - Don't be shy

2. **Too much 250-500 Hz** (vocal mud)
   - **Fix**: Cut 250-300 Hz on vocals by -3 dB
   - Clears up vocal immediately

3. **Not enough 3-5 kHz** (vocal clarity)
   - **Fix**: Boost 3-5 kHz by +2-3 dB on vocals
   - Adds presence and cuts through mix

4. **Instruments competing in vocal frequency range**
   - **Fix**: Cut 250-500 Hz on guitars, keys
   - Makes space for vocals

5. **Too much reverb on vocals**
   - **Fix**: Reduce vocal reverb send
   - Reverb pushes vocals back in mix
   - Use less than you think

### Problem: Distortion / Clipping

**Symptoms**: Harsh, crunchy, unpleasant sound; meters going red

**Causes and fixes**:

1. **Input gain too high** (most common)
   - **Symptom**: Channel input meter shows red
   - **Fix**: Reduce input gain until peaks at -18 to -12 dB (green/yellow)

2. **Fader too high**
   - **Symptom**: Fader way above 0 dB
   - **Fix**: Reduce fader to unity (0 dB) or below
   - Increase input gain if needed

3. **Master fader too high**
   - **Symptom**: Master meter showing red
   - **Fix**: Reduce master fader or individual channel faders

4. **Over-compression**
   - **Symptom**: Gain reduction meter showing -15 dB or more
   - **Fix**: Raise threshold (less compression)

5. **Speaker input too high**
   - **Symptom**: Everything else looks good but sound is distorted
   - **Fix**: Check speaker input gain knob (back panel)
   - Turn down to 12 o'clock or lower

### Problem: Inconsistent Vocal Volume

**Symptoms**: Vocals too quiet on soft parts, too loud on intense parts

**Causes and fixes**:

1. **No compression or not enough**
   - **Fix**: Add compression or increase compression amount
   - Lower threshold (more compression)
   - Ratio 4:1 to 6:1

2. **Singer has poor mic technique**
   - **Fix**: Coach singer
   - Back off mic for loud parts
   - Get closer for quiet parts
   - Hands off mic (don't cover grill)

3. **Need manual fader riding**
   - **Fix**: Gently ride vocal fader during service
   - Bring up during quiet moments
   - Bring down during loud moments
   - Subtle adjustments

---

## Mixer/iPad Issues

### Problem: iPad Won't Connect to Mixer

**Symptoms**: Master Fader app says "No mixer found" or won't connect

**Fixes**:

1. **Check iPad WiFi**
   - Settings → WiFi
   - Should be connected to DL32 network (not home WiFi)
   - If connected to wrong network: Select DL32 network
   - Enter password if needed

2. **Restart Master Fader app**
   - Double-tap home button (or swipe up)
   - Swipe app away to force quit
   - Reopen app
   - Should auto-connect

3. **Reset mixer WiFi**
   - Back panel of mixer: WiFi reset button
   - Hold 5 seconds
   - Wait 30 seconds
   - Reconnect iPad to WiFi network

4. **Restart mixer**
   - Speakers off first
   - Mixer power off
   - Wait 10 seconds
   - Mixer power on
   - Wait 30 seconds for boot
   - Try connecting iPad

5. **Check mixer firmware / app version**
   - Outdated versions may not communicate
   - Update Master Fader app (App Store)
   - Update mixer firmware (mackie.com)

### Problem: iPad Connection Drops During Service

**Symptoms**: App loses connection intermittently

**Immediate fix**:
- Mix stays as it was (settings stay in mixer)
- Reconnect app
- If can't reconnect quickly, ride it out (mix won't change)

**Permanent fixes**:

1. **Keep iPad closer to mixer**
   - WiFi range issues
   - Stay within 20-30 feet

2. **Reduce WiFi interference**
   - Other WiFi networks can interfere
   - Change mixer WiFi channel (in app settings)
   - Turn off other WiFi devices nearby

3. **Keep iPad plugged in**
   - Low battery may cause connection issues
   - Always keep charging during service

### Problem: Changes Aren't Saving

**Symptoms**: Made adjustments, but gone after reboot

**Cause**: Digital mixers don't auto-save

**Fix**:
- Scenes → Store (or Update existing scene)
- Name it
- Confirm save
- Changes now permanent

### Problem: iPad Died / No Backup

**Symptoms**: Dead iPad, can't control mixer

**Workarounds**:

1. **Master fader on mixer**
   - Physical master fader on mixer unit still works
   - Can adjust overall volume
   - Can't adjust individual channels

2. **Let mix ride**
   - All settings stay in place
   - Mix won't change unless you adjust it
   - Get through service, fix later

3. **Connect different device**
   - Download Master Fader on phone
   - Connect to mixer WiFi
   - Full control restored

**Prevention**:
- Always have iPad plugged in during service
- Have backup device with app installed
- Keep phone charged as backup

---

## Individual Channel Problems

### Problem: Channel Sounds Noisy / Hissy

**Symptoms**: Loud background noise, hiss, static

**Causes and fixes**:

1. **Input gain too low**
   - **Symptom**: Fader way up, gain way down
   - **Fix**: Increase input gain, decrease fader
   - Proper gain structure = less noise

2. **Bad cable**
   - **Symptom**: Crackle, static, intermittent noise
   - **Fix**: Replace cable

3. **Cable near power cables**
   - **Symptom**: Buzz or hum (60 Hz)
   - **Fix**: Route audio cables away from power cables

4. **No high-pass filter**
   - **Symptom**: Low-frequency rumble
   - **Fix**: Engage HPF at 80-100 Hz

5. **Gate not being used**
   - **Symptom**: Noise during quiet moments
   - **Fix**: Add gate to reduce noise when not playing/singing

### Problem: Channel Sounds Thin / Weak

**Symptoms**: No body, lacks fullness

**Causes and fixes**:

1. **HPF set too high**
   - **Fix**: Lower HPF frequency
   - Or disable HPF

2. **Cutting too much low end in EQ**
   - **Fix**: Reduce low-end cuts
   - Or boost 100-200 Hz slightly

3. **Mic too far from source**
   - **Fix**: Move mic closer (proximity effect adds bass)

4. **Wrong mic for source**
   - **Fix**: Use appropriate mic
   - Dynamic for close sources
   - Condenser for detail

### Problem: Channel Sounds Boomy

**Symptoms**: Too much low-end, woofy, undefined bass

**Causes and fixes**:

1. **No HPF engaged**
   - **Fix**: Engage HPF at 80-100 Hz

2. **Too much low-frequency boost**
   - **Fix**: Cut 100-200 Hz by -2-3 dB

3. **Mic too close** (proximity effect)
   - **Fix**: Move mic slightly farther from source

4. **Room resonance**
   - **Fix**: Cut problem frequency (use narrow Q)

---

## IEM Issues (Sennheiser G4 System)

**Your church uses Sennheiser G4 wireless IEM system** with 6 channels. IEM troubleshooting differs significantly from wedge monitors due to RF transmission and complete acoustic isolation.

### Problem: No Audio in IEMs

**Symptoms**: Musician reports no sound in their earphones

**Diagnostic order**:

1. **Battery dead or weak?**
   - Check bodypack battery indicator
   - **Fix**: Replace with fresh AA batteries immediately
   - **Prevention**: Check all batteries before service, keep 12+ spares
   - Weak batteries cause dropouts before complete failure

2. **Bodypack volume turned down?**
   - Check bodypack volume knob
   - **Fix**: Ask musician to turn up bodypack volume
   - Sometimes accidentally turned down

3. **Earphones unplugged or loose?**
   - Check earphone jack connection to bodypack
   - **Fix**: Firmly insert earphone plug
   - **Test**: Wiggle jack - if sound cuts in/out, connection is loose

4. **Wrong frequency / not synced?**
   - Check bodypack display shows correct frequency
   - Compare to transmitter frequency
   - **Fix**: Re-sync bodypack with transmitter using IR sync
   - Or manually enter correct frequency

5. **Signal not going to their aux?**
   - Open Master Fader → Aux view
   - Select their aux (Aux 1-6)
   - Check aux master is up (-5 to 0 dB)
   - Check at least some channel sends are active
   - **Fix**: Bring up aux master and channel sends
   - **Test**: Send pink noise or music to verify signal path

6. **Transmitter off or failed?**
   - Check transmitter power LED
   - Check transmitter meter shows signal
   - **Fix**: Power cycle transmitter if needed
   - Check XLR cable from mixer to transmitter

**Quick test**: Swap their bodypack with another musician's working pack. If works, original bodypack is faulty. If doesn't work, problem is in mix/signal path.

### Problem: IEM Audio Cutting In and Out

**Symptoms**: Intermittent dropouts, crackling, sound fades in/out

**Most common causes**:

1. **Weak battery** (80% of dropout issues)
   - **Symptom**: Gets worse over time, more frequent
   - **Fix**: Replace batteries immediately
   - **Why**: Battery voltage drops → RF transmission weakens → dropouts
   - **Prevention**: Replace batteries every 4-6 hours of use

2. **Too far from transmitters**
   - **Symptom**: Dropouts when musician moves to certain locations
   - **Typical range**: 300 feet line-of-sight
   - **Fix**: Keep musicians within range
   - If musician goes offstage/backstage, they may lose signal
   - **Permanent fix**: Consider antenna distribution for larger venues

3. **Bodypack position/orientation**
   - **Symptom**: Dropouts when musician turns certain direction
   - **Fix**: Bodypack should be worn on side facing transmitters
   - Antenna should be visible, not buried in pocket
   - Avoid metal belt buckles covering bodypack
   - Keep bodypack on outside of clothing when possible

4. **RF interference**
   - **Symptom**: Multiple musicians experience dropouts simultaneously
   - **Sources**: TV stations, other wireless systems, walkie-talkies
   - **Fix**: Run frequency scan on transmitter
   - Select different preset frequency
   - Move away from interference source
   - **Check**: Turn off all transmitters, scan for active frequencies, avoid those

5. **Frequency conflict between channels**
   - **Symptom**: Dropouts on multiple channels, or interference sounds
   - **Fix**: Verify all 6 transmitters on different frequencies
   - Use Sennheiser factory presets (Channel 1-6 in same band)
   - Re-sync all bodypacks to correct frequencies

6. **Metal structures blocking RF**
   - **Symptom**: Dropouts in specific stage locations
   - **Fix**: Move transmitters or use antenna distribution
   - Large metal structures can block UHF signals

**During service quick fix**: Replace batteries first (fastest fix), then check frequency/position.

### Problem: "I Can't Hear Myself" in IEMs

**This is THE most common IEM complaint** - requires different approach than wedge monitors

**The real issue**: Usually NOT that their instrument is too quiet, but that everything else is too loud

**Diagnostic approach**:

1. **Check their IEM mix is selected**
   - Master Fader → Aux view
   - Verify you're on correct aux (Aux 1-6)
   - Confirm which channel is theirs

2. **Check their instrument send level**
   - Look at their own instrument's send to their aux
   - Should be 0 dB or close (loudest in their mix)
   - If at -20 dB, that's the problem

3. **Try turning OTHER things DOWN first** (key concept!)
   - Before raising their instrument, try lowering other instruments in their mix
   - Often they have too much drums/bass drowning them out
   - Reduce other sends by 3-6 dB
   - Ask: "Better now?"

4. **Check aux master level**
   - If aux master is at -20 dB, raise to -5 dB
   - If already high, problem is mix balance, not volume

5. **Check bodypack volume**
   - If bodypack volume is at minimum, turn up
   - If already high, problem is mix balance

6. **Verify signal is actually in their mix**
   - Solo their aux in Master Fader
   - Listen on headphones
   - Can YOU hear their instrument clearly?
   - If not, their mix needs adjustment

**The wrong approach**: Just cranking their instrument louder
- Makes unbalanced mix worse
- Forces them to turn bodypack up too loud (hearing damage risk)
- Usually not the real solution

**The right approach**: Balanced mix at comfortable volume
- Their instrument appropriately loud (0 dB)
- Everything else supporting at lower levels
- They can hear themselves AND the band

**Educate musicians**: "IEMs need a balanced mix. If I just turn you way up, everything else disappears and you lose musical context. Let's find the right balance."

### Problem: IEM Audio Distorted

**Symptoms**: Sound is harsh, crunchy, breaking up, unpleasant

**Causes and fixes**:

1. **Aux send levels too hot**
   - **Check**: Open their aux, look at individual sends
   - Multiple sends at +10 dB? Too hot
   - **Fix**: Reduce send levels by 3-6 dB
   - Lower aux master if needed

2. **Transmitter input overload**
   - **Check**: Transmitter input meters (if visible)
   - Should peak around -12 to -6 dB
   - If constantly clipping (red), too hot
   - **Fix**: Lower aux master send level from mixer

3. **Bodypack volume too high**
   - **Check**: Ask musician about bodypack volume setting
   - If cranked to maximum, may be distorting
   - **Fix**: Lower bodypack volume
   - Improve mix balance so they don't need it so loud

4. **Transmitter limiter engaging**
   - Some transmitters have limiters to prevent overload
   - If constantly triggering, sounds compressed/distorted
   - **Fix**: Lower aux send level from mixer

**Quick test**: If distortion goes away when they turn bodypack volume down, it's either bodypack or transmitter overload (not mixer).

### Problem: One Ear Louder Than Other

**Symptoms**: Stereo imbalance, can only hear in left or right ear

**Causes and fixes**:

1. **Stereo balance on bodypack**
   - **Check**: Bodypack has L/R balance control
   - **Fix**: Reset to center position
   - Sometimes accidentally moved

2. **Panning in aux sends**
   - **Check**: You may have accidentally panned something hard L or R
   - Open their aux, check panning on each send
   - **Fix**: Center important elements (their instrument, kick, snare, bass, vocal)

3. **Earphone issue**
   - **Check**: One earphone driver failed
   - **Test**: Swap left/right ears - does problem move?
   - If yes: Earphone problem
   - **Fix**: Try different earphones

4. **Transmitter stereo issue**
   - **Check**: Only affects one musician, or all on that channel?
   - If all: Transmitter L/R output issue
   - **Test**: Swap transmitter input cables (L/R)
   - **Fix**: Check transmitter settings, may need repair

5. **Cable issue (mixer to transmitter)**
   - **Check**: One XLR cable loose or bad
   - **Test**: Wiggle cables at transmitter
   - **Fix**: Reseat cables, try different cables

**Quick test**: Have musician swap earphones left-to-right. If imbalance moves, it's the earphones. If stays same, it's upstream (mix/transmitter/bodypack).

### Problem: IEM Sound is Thin / Weak Bass

**Symptoms**: Lacks low end, sounds small, not full

**Causes and fixes**:

1. **Earphones not sealed in ear**
   - **Most common cause for thin IEM sound**
   - **Fix**: Make sure earphones are inserted properly
   - Good seal is critical for bass response
   - Try different earphone tips if available

2. **Wrong transmitter mode/settings**
   - **Check**: Transmitter may have limiter or EQ active
   - **Fix**: Check transmitter settings, set to "Music" mode if available
   - Disable unnecessary processing

3. **Not enough low end in their mix**
   - **Check**: Their aux mix - is kick and bass present?
   - **Fix**: Increase kick and bass sends to their aux
   - Kick: -3 to 0 dB
   - Bass: -3 to 0 dB

4. **Cable issue**
   - **Check**: Bad cable can lose low frequencies
   - **Test**: Swap XLR cable from mixer to transmitter
   - **Fix**: Use quality cables

### Problem: All IEMs Experiencing Issues

**Symptoms**: Multiple or all musicians reporting problems simultaneously

**This indicates system-wide issue, not individual channel problem**

**Causes and fixes**:

1. **Transmitter rack power issue**
   - **Check**: All transmitters showing power?
   - **Fix**: Check rack power, circuit breaker
   - Verify all transmitters initialized properly

2. **External RF interference**
   - **Symptom**: All channels cutting out at same time
   - **Source**: Nearby event, TV station, other RF source
   - **Fix**: Frequency scan on all transmitters
   - Select different frequency band if available
   - Move transmitters if possible

3. **Mixer aux outputs issue**
   - **Symptom**: No signal to any IEM channel
   - **Check**: Aux masters all at -∞?
   - **Fix**: Bring up aux masters

4. **Cables loose at mixer**
   - **Check**: All XLR outputs from mixer to transmitter rack
   - **Fix**: Reseat all connections

### Problem: Frequency Coordination Issues

**Symptoms**: Interference between channels, cross-talk, distortion

**Your 6-channel system needs proper frequency spacing**

**Using Sennheiser presets (recommended)**:

1. **Verify all transmitters in same frequency band**
   - Example: All in Band A (516-558 MHz)
   - Don't mix Band A and Band B

2. **Verify each transmitter on different preset channel**
   - Transmitter 1: Channel 1
   - Transmitter 2: Channel 2
   - ...
   - Transmitter 6: Channel 6

3. **Re-sync all bodypacks**
   - Stand near transmitter
   - Press sync button on transmitter
   - Bodypack automatically tunes to correct frequency
   - Verify bodypack display matches transmitter

**If using manual frequencies**:

1. **Run frequency scan on all transmitters**
   - Turn OFF all transmitters first
   - Turn on transmitter 1, run scan, select frequency
   - Turn on transmitter 2, run scan (avoids transmitter 1), select frequency
   - Repeat for all 6 transmitters

2. **Verify spacing between frequencies**
   - Should be at least 250 kHz apart
   - Sennheiser presets handle this automatically

**If interference persists**:
- External RF source (not your system)
- Need to find clear frequency range
- May need to change frequency band entirely

### IEM System Preventive Maintenance

**Before every service**:

- [ ] Check battery levels in all bodypacks (replace if <50%)
- [ ] Have 12+ spare AA batteries ready
- [ ] Verify all transmitters on correct frequencies
- [ ] Quick signal test: Send audio to each aux, verify bodypacks receive
- [ ] Check all earphones in good condition (no damaged cables)

**After every service**:

- [ ] Collect all bodypacks
- [ ] Power off bodypacks
- [ ] Replace weak batteries before storing
- [ ] Store bodypacks safely
- [ ] Note any issues for next week

**Weekly**:

- [ ] Clean earphones
- [ ] Check bodypack antenna condition
- [ ] Verify transmitter firmware up to date
- [ ] Test all channels for dropouts

**Monthly**:

- [ ] Frequency scan to check RF environment
- [ ] Deep clean all earphones
- [ ] Check all XLR cables for damage
- [ ] Test battery life (should get 4-6 hours)

### Emergency IEM Workarounds

**Scenario: One bodypack completely dead**

**Workaround**:
1. Swap with spare bodypack (always have at least one spare)
2. Re-sync to correct frequency
3. Give to musician
4. Fix dead bodypack later

**Scenario: Musician can't get comfortable IEM mix**

**Workaround**:
1. Give them simple basic mix:
   - Their instrument: 0 dB
   - Kick: -6 dB
   - Snare: -6 dB
   - Bass: -8 dB
   - Lead vocal: -8 dB
   - Everything else: -15 dB
2. Let them adjust their bodypack volume
3. Get through service, refine later

**Scenario: RF interference won't go away**

**Workaround**:
1. Drop to fewer IEM channels if possible
2. Share IEM mixes (two musicians on one channel)
3. Use wedge monitor for some musicians
4. Schedule proper frequency coordination later

---

## Hum, Buzz, and Noise

### Problem: Constant 60Hz Hum

**Symptoms**: Low-frequency hum (sounds like "mmmmm")

**Causes and fixes**:

1. **Ground loop**
   - **What it is**: Multiple paths to ground create current loop
   - **Fix**: Lift ground on one device (ground lift switch on DI box)
   - **Or**: Use ground lift adapter (use carefully!)
   - **Or**: Plug all equipment into same power circuit

2. **Cable near power**
   - **Fix**: Route audio cables away from power cables
   - Keep at least 12" separation

3. **Bad cable**
   - **Fix**: Swap cable, test

4. **Unbalanced cable where balanced needed**
   - **Fix**: Use balanced XLR cables for long runs

### Problem: Buzz / Raspy Sound

**Symptoms**: Buzzing sound, especially with guitars

**Causes and fixes**:

1. **Guitar cable issue**
   - **Fix**: Check guitar cable connection
   - Try different cable

2. **Ground issue with amp**
   - **Fix**: Ground lift on DI box

3. **Bad solder joint in guitar/cable**
   - **Fix**: Repair or replace

4. **Electrical interference**
   - **Fix**: Move away from fluorescent lights, dimmers

### Problem: Radio Interference / RF Pickup

**Symptoms**: Hearing radio stations, cell phone interference

**Causes and fixes**:

1. **Unbalanced long cable runs**
   - **Fix**: Use balanced cables (XLR)

2. **Bad cable shielding**
   - **Fix**: Use quality cables with good shielding

3. **Cell phone too close**
   - **Fix**: Keep cell phones away from audio equipment

4. **Bad solder connection** (acts like antenna)
   - **Fix**: Check connections, repair

---

## Effects Problems

### Problem: Can't Hear Reverb

**Symptoms**: Sending signal to reverb but can't hear it

**Checks**:

1. **FX return fader**
   - Master View → FX Returns
   - Is FX 1 return fader up?
   - Should be -5 to 0 dB

2. **Channel send level**
   - Channel → Sends
   - Is send to FX 1 adequate? (-12 to -6 dB)

3. **Effect loaded**
   - FX View → FX 1
   - Is reverb actually loaded?
   - Check effect type

4. **Effect mix**
   - In effect settings
   - Should be 100% wet (no dry signal)

5. **Pre/post fader**
   - Effects sends should be post-fader
   - Check routing settings

### Problem: Too Much Reverb

**Symptoms**: Vocals swimming in reverb, muddy

**Fixes**:

1. **Reduce channel send to reverb**
   - Lower send level by 3-6 dB
   - Less is more

2. **Reduce FX return level**
   - Lower FX return fader

3. **Shorten reverb time**
   - In effect settings
   - Reduce decay time

4. **Add high-pass filter to reverb**
   - In effect settings
   - HPF at 100-200 Hz
   - Prevents muddy low-end reverb

### Problem: Delay Timing Wrong

**Symptoms**: Delay doesn't sound rhythmic or feels off

**Fix**:
- Calculate delay time based on tempo
- Formula: 60,000 ÷ BPM = quarter note in ms
- Example: 120 BPM = 60,000 ÷ 120 = 500 ms
- 1/8 note = 250 ms
- 1/16 note = 125 ms

---

## Emergency Workarounds

### Scenario: Channel Completely Dead, Can't Fix

**Workaround**:
1. Plug mic into different channel
2. Adjust mix to use new channel
3. Continue service
4. Fix dead channel later

### Scenario: Feedback Won't Stop

**Workaround**:
1. Pull fader way down
2. Reduce gain significantly
3. Accept you can't run as loud
4. Ask musician to work with lower volume
5. Get through service, fix properly later

### Scenario: Speaker Dies Mid-Service

**Workaround**:
1. If one speaker still works, use it (mono mix)
2. Announce on mic: "Please excuse the technical difficulty"
3. Finish service with one speaker
4. Fix or replace dead speaker later

### Scenario: Everything Sounds Bad, No Time to Fix

**Workaround**:
1. Recall last known-good scene
2. Or reset all EQ to flat
3. Simple mix better than broken fancy mix
4. Get through service with basic sound
5. Troubleshoot after

### Scenario: iPad Dead, No Backup

**Workaround**:
1. Master fader on mixer unit still works
2. Mix stays as it was set
3. Can adjust overall volume with master fader
4. Get through service
5. All settings preserved (can adjust properly after)

---

## Troubleshooting Checklist

Print this, keep at mixer:

**No Sound (FOH)**:
- [ ] Faders up?
- [ ] Mutes off?
- [ ] Speakers powered?
- [ ] Cables connected?
- [ ] Gain set?

**No Sound (IEMs)**:
- [ ] Battery dead?
- [ ] Bodypack volume up?
- [ ] Earphones plugged in?
- [ ] Correct frequency/synced?
- [ ] Aux master up?
- [ ] Channel sends active?

**Bad Sound**:
- [ ] Gain too high? (red meters)
- [ ] Gain too low? (fader way up)
- [ ] HPF engaged? (80-100 Hz)
- [ ] Too much EQ boost?
- [ ] Too much reverb?

**Feedback**:
- [ ] Reduce gain
- [ ] Lower fader
- [ ] Cut feedback frequency
- [ ] Point mics away from speakers
- [ ] (IEMs don't feedback - check FOH system)

**IEM Dropouts**:
- [ ] Replace batteries (most common!)
- [ ] Check RF range (too far?)
- [ ] Bodypack position (facing transmitters?)
- [ ] RF interference (frequency scan?)
- [ ] Multiple channels? (system-wide issue)

**IEM "Can't Hear Myself"**:
- [ ] Turn other instruments DOWN first
- [ ] Check their instrument send level
- [ ] Check aux master level
- [ ] Verify signal in their mix
- [ ] Balanced mix, not just louder

**Noise**:
- [ ] Proper gain structure?
- [ ] Cables good?
- [ ] HPF on?
- [ ] Gate active?
- [ ] Cables away from power?

---

## When to Get Help

Some problems require professional help:

**Call a tech if**:
- Mixer channels consistently failing
- Speakers making weird noises (physical damage)
- Persistent electrical issues (hum/buzz you can't solve)
- Equipment physically damaged
- **IEM transmitters consistently failing or showing errors**
- **Unable to coordinate IEM frequencies (constant interference)**
- **Multiple bodypacks failing (may indicate transmitter issue)**
- **RF environment too hostile (need professional frequency coordination)**
- You've tried everything and it's still broken

**For IEM-specific help**:
- Persistent RF interference despite frequency scans
- Need antenna distribution system installation
- Transmitter hardware issues
- Advanced frequency coordination for more wireless systems

**Don't feel bad asking for help** - that's what professionals are for.

---

## Document Your Problems

**Keep a log**:
- Date
- Problem
- What fixed it
- How long it took

**Why**:
- Learn patterns
- Faster next time
- Know when to replace equipment
- Help others learn

---

**Remember: Stay calm. Most problems have simple solutions. You've got this.**

**Next**: When you want to practice and improve, use [PRACTICE_EXERCISES.md](PRACTICE_EXERCISES.md).
