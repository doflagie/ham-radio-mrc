# MRC-TRUSDX-001: Monthly Inspection

**Equipment:** (TR)uSDX QRP Transceiver
**Component:** Complete Radio
**Task:** Monthly Visual and Functional Inspection
**Interval:** Monthly (every 30 days)
**Estimated Time:** 15 minutes
**Skill Level:** Beginner to Intermediate
**Last Updated:** January 2026

---

## Purpose

Keep your (TR)uSDX QRP transceiver running reliably with regular inspection. This kit-built SDR transceiver is excellent for portable operations but requires attention to its unique characteristics.

**Common issues caught by this MRC:**
- Loose encoder knobs (very common on kit builds)
- Solder joint failures (especially PA transistors and power connector)
- Firmware stability issues
- Thermal problems (PA transistors run hot)
- Connector wear (SMA/BNC antenna connector)
- Display issues (OLED burn-in or failure)
- SD card corruption (if used for logging/CAT)

**Why monthly inspection matters:**
- Kit builds may have marginal solder joints that fail over time
- QRP operation is unforgiving - small issues become big problems
- Portable use subjects radio to vibration and temperature extremes
- Early detection prevents field failures during activations

---

## Tools Required

- ☐ Microfiber cloth
- ☐ Small flashlight or magnifying glass
- ☐ Dummy load (50Ω, 10W minimum)
- ☐ SWR meter or NanoVNA (important for QRP)
- ☐ Multimeter (voltage check)
- ☐ Small screwdriver set (if case has screws)
- ☐ Optional: Thermal camera or IR thermometer
- ☐ Optional: Tweezers (for pressing encoder knobs)

---

## Safety Notes

- ⚠️ **Turn off radio and disconnect power before inspection**
- ⚠️ **PA transistors can get very hot - let cool 10 minutes after use**
- ⚠️ **Use dummy load for all transmit tests (QRP requires accurate SWR measurement)**
- ⚠️ **Never exceed 13.8V DC input (can damage microcontroller)**
- ⚠️ **If kit-built, be aware of exposed circuitry - avoid shorts**
- ⚠️ **SD card: Always power off before removing (data corruption)**
- ⚠️ **Maximum 5W output - do not attempt modifications to exceed this**

---

## Procedure

### A. Visual Inspection (5 minutes)

#### 1. Case and Enclosure

☐ **1.1** Turn off radio, disconnect power and antenna
☐ **1.2** Inspect enclosure:
   - If in case: Check case integrity, mounting screws
   - If bare PCB: Check for physical damage, bent components
   - If 3D printed case: Check for cracks, warping
☐ **1.3** Check mounting hardware (if applicable)
☐ **1.4** Verify all PCB standoffs secure (if visible)

**Acceptance:** Case/mounting secure, no physical damage

**Note:** Many (TR)uSDX builds use 3D-printed cases that can warp from heat. Check for deformation around PA transistor area.

#### 2. Controls and Encoders

☐ **2.1** Check main encoder knob:
   - Press gently - should be firmly attached
   - Wiggle test - should have minimal play
   - **This is #1 failure point on kit builds**
☐ **2.2** Check secondary encoder (if present)
☐ **2.3** Inspect pushbuttons (if external buttons used)

**Acceptance:** Encoders tight, buttons responsive

**⚠️ Common Issue:** Encoder knobs press-fit on shaft and work loose. If loose, remove knob, clean shaft with isopropyl alcohol, press firmly back on. Some builders add tiny drop of threadlock or epoxy.

#### 3. Display

☐ **3.1** Inspect OLED display (typical configuration):
   - Check for burn-in (ghost images, uneven brightness)
   - Look for dead pixels or lines
   - Verify display ribbon cable secure (if visible)
   - Check display mounting (some builds have loose displays)

**Acceptance:** Display clear, mounting secure

**⚠️ OLED Burn-in:** OLEDs degrade over time, especially if static display elements always shown. Some firmware versions have screen saver modes - enable if available.

#### 4. Connectors and Ports

☐ **4.1** Antenna connector (SMA or BNC typical):
   - Inspect threads (SMA) or locking mechanism (BNC)
   - Check center pin straight and not recessed
   - Look for signs of arcing (blackening)
   - Verify connector soldered securely to PCB (if visible)

☐ **4.2** DC power connector:
   - Check barrel jack or screw terminals tight
   - Look for oxidation or loose connections
   - Inspect solder joints (if visible)
   - **Critical:** Power connector failures are common on kit builds

☐ **4.3** Audio connectors:
   - Headphone jack (3.5mm typical)
   - Microphone connector (varies by build)
   - Key/paddle input (if present)

