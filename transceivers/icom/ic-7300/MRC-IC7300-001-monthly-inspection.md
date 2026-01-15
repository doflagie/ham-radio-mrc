# MRC-IC7300-001: Monthly Inspection

**Equipment:** Icom IC-7300
**Component:** Complete Radio
**Task:** Monthly Visual and Functional Inspection
**Interval:** Monthly (every 30 days)
**Estimated Time:** 15 minutes
**Skill Level:** Beginner
**Last Updated:** January 2026

---

## Purpose

Catch problems early through systematic visual and functional inspection. Most IC-7300 failures give warning signs if you look for them.

**Common issues caught by this MRC:**
- Loose knobs (VFO encoder especially)
- Dirty cooling vents (causes overheating)
- Corroded connectors (SWR issues)
- Early encoder failure symptoms (skipping steps)
- Display issues
- Fan bearing noise (early warning of failure)

---

## Tools Required

- ☐ Microfiber cloth (2)
- ☐ Small flashlight or headlamp
- ☐ Dummy load (50Ω, 100W minimum)
- ☐ Optional: SWR meter or NanoVNA
- ☐ Optional: Can of compressed air

---

## Safety Notes

- ⚠️ **Turn off radio and disconnect power before cleaning**
- ⚠️ **Let radio cool 10 minutes if recently used**
- ⚠️ **Use dummy load for transmit tests (never test into open)**
- ⚠️ **Stay under 50W output during testing**

---

## Procedure

### A. Visual Inspection (5 minutes)

#### 1. Case and Exterior

☐ **1.1** Turn off radio, disconnect power and antennas
☐ **1.2** Inspect case for cracks, damage, loose screws
☐ **1.3** Check all four rubber feet present and secure
☐ **1.4** Look for signs of overheating (discoloration, melted plastic)

**Acceptance:** Case intact, no damage, all feet present

#### 2. Controls (Knobs and Buttons)

☐ **2.1** Gently wiggle VFO encoder knob - check for looseness
☐ **2.2** Check Multi-Function knob - should be tight
☐ **2.3** Check all other knobs (AF, RF/SQL, volume)
☐ **2.4** Inspect pushbuttons for loose or sticky feeling
☐ **2.5** Look for worn legends on buttons

**Acceptance:** All knobs tight, no excessive play, all buttons operate smoothly

**⚠️ Failure Mode Warning:** Loose VFO encoder knob is early sign of encoder failure. If loose, tighten immediately and monitor monthly. See [encoder-failure.md](failure-modes/encoder-failure.md)

#### 3. Connectors

☐ **3.1** Inspect ANT1/ANT2 SO-239 connectors
   - Look for corrosion (green/white deposits)
   - Check center pin not bent or recessed
   - Verify connector body tight to chassis

☐ **3.2** Inspect USB-B connector (clean, not loose)
☐ **3.3** Check ACC connector (13-pin, no bent pins)
☐ **3.4** Check CI-V connector (3.5mm jack, clean)
☐ **3.5** Inspect DC power connector (clean contact, no arcing marks)

**Acceptance:** All connectors clean, tight, no corrosion

#### 4. Display

☐ **4.1** Power on radio
☐ **4.2** Inspect TFT display for:
   - Dead pixels
   - Lines or distortion
   - Dim areas
   - Proper backlight brightness
☐ **4.3** Tap display lightly - should not flicker or change

**Acceptance:** Display clear, bright, no defects

#### 5. Cooling System

☐ **5.1** Power off radio
☐ **5.2** Inspect rear cooling vents with flashlight:
   - Look for dust buildup on fins
   - Check for obstructions
   - Verify fan blades visible and clean
☐ **5.3** Inspect side vents (left and right)
☐ **5.4** Check nothing blocking airflow (cables, objects)

**Acceptance:** Vents clear, minimal dust, fan visible

**🔧 Action if dirty:** Use compressed air to blow out vents (power off, outdoors). Hold fan blades still while blowing to prevent overspeed damage.

### B. Functional Tests (8 minutes)

#### 6. Audio and Controls

☐ **6.1** Power on radio
☐ **6.2** Set to USB mode, 14.200 MHz
☐ **6.3** Turn AF volume to 12 o'clock
☐ **6.4** Listen for background noise (should be clean hiss)
☐ **6.5** Rotate VFO encoder slowly:
   - Each detent = 1 step (should not skip)
   - Should feel smooth and consistent
   - No scratchy noise from speaker
☐ **6.6** Rotate VFO encoder fast:
   - Should spin smoothly
   - Frequency changes rapidly and consistently
☐ **6.7** Press VFO encoder button - should enter fine tune mode
☐ **6.8** Test Multi-Function knob (adjust RF gain, check smooth rotation)

**Acceptance:** Encoder smooth, no skipped steps, no scratchy audio

**⚠️ Failure Mode Warning:** Skipped steps or rough feeling = encoder wearing out. Apply Deoxit (quarterly maintenance) and monitor. If worsens, see [encoder-failure.md](failure-modes/encoder-failure.md)

#### 7. Transmit Test (Dummy Load)

