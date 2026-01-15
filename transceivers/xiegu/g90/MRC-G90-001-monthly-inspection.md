# MRC-G90-001: Monthly Inspection

**Equipment:** Xiegu G90
**Component:** Complete Radio
**Task:** Monthly Visual and Functional Inspection
**Interval:** Monthly (every 30 days)
**Estimated Time:** 15 minutes
**Skill Level:** Beginner
**Last Updated:** January 2026

---

## Purpose

Keep your G90 portable transceiver in top condition with regular inspection. This affordable, compact HF radio is popular for portable operations and benefits from attention to its unique design features.

**Common issues caught by this MRC:**
- Touchscreen calibration drift
- Loose control knobs (VFO especially)
- Connector wear (frequent field connections)
- Fan dust accumulation (runs hot during digital modes)
- Battery connector issues (if using internal battery option)

---

## Tools Required

- ☐ Microfiber cloth (2)
- ☐ Small flashlight
- ☐ Dummy load (50Ω, 20W minimum)
- ☐ Stylus or clean fingertip (touchscreen)
- ☐ Optional: Compressed air
- ☐ Optional: SWR meter

---

## Safety Notes

- ⚠️ **Turn off radio and disconnect power before cleaning**
- ⚠️ **Never press hard on touchscreen (can damage)**
- ⚠️ **Use dummy load for transmit tests**
- ⚠️ **G90 runs hot - let cool 10 minutes before handling**
- ⚠️ **Max 20W output - do not exceed during testing**

---

## Procedure

### A. Visual Inspection (5 minutes)

#### 1. Case and Handle

☐ **1.1** Turn off radio, disconnect power
☐ **1.2** Inspect carrying handle (should pivot smoothly)
☐ **1.3** Check case for cracks (especially around handle mounts)
☐ **1.4** Verify rubber feet present and intact

**Acceptance:** Case intact, handle secure

#### 2. Controls

☐ **2.1** Check VFO knob:
   - Should be tight on shaft
   - Common failure point - check for wobble
☐ **2.2** Check volume knob (front right)
☐ **2.3** Check squelch knob (front right)
☐ **2.4** Inspect power button (top left)

**Acceptance:** All knobs tight, buttons responsive

**⚠️ Note:** Loose VFO knob is common on G90. If loose, can be tightened with small setscrew on side of knob.

#### 3. Connectors

☐ **3.1** Inspect ANT connector (BNC on rear):
   - Check center pin straight
   - BNC lock mechanism working
   - No corrosion
☐ **3.2** Check DC power connector (aviation-style):
   - Pins straight
   - Locking ring working
☐ **3.3** Check audio jacks (front):
   - Headphone jack (3.5mm)
   - Microphone jack (3.5mm)
☐ **3.4** Check rear accessory connectors:
   - USB-C (firmware updates)
   - ACC port

**Acceptance:** All connectors clean, locking mechanisms work

#### 4. Touchscreen

☐ **4.1** Inspect touchscreen for:
   - Scratches or cracks
   - Fingerprints (clean with microfiber)
   - Screen protector condition (if installed)

**Acceptance:** Screen intact and clean

#### 5. Cooling System

☐ **5.1** Inspect bottom panel fan vents:
   - Look for dust accumulation
   - Check fan blades visible through vents
☐ **5.2** Check rear vents clear

**Acceptance:** Vents relatively clear

**🔧 Action if dusty:** Blow out with compressed air (power off)

### B. Functional Tests (8 minutes)

#### 6. Power-Up and Display

☐ **6.1** Connect DC power (13.8V)
☐ **6.2** Power on, observe boot sequence:
   - Xiegu logo appears
   - Boots to main screen
   - No error messages
☐ **6.3** Check display brightness (adjust if needed)

**Acceptance:** Normal boot, display clear

#### 7. Touchscreen Calibration Check

☐ **7.1** Tap various areas of screen
☐ **7.2** Verify touch response accurate:
   - Frequency digits (should change frequency)
   - Mode buttons (should change mode)
   - Menu button (should open menu)
☐ **7.3** If touch response off: Recalibrate (see troubleshooting)

**Acceptance:** Touch responds accurately

#### 8. VFO and Controls

☐ **8.1** Rotate VFO knob:
   - Smooth rotation
   - Each click changes frequency
   - No skipped steps
☐ **8.2** Test volume knob (AF gain)
☐ **8.3** Test squelch (FM mode)

**Acceptance:** All controls smooth and responsive

#### 9. Receive Test

☐ **9.1** Tune to 14.200 MHz USB
☐ **9.2** Listen for signals or noise
☐ **9.3** Check S-meter response
☐ **9.4** Test multiple bands

**Acceptance:** Audio clear, receiver works on all bands

#### 10. Transmit Test

☐ **10.1** Connect 50Ω dummy load (BNC)
☐ **10.2** Set power to 10W (Menu → TX Power)
☐ **10.3** Set to USB, 14.200 MHz
☐ **10.4** Key microphone (or use TUNE):
   - Observe power output (~10W)
   - Check SWR display (should show <1.5:1)
   - Listen for fan (should activate)