☐ **4.4** Expansion ports (if present):
   - USB connector (programming/CAT control)
   - SD card slot (check for bent pins)
   - I2C/SPI expansion headers

**Acceptance:** All connectors tight, clean, properly soldered

#### 5. PCB Inspection (If Visible)

☐ **5.1** PA (Power Amplifier) section:
   - Locate PA transistors (typically BS170 MOSFETs or similar)
   - Check solder joints (common failure point)
   - Look for discoloration (overheating)
   - Verify heatsink attached if present

☐ **5.2** Power section:
   - Inspect polarity protection diode (should not be cracked)
   - Check voltage regulator heatsink
   - Look at filter capacitors (no bulging)

☐ **5.3** General PCB:
   - Look for cold solder joints (dull, grainy appearance)
   - Check for cracked solder (from vibration/flexing)
   - Verify no loose components
   - Look for flux residue (can cause issues in humid environments)

**Acceptance:** Solder joints shiny and complete, no damaged components

**🔧 If cold solder joints found:** Reflow with soldering iron. Common on kit builds, especially if builder was learning.

### B. Electrical and Functional Tests (8 minutes)

#### 6. Power-Up Test

☐ **6.1** Verify DC power supply:
   - Set to 13.8V (measure with multimeter)
   - Check polarity correct (center positive typical)
   - Current limiting available (recommended: 2A limit for testing)

☐ **6.2** Connect power, observe:
   - Startup sequence normal
   - Display initializes correctly
   - No smoke, burning smell, or unusual heat
   - Current draw reasonable (~100-200mA idle typical)

☐ **6.3** Check voltage at radio:
   - Should see ~13.8V (measure at power connector if accessible)
   - Voltage should not sag below 12.5V under load

**Acceptance:** Clean power-up, normal current draw, stable voltage

**⚠️ High idle current (>300mA):** May indicate shorted component or firmware issue.

#### 7. Display and Firmware Check

☐ **7.1** Verify display shows:
   - Frequency correctly
   - Mode (USB/LSB/CW)
   - Signal strength indicator
   - Power level setting
   - All segments visible

☐ **7.2** Check firmware version:
   - Note current version
   - Compare to latest release (check GitHub periodically)
   - Plan update if several versions behind

☐ **7.3** Test menu navigation:
   - Rotate encoder (should navigate smoothly)
   - Press encoder (should enter/exit menus)
   - All menu items accessible

**Acceptance:** Display fully functional, firmware stable

#### 8. Encoder and Control Test

☐ **8.1** Test main encoder (frequency tuning):
   - Rotate slowly - each detent should change frequency
   - Rotate fast - should tune smoothly
   - No skipped steps
   - No erratic jumps

☐ **8.2** Test encoder button:
   - Short press - function works (varies by firmware)
   - Long press - function works
   - Consistent response

☐ **8.3** If multi-encoder setup:
   - Test each encoder independently
   - Verify no cross-talk between encoders

**Acceptance:** Encoders smooth, responsive, no skipped steps

**⚠️ Encoder Issues:** If skipping or erratic, could be:
- Loose knob (remove and reseat)
- Poor solder joints on encoder pins
- Encoder itself failing (common on cheap encoders)
- Firmware bug (update firmware)

#### 9. Receive Test

☐ **9.1** Tune to 14.074 MHz (FT8 watering hole)
☐ **9.2** Connect dummy load or antenna
☐ **9.3** Set to USB mode
☐ **9.4** Listen for signals or noise
☐ **9.5** Check S-meter response (if present)
☐ **9.6** Test on multiple bands:
   - 40m (7 MHz)
   - 20m (14 MHz)
   - 17m (18 MHz)
   - 15m (21 MHz)

**Acceptance:** Receives on all bands, audio clean

**Note:** (TR)uSDX is SDR, so receiver should be clean with no spurs in passband. If hearing birdies or heterodynes, may indicate:
- Firmware issue
- Clock instability
- Inadequate shielding

#### 10. Transmit Test (Critical - QRP Requires Good SWR)

☐ **10.1** Connect 50Ω dummy load
☐ **10.2** Connect SWR meter between radio and dummy load (or use NanoVNA)
☐ **10.3** Set power to 5W (or lower for initial test - recommend 3W)
☐ **10.4** Set to USB, 14.200 MHz
☐ **10.5** Key transmit (CW key, PTT button, or via software):
   - Observe power output on meter
   - Check SWR (should be <1.5:1 with good dummy load)
   - Feel PA transistor area for heat (should warm up but not burning hot)
   - Listen for audio artifacts (clicks, pops - indicate PA issue)

