# MRC-FT891-001: Monthly Inspection

**Equipment:** Yaesu FT-891
**Component:** Complete Radio
**Task:** Monthly Visual and Functional Inspection
**Interval:** Monthly (every 30 days)
**Estimated Time:** 15 minutes
**Skill Level:** Beginner
**Last Updated:** January 2026

---

## Purpose

Regular inspection to catch problems early and maintain peak performance of your FT-891. This popular portable/mobile transceiver is rugged but benefits from regular maintenance.

**Common issues caught by this MRC:**
- Loose front panel screws (vibration from mobile use)
- Dirty cooling fan (causes overheating during digital modes)
- Connector corrosion (especially in mobile/portable use)
- Display issues
- Control wear

---

## Tools Required

- ☐ Microfiber cloth (2)
- ☐ Small flashlight
- ☐ Dummy load (50Ω, 100W minimum)
- ☐ Optional: Can of compressed air
- ☐ Optional: SWR meter

---

## Safety Notes

- ⚠️ **Turn off radio and disconnect power before cleaning**
- ⚠️ **Let radio cool 10 minutes if recently used**
- ⚠️ **Use dummy load for transmit tests**
- ⚠️ **Stay under 50W output during testing**

---

## Procedure

### A. Visual Inspection (5 minutes)

#### 1. Case and Mounting

☐ **1.1** Turn off radio, disconnect power
☐ **1.2** If mobile-mounted, check mounting bracket security
☐ **1.3** Inspect case for cracks, damage
☐ **1.4** Check front panel screws (common to loosen from vibration)
☐ **1.5** Verify rubber feet present (if used as base station)

**Acceptance:** Case intact, mounting secure, front panel tight

#### 2. Controls

☐ **2.1** Check main dial knob tightness
☐ **2.2** Inspect all buttons (should not be sticky)
☐ **2.3** Check microphone connector (8-pin modular)

**Acceptance:** All controls tight and clean

#### 3. Connectors

☐ **3.1** Inspect ANT connector (SO-239 on rear)
   - Check for corrosion (green/white deposits)
   - Verify center pin straight
☐ **3.2** Check DC power connector (Anderson Powerpole)
   - Verify tight connection
   - No arcing marks
☐ **3.3** If used: ACC connector, external speaker jack

**Acceptance:** All connectors clean and tight

#### 4. Cooling System

☐ **4.1** Power off radio
☐ **4.2** Inspect rear fan with flashlight:
   - Look for dust on fan blades
   - Check for obstructions
☐ **4.3** Check side vents clear

**Acceptance:** Fan visible and relatively clean

**🔧 Action if dusty:** Use compressed air to blow out (power off, hold fan blades still)

### B. Functional Tests (8 minutes)

#### 5. Display and Controls

☐ **5.1** Power on radio
☐ **5.2** Inspect display:
   - All segments visible
   - Proper brightness
   - No dead pixels or lines
☐ **5.3** Test main dial:
   - Rotate slowly (smooth operation)
   - Each click should change frequency
☐ **5.4** Test all buttons (mode, band, menu, etc.)

**Acceptance:** Display clear, all controls responsive

#### 6. Transmit Test

☐ **6.1** Connect 50Ω dummy load
☐ **6.2** Set power to 50W
☐ **6.3** Set to USB mode, 14.200 MHz
☐ **6.4** Key microphone (or use TUNE):
   - Observe power output (~50W)
   - Check SWR (should be <1.5:1 with good dummy load)
☐ **6.5** Transmit for 30 seconds:
   - Power steady
   - Fan should activate
   - No overheating warning

**Acceptance:** 50W output, low SWR, fan operates

#### 7. Audio Test

☐ **7.1** Tune to active band
☐ **7.2** Listen for signals or noise
☐ **7.3** Adjust AF gain (should be smooth)
☐ **7.4** Test squelch (FM mode)

**Acceptance:** Audio clean, controls work smoothly

### C. Documentation (2 minutes)

☐ **8.1** Record in maintenance log:
   - Date performed
   - Performed by
   - Result: PASS / FAIL / ISSUES
   - Notes

☐ **8.2** Update tracking spreadsheet

---

## Acceptance Criteria

**PASS if ALL of the following:**
- ✅ Case intact, mounting secure
- ✅ Front panel screws tight
- ✅ Controls responsive
- ✅ Connectors clean
- ✅ Display clear
- ✅ Transmit 50W successfully
- ✅ Fan operates when transmitting

**FAIL if ANY of the following:**
- ❌ Loose front panel
- ❌ Corroded connectors
- ❌ Cannot transmit
- ❌ Display defects
- ❌ Fan not operating

---

## Troubleshooting

### Issue: Front Panel Loose

**Symptoms:** Front panel wobbles or gaps visible

**Fix:**
1. Locate two small screws on bottom front edge
2. Tighten carefully (don't overtighten - can crack plastic)
3. Check monthly (vibration loosens them)

**Prevention:** Use rubber mounting feet or shock-absorbing mount if mobile

---

### Issue: High SWR with Dummy Load

**Diagnosis:**
1. Check dummy load with analyzer
2. Try different coax cable
3. Inspect ANT connector

**If internal:** Needs professional service

---

### Issue: Fan Not Running

**Symptoms:** Radio gets hot, no fan noise

**Check:**
1. Menu → Set → Fan Mode → "Auto" (not "Low")
2. Transmit at 50W for 30 seconds - fan should start
3. If not running, needs service

**Danger:** Do not operate at high power with failed fan

---

## Next Maintenance

**Next monthly:** 30 days from today
**Next quarterly:** If >90 days → [MRC-FT891-002](MRC-FT891-002-quarterly-cleaning.md)
**Next annual:** If >365 days → [MRC-FT891-003](MRC-FT891-003-annual-internal-cleaning.md)

---

## FT-891 Specific Notes

### Mobile Use Considerations

- Check mounting security monthly (vibration loosens over time)
- Front panel screws require attention every 1-2 months
- More frequent connector inspection (road dust, moisture)

### Portable/POTA Use

- Inspect connectors after every outing
- Check for dust in vents after field operations
- Verify all screws tight before transport

### Digital Modes

- FT-891 runs hot during FT8/digital modes
- Fan operation critical - check monthly
- Consider external cooling in hot environments

---

## Related MRCs

- **[MRC-FT891-002](MRC-FT891-002-quarterly-cleaning.md)** - Quarterly Cleaning
- **[MRC-FT891-003](MRC-FT891-003-annual-internal-cleaning.md)** - Annual Internal Cleaning

---

## Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-01-15 | Initial release | W5EGO |

---

**73!**