☐ **7.1** Connect 50Ω dummy load to ANT1
☐ **7.2** Set power to 50W (Menu → Set → Function → RF Power = 50W)
☐ **7.3** Set to USB mode, 14.200 MHz
☐ **7.4** Key microphone (or use TUNE button):
   - Observe power output on meter (should show ~50W)
   - Check SWR (should be 1.0:1 to 1.2:1 with good dummy load)
   - Listen for normal fan operation
☐ **7.5** Transmit for 30 seconds:
   - Power steady
   - No alarms
   - Fan speed increases (normal)
☐ **7.6** Release PTT, let cool 1 minute

**Acceptance:** 50W output, low SWR, no alarms, fan operates

**🔧 Action if high SWR with dummy load:**
- Check dummy load connections
- Inspect ANT1 connector
- Try different coax cable
- If still high, internal issue (needs service)

#### 8. Fan and Cooling

☐ **8.1** With radio on (idle), listen for fan:
   - Should be very quiet or off (temperature-dependent)
☐ **8.2** After transmit test (step 7), listen for fan:
   - Should run at medium speed
   - Should sound smooth (no grinding, rattling)
☐ **8.3** Note any unusual fan noise

**Acceptance:** Fan quiet or smooth-running, no grinding or rattling

**⚠️ Failure Mode Warning:** Grinding or rattling = fan bearing failure starting. Schedule quarterly deep cleaning (MRC-IC7300-002) immediately. If noise loud, replace fan before it seizes.

### C. Documentation (2 minutes)

☐ **9.1** Record in maintenance log:
   - Date performed
   - Performed by (callsign)
   - Result: PASS / FAIL / ISSUES FOUND
   - Any issues discovered
   - Actions taken

☐ **9.2** If using Google Sheets tracker:
   - Update "Last Performed" date
   - Status auto-updates to "OK"
   - Add notes in Performance Log if issues found

---

## Acceptance Criteria

**PASS if ALL of the following:**
- ✅ Case intact, no damage
- ✅ All knobs tight, especially VFO encoder
- ✅ Connectors clean and tight
- ✅ Display clear and bright
- ✅ Vents clear of heavy dust
- ✅ VFO encoder smooth, no skipped steps
- ✅ Transmit 50W into dummy load successfully
- ✅ SWR ≤1.5:1 with dummy load
- ✅ Fan operates smoothly, no grinding

**FAIL if ANY of the following:**
- ❌ VFO encoder loose or skipping steps
- ❌ Heavy dust in vents
- ❌ Corroded connectors
- ❌ Cannot transmit 50W
- ❌ High SWR with dummy load (>1.5:1)
- ❌ Fan grinding or not running
- ❌ Display defects

---

## Troubleshooting

### Issue: VFO Encoder Skipping Steps

**Symptoms:** Rotating encoder doesn't move frequency consistently, skips steps

**Quick Fix:**
1. Apply Deoxit to encoder (see MRC-IC7300-002)
2. May buy 6-12 months before replacement needed

**Long-term:** See [encoder-failure.md](failure-modes/encoder-failure.md) for replacement procedure

**Prevention:** Monthly inspection + quarterly Deoxit

---

### Issue: High SWR with Dummy Load

**Symptoms:** SWR >1.5:1 when transmitting into known-good 50Ω dummy load

**Diagnosis:**
1. Check dummy load with analyzer (should be 50Ω ±2Ω)
2. Try different coax cable (cable may be damaged)
3. Inspect ANT1 connector (corrosion? bent pin?)
4. Try ANT2 connector (if same issue, internal problem)

**If internal issue:** Needs professional service

**Prevention:** Monthly connector inspection, quarterly cleaning

---

### Issue: Fan Not Running After Transmit

**Symptoms:** Radio gets hot but fan doesn't spin up

**Danger:** Radio will overheat and shut down

**Diagnosis:**
1. Check Menu → Set → Function → Fan → "Auto" (not "Manual-Low")
2. Shine flashlight into rear vent while transmitting - is fan spinning?
3. If not spinning, fan or control circuit failed

**Action:** Needs professional repair. Do not operate at high power until fixed.

---

### Issue: Heavy Dust in Vents

**Symptoms:** Visible dust buildup on heatsink fins and fan

**Fix:** Perform quarterly cleaning (MRC-IC7300-002) immediately

**Long-term:** Consider operating environment:
- Dusty shack? Filter intake air or clean more often
- Monthly cleaning instead of quarterly if very dusty

---

## Next Maintenance

After completing this MRC:

**Next monthly inspection:** 30 days from today
**Next quarterly cleaning:** If last quarterly was >90 days ago → schedule [MRC-IC7300-002](MRC-IC7300-002-quarterly-cleaning.md)
**Next annual internal cleaning:** If last annual was >365 days ago → schedule [MRC-IC7300-003](MRC-IC7300-003-annual-internal-cleaning.md)

---

## Related MRCs

- **[MRC-IC7300-002](MRC-IC7300-002-quarterly-cleaning.md)** - Quarterly Deep Cleaning (30 min)
- **[MRC-IC7300-003](MRC-IC7300-003-annual-internal-cleaning.md)** - Annual Internal Cleaning (60-90 min)

## Related Failure Modes

- **[Encoder Failure](failure-modes/encoder-failure.md)** - Common failure, preventable with maintenance

---

## Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-01-15 | Initial release | W5EGO |

---

**73!**