☐ **10.6** Transmit for 10 seconds:
   - Power should be steady (3-5W depending on setting)
   - SWR should remain low
   - No shutdowns or errors
   - PA area gets warm but not too hot to touch

☐ **10.7** Test on multiple bands:
   - 40m: Check SWR and power
   - 20m: Check SWR and power
   - Check power output consistent across bands

**Acceptance:**
- Power output 3-5W (within 20% of setting)
- SWR <1.5:1 with dummy load
- No overheating
- Stable operation

**⚠️ Low power output (<3W on 5W setting):**
- Check battery/power supply voltage (must be >12.5V)
- PA transistors may be failing
- Poor solder joints on PA section
- Incorrect firmware settings

**⚠️ High SWR with dummy load (>2:1):**
- Check dummy load with analyzer
- Verify antenna connector solder joints
- Check SWR meter calibration
- May indicate PA issue

**⚠️ Excessive heat:**
- PA transistors should get warm, not burning hot
- If too hot to touch (>60°C), reduce power or check:
  - Heatsink properly attached
  - Thermal paste present
  - Adequate ventilation
  - PA bias correct (advanced - requires schematic)

#### 11. Thermal Test (Optional but Recommended)

☐ **11.1** After 10-second transmit test:
   - Use IR thermometer or thermal camera
   - Measure PA transistor temperature
   - Measure voltage regulator temperature
   - Note hottest components

☐ **11.2** Record temperatures:
   - PA transistors: Should be <60°C after 10s at 5W
   - Voltage regulator: Should be <50°C
   - Other components: Should be <40°C

**Acceptance:** All temperatures within reasonable ranges

**🔧 If excessive heat:**
- Add heatsinks to PA transistors (many kits omit these)
- Improve ventilation (add holes to case)
- Add thermal paste between transistor and heatsink
- Reduce power setting (3W is still very usable)

### C. Documentation (2 minutes)

☐ **12.1** Record in maintenance log:
   - Date performed
   - Performed by
   - Firmware version noted
   - Power output measured (each band)
   - SWR readings
   - Any issues found
   - Temperature measurements (if taken)
   - Result: PASS / FAIL / ISSUES

☐ **12.2** Update tracking spreadsheet:
   - Set "Last Performed" date
   - Add notes to Performance Log
   - Track power output over time (degradation indicates PA wear)

☐ **12.3** Create baseline (if first inspection):
   - Record power output on each band
   - Record idle current draw
   - Take photos of PCB (for future reference)
   - Note firmware version

---

## Acceptance Criteria

**PASS if ALL of the following:**
- ✅ Encoders tight and responsive
- ✅ Display clear and functional
- ✅ All connectors secure (especially power and antenna)
- ✅ Solder joints intact (no visible cracks or cold joints)
- ✅ Powers up normally, stable operation
- ✅ Receives on all bands
- ✅ Transmits 3-5W on all bands
- ✅ SWR <1.5:1 with dummy load
- ✅ PA temperature <60°C after brief transmit
- ✅ No smoke, burning smell, or unusual behavior

**FAIL if ANY of the following:**
- ❌ Loose encoder knobs
- ❌ Cracked solder joints (especially PA or power connector)
- ❌ Cannot transmit or power <2W
- ❌ High SWR with dummy load (>2:1)
- ❌ Excessive PA heat (>70°C)
- ❌ Display not working
- ❌ Unstable operation (crashes, resets)
- ❌ Damaged components visible

---

## Troubleshooting

### Issue: Loose Encoder Knob

**Symptoms:** Encoder knob wobbles or falls off

**This is extremely common on (TR)uSDX builds.**

**Fix:**
1. Remove knob (pull straight off)
2. Clean encoder shaft with isopropyl alcohol
3. Clean inside of knob
4. Press knob firmly back on (may need significant force)
5. Optional: Add tiny drop of Loctite 222 (removable threadlock) to shaft before reinstalling

**Better fix:**
1. Replace with D-shaft knob and setscrew (if encoder has D-shaft)
2. Or drill small hole in side of knob for setscrew
3. Use 1.5mm setscrew to secure

**Prevention:** Check tightness monthly, especially after transport

---

### Issue: Low Power Output

**Symptoms:** Transmits <3W when set to 5W

**Diagnosis:**

1. **Check power supply voltage:**
   - Measure at radio connector
   - Should be 13.8V, minimum 12.5V
   - Voltage sag during transmit indicates inadequate supply

2. **Check PA transistor solder joints:**
   - Inspect with magnifying glass
   - Reflow if dull or cracked

3. **Verify firmware settings:**
   - Some versions have drive level settings
   - Check PWM settings in menu
   - Update to latest firmware