☐ **10.5** Transmit for 30 seconds:
   - Power steady
   - No overheating warning
   - Fan running

**Acceptance:** 10W output, low SWR, fan operates

**Note:** G90 has built-in SWR meter on display

### C. Documentation (2 minutes)

☐ **11.1** Record in maintenance log:
   - Date performed
   - Performed by
   - Result: PASS / FAIL / ISSUES
   - Notes

☐ **11.2** Update tracking spreadsheet

---

## Acceptance Criteria

**PASS if ALL of the following:**
- ✅ Case and handle intact
- ✅ All knobs tight (especially VFO)
- ✅ Touchscreen responds accurately
- ✅ Connectors clean and locking
- ✅ Display clear
- ✅ Transmit 10W successfully
- ✅ Fan operates during transmit

**FAIL if ANY of the following:**
- ❌ Loose VFO knob
- ❌ Touchscreen inaccurate or cracked
- ❌ Cannot transmit
- ❌ Fan not running
- ❌ High SWR with dummy load (>2:1)

---

## Troubleshooting

### Issue: Touchscreen Not Responding Accurately

**Symptoms:** Touch not registering where you tap

**Fix - Recalibration:**
1. Menu → Settings → Display → Calibration
2. Follow on-screen prompts
3. Tap each calibration point carefully
4. Test accuracy after calibration

**Prevention:** Recalibrate quarterly or when inaccurate

---

### Issue: Loose VFO Knob

**Symptoms:** Knob wobbles on shaft

**Fix:**
1. Locate small Allen setscrew on side of VFO knob
2. Use 1.5mm Allen wrench (hex key)
3. Tighten gently (don't overtighten)
4. Verify knob no longer wobbles

**Common issue:** G90 VFO knobs loosen from vibration during transport

---

### Issue: High SWR with Dummy Load

**Diagnosis:**
1. Check BNC connection tight (lock mechanism engaged)
2. Try different dummy load or adapter
3. Inspect BNC center pin on radio (should not be recessed)
4. Check dummy load with analyzer (should be 50Ω)

**If internal:** Needs professional service

---

### Issue: Fan Not Running During Transmit

**Symptoms:** Radio gets very hot, no fan noise

**Check:**
1. Menu → Settings → Fan → "Auto" (not "Manual")
2. Transmit at 20W for 30 seconds - fan should start
3. Bottom of radio should have air movement

**If fan not running:** Needs service (G90 overheats easily without fan)

**Temporary workaround:** External cooling fan, operate at lower power

---

### Issue: Won't Power On

**Diagnosis:**
1. Check DC power polarity correct (center pin positive)
2. Verify 13.8V at connector
3. Try different power cable
4. Check fuse in DC cable (if equipped)

**If still no power:** Internal fuse may be blown (needs service)

---

## Next Maintenance

**Next monthly:** 30 days from today
**Next quarterly:** If >90 days → [MRC-G90-002](MRC-G90-002-quarterly-cleaning.md)
**Next annual:** If >365 days → [MRC-G90-003](MRC-G90-003-annual-internal-cleaning.md)

---

## G90 Specific Notes

### Portable/POTA Operations

- Check VFO knob before each outing (loosens during transport)
- Recalibrate touchscreen if accuracy degraded
- Clean touchscreen before use (fingerprints affect operation)
- Verify fan operation before long digital mode sessions

### Heat Management

- G90 runs hotter than most radios in its class
- Fan operation critical during digital modes
- Avoid sustained 20W operation without good ventilation
- Consider 10W or less for extended digital mode use

### Touchscreen Care

- Use stylus or clean finger (not sharp objects)
- Apply screen protector (recommended for field use)
- Clean with microfiber only (no liquids directly on screen)
- Recalibrate quarterly or when response degrades

### Battery Option

If using internal battery pack option:
- Check battery contacts monthly
- Monitor battery voltage (should be >12.5V before use)
- Charge battery after each use
- Don't leave battery fully discharged

### Firmware Updates

- Check Xiegu website quarterly for firmware updates
- USB-C port used for updates
- Follow Xiegu instructions carefully (can brick radio if done wrong)
- Current firmware version shown at boot

---

## Known G90 Issues

### Common Problems to Watch For:

1. **Loose VFO knob** - Very common, easy fix with Allen wrench
2. **Touchscreen calibration drift** - Recalibrate quarterly
3. **Fan noise** - Some units noisier than others, normal
4. **BNC connector wear** - BNC loosens over time, use thread-lock compound sparingly
5. **Runs hot** - Normal for this radio, ensure good ventilation

---

## Related MRCs

- **[MRC-G90-002](MRC-G90-002-quarterly-cleaning.md)** - Quarterly Cleaning
- **[MRC-G90-003](MRC-G90-003-annual-internal-cleaning.md)** - Annual Internal Cleaning

---

## Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-01-15 | Initial release | W5EGO |

---

**73!**

**G90 Mantra:** Check that VFO knob, recalibrate that screen, and keep that fan running!