4. **Test PA transistors:**
   - Advanced: Requires oscilloscope to check waveforms
   - Or replace PA transistors (BS170 or similar - $1 each)

**Common causes:**
- Voltage sag (use beefier power supply)
- Failed PA transistor (replace)
- Cold solder joint (reflow)
- Firmware misconfiguration

---

### Issue: High SWR with Dummy Load

**Symptoms:** SWR >2:1 when transmitting into known-good 50Ω dummy load

**Diagnosis:**

1. **Verify dummy load:**
   - Test with NanoVNA (should be 50Ω ±5Ω)
   - Try different dummy load

2. **Check antenna connector:**
   - Inspect solder joints with magnifying glass
   - Look for cracks around SMA/BNC mounting
   - Reflow if necessary

3. **Test with different patch cable:**
   - Cable may be bad

4. **Check PA section:**
   - Visually inspect for damaged components
   - May need oscilloscope to verify PA waveform

**If internal issue:** May need experienced builder to diagnose/repair

---

### Issue: Encoder Skipping Steps

**Symptoms:** Rotating encoder doesn't consistently change frequency

**Diagnosis:**

1. **Check knob tightness:** Loose knob causes this - reseat knob

2. **Check encoder solder joints:**
   - Remove case
   - Inspect encoder pins with magnifying glass
   - Reflow all 5 pins (common kit build issue)

3. **Test encoder electrically:**
   - Advanced: Use multimeter in continuity mode
   - Rotate encoder, should hear consistent beeps on each detent

4. **Try different encoder:**
   - Cheap encoders fail frequently
   - Upgrade to better quality encoder (Bourns, Alps)

5. **Update firmware:**
   - Some firmware versions have encoder debounce issues

---

### Issue: No Display

**Symptoms:** Radio powers on but display blank

**Diagnosis:**

1. **Check display connector:**
   - Most use I2C ribbon cable or header pins
   - Reseat connection

2. **Check solder joints:**
   - Display header pins often poorly soldered in kits
   - Reflow pins

3. **Check display power:**
   - Measure voltage at display VCC pin (should be 3.3V or 5V depending on display)
   - If no voltage, voltage regulator may have failed

4. **Test display:**
   - If experienced: Test display on different I2C device (Arduino, etc.)
   - Displays do fail - replace if bad (~$5-10)

---

### Issue: Radio Crashes or Resets

**Symptoms:** Random resets, firmware hangs, erratic behavior

**Common causes:**

1. **Inadequate power supply:**
   - Current sag during transmit causes microcontroller reset
   - Use supply with at least 2A capability
   - Add bulk capacitance (1000µF) at power input if not present

2. **Firmware bug:**
   - Update to latest stable firmware
   - Check GitHub issues for known bugs

3. **SD card issues (if used):**
   - Corrupted SD card causes crashes
   - Try different SD card
   - Format FAT32

4. **Overheating microcontroller:**
   - Check ventilation
   - Add heatsink to MCU if runs hot

---

### Issue: PA Overheating

**Symptoms:** PA transistors get too hot to touch (>70°C)

**Immediate action:** Reduce power to 3W or less

**Long-term fixes:**

1. **Add heatsinks:**
   - Many kit builds omit PA heatsinks
   - Add small TO-92 heatsinks (~$1 for pack)
   - Use thermal adhesive or thermal paste

2. **Improve case ventilation:**
   - Drill ventilation holes near PA section
   - Ensure case not blocking airflow

3. **Check PA bias:**
   - Advanced: Requires oscilloscope and schematic knowledge
   - Incorrect bias causes excess heat

4. **Operate at lower power:**
   - 3W is 99% as effective as 5W for QRP work
   - Reduces heat significantly

---

## Next Maintenance

**Next monthly:** 30 days from today
**Before each portable activation:** Quick visual check (encoders, connectors)
**Quarterly:** Firmware update check, detailed solder joint inspection
**Annually:** Full disassembly, cleaning, solder joint reflow if needed

---

## (TR)uSDX Specific Notes

### Kit Build Considerations

**Common kit build issues to monitor:**

1. **Cold solder joints** - Most common kit issue
   - PA transistors (low power output)
   - Power connector (intermittent power)
   - Encoder pins (erratic tuning)
   - Display header (no display or flickering)

2. **Incorrect component values** - If built from generic parts
   - Double-check resistors in PA section
   - Verify filter component values

3. **Missing components** - Some builders skip "optional" parts
   - Input filtering capacitors (causes instability)
   - PA heatsinks (causes overheating)
   - SD card socket (if not using SD features)

### Firmware Management

**Check for updates quarterly:**
- GitHub: Search for "(TR)uSDX firmware"
- Updates often fix bugs, add features, improve stability
- Always read changelog before updating
- Backup settings if possible before update

**Update process (typical):**
1. Download latest firmware .hex or .bin
2. Connect via USB (if supported) or use ICSP programmer
3. Flash new firmware
4. Verify operation
5. Recalibrate if needed

### Portable/POTA/SOTA Use

**Before each activation:**
- ☐ Check encoder knobs tight
- ☐ Verify firmware stable (don't update right before activation!)
- ☐ Test transmit into dummy load (verify 5W output)
- ☐ Check battery voltage if battery-powered
- ☐ Pack spare encoder knob (they fall off!)

**After each activation:**
- ☐ Inspect for damage from transport
- ☐ Check solder joints if subjected to rough handling
- ☐ Clean connector if used in dusty/dirty environment
- ☐ Let fully cool before packing (prevent condensation)

### Power Supply Requirements

**Critical for (TR)uSDX:**
- **Voltage:** 12-13.8V (do not exceed 14V)
- **Current:** 2A minimum (transmit peaks can hit 1.5A)
- **Regulation:** Must be well-regulated (voltage sag causes resets)
- **Filtering:** Low noise (QRP receivers are sensitive)

**Recommended supplies:**
- Bench supply with current limiting
- LiFePO4 battery (13.2V nominal, excellent for QRP)
- Quality SMPS with clean output
- **Avoid:** Cheap wall warts, inadequate batteries

### Band-Specific Considerations

**(TR)uSDX typically covers:**
- 80m (may be marginal on some builds)
- 40m (best performance usually)
- 30m
- 20m (excellent)
- 17m
- 15m
- 12m
- 10m (check PA temperature - runs hotter on higher bands)

**Monitor power output by band:**
- Should be relatively consistent (±20%)
- If one band much lower, may indicate:
  - Bandpass filter issue
  - PA problem on that band
  - Antenna connector issue affecting higher/lower frequencies

### Known (TR)uSDX Issues to Watch

Based on community reports:

1. **Encoder reliability** - #1 issue, knobs fall off
2. **PA thermal management** - Runs hot without heatsinks
3. **Firmware stability** - Varies by version, stay updated
4. **OLED burn-in** - Enable screen saver if available
5. **Power connector** - Often poorly soldered in kits
6. **RX/TX switching** - Some builds have slow TR switching (clicks)

---

## Modifications and Upgrades

**Common (TR)uSDX mods (advanced):**

1. **Add PA heatsinks** - Highly recommended
2. **Upgrade encoders** - Use better quality (Alps, Bourns)
3. **Add cooling fan** - For sustained digital modes
4. **Improve case** - Better RF shielding, ventilation
5. **Add external SWR meter** - QRP needs accurate SWR
6. **Battery operation** - Add LiFePO4 battery pack
7. **Add CW filter** - Improve CW reception (some builds)

**Document all modifications** in your maintenance log!

---

## Related MRCs

- **[MRC-TRUSDX-002](MRC-TRUSDX-002-quarterly-maintenance.md)** - Quarterly detailed solder joint inspection and firmware update (TBD)
- **[MRC-TRUSDX-003](MRC-TRUSDX-003-annual-maintenance.md)** - Annual full reflow and calibration (TBD)

## Related Failure Modes

- **[PA Transistor Failure](failure-modes/pa-transistor-failure.md)** - Common on inadequately cooled builds (TBD)
- **[Encoder Failure](failure-modes/encoder-failure.md)** - Mechanical wear, especially cheap encoders (TBD)

---

## Resources

### Firmware Sources
- GitHub: Search "(TR)uSDX firmware"
- Groups.io: (TR)uSDX group
- QRZ forums: (TR)uSDX threads

### Schematic and Documentation
- Original uSDX design docs
- (TR)uSDX variations documentation
- PE1NNZ documentation (original designer)

### Parts Sources
- PA transistors (BS170): Mouser, Digi-Key, eBay
- Encoders: Amazon, AliExpress (upgrade to quality brand)
- OLEDs: Amazon, AliExpress
- Heatsinks (TO-92): Amazon, eBay

### Community Support
- Groups.io (TR)uSDX group
- QRZ forums
- Reddit r/amateurradio
- YouTube (many build videos)

---

## Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-01-15 | Initial release | W5EGO |

---

**73 and enjoy your QRP adventures!**

**Remember:** The (TR)uSDX is a fantastic little radio, but kit builds need love. Check those encoder knobs, keep an eye on those solder joints, and don't let that PA overheat!
