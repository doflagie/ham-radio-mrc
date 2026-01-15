# MRC-IC7300-003: Annual Internal Cleaning

**Equipment:** Icom IC-7300
**Component:** Complete Radio (Internal)
**Task:** Annual Internal Cleaning and Inspection
**Interval:** Annual (every 365 days / 12 months)
**Estimated Time:** 60-90 minutes
**Skill Level:** Advanced
**Last Updated:** January 2026

---

## Purpose

Deep internal maintenance to prevent failures and extend radio life. This MRC requires opening the case - only perform if comfortable with internal work.

**This maintenance prevents:**
- Catastrophic overheating from dust-clogged heatsinks
- Component failure from dust accumulation
- Fan seizure (causes immediate overheat shutdown)
- Solder joint failures (thermal stress from poor cooling)
- Premature component aging

**When internal cleaning is CRITICAL:**
- Dusty environments (desert, farm, workshop, garage shack)
- High-duty-cycle operation (contesting, digital modes 24/7)
- Radio in continuous use (>4 hours/day average)
- Visible dust in vents even after quarterly external cleaning

**When internal cleaning can be extended:**
- Clean environment (climate-controlled home shack)
- Light use (<2 hours/day)
- Low-power operation only (<50W)
- External cleaning keeps vents clear

---

## ⚠️ WARNING - Advanced Maintenance

**This MRC requires:**
- Opening radio case (13 screws)
- Working around live circuitry when powered (display check)
- Understanding of ESD precautions
- Comfort with internal electronics work

**If you are NOT comfortable:**
- Have qualified technician perform this MRC ($50-100 labor)
- Or use external cleaning only (quarterly MRC-IC7300-002)
- Never force anything or work on live circuits without knowledge

**Warranty considerations:**
- Opening case may void warranty if still under warranty
- Check warranty status before proceeding
- If under warranty, have Icom dealer perform cleaning

**You assume all risk.** These instructions are provided as-is. The author is not responsible for damage to equipment or injury.

---

## Tools Required

- ☐ Phillips screwdriver #2 (for case screws)
- ☐ Phillips screwdriver #1 (for small screws)
- ☐ Anti-static wrist strap (mandatory - ESD protection)
- ☐ Compressed air can (electronics-safe, 2-3 cans)
- ☐ Flashlight or headlamp (hands-free best)
- ☐ Soft brushes (anti-static preferred)
  - 1" wide brush for heatsinks
  - Small detail brush for tight areas
- ☐ Microfiber cloths (3-4)
- ☐ Isopropyl alcohol 91% or higher
- ☐ Cotton swabs
- ☐ Magnifying glass or loupe (for solder joint inspection)
- ☐ Camera or phone (for reference photos during disassembly)
- ☐ Small containers (for organizing screws)
- ☐ Dummy load (for post-maintenance test)

**Optional:**
- ☐ Thermal camera or IR thermometer (check hot spots)
- ☐ Multimeter (voltage checks if troubleshooting)
- ☐ Shop vacuum with brush attachment (for initial dust removal)

---

## Parts/Materials

- Anti-static wrist strap - $8-12
- Compressed air (2-3 cans) - $15
- Isopropyl alcohol - $5
- Anti-static brushes - $10-15
- Thermal paste (if replacing fan or reseating heatsink) - $8

**Optional replacement parts to have on hand:**
- Replacement fan (80mm, 12V) - $15-25
- Replacement encoder (if showing wear) - $20-30

**Total investment:** $40-60 for tools/supplies

---

## Safety Notes

- ⚠️ **UNPLUG POWER BEFORE OPENING CASE** (never work on powered radio with case open except display check)
- ⚠️ **Wear anti-static wrist strap at all times** (ESD can damage components)
- ⚠️ **Clip wrist strap to unpainted metal on radio chassis** (not to case screws)
- ⚠️ **Work on non-conductive surface** (wood table, rubber mat - NOT metal bench)
- ⚠️ **Take photos before disconnecting anything**
- ⚠️ **Label all screws and locations** (different lengths, don't mix up)
- ⚠️ **Never touch components or circuit board traces** (handle boards by edges only)
- ⚠️ **Compressed air: Short bursts, hold can upright**
- ⚠️ **Hold fan blades still when using compressed air**
- ⚠️ **Do not spray compressed air directly at electrolytic capacitors** (can damage seals)
- ⚠️ **Work in well-ventilated area**
- ⚠️ **Keep food and drinks far away**

**Grounding:**
- Clip wrist strap to radio chassis (bare metal inside case)
- Touch ground frequently
- Discharge yourself before touching boards

---

## Procedure

### A. Preparation (10 minutes)

#### 1. Workspace Setup

☐ **1.1** Choose clean, well-lit workspace:
   - Wood table or bench (non-conductive)
   - Good overhead lighting
   - Room to lay out parts

☐ **1.2** Set up anti-static protection:
   - Anti-static mat (or large microfiber cloth)
   - Wrist strap ready
   - Ground point available

☐ **1.3** Organize supplies:
   - Tools within reach
   - Small containers for screws (labeled: "top", "bottom", "side")
   - Camera ready

☐ **1.4** Clear area of metal objects, liquids, clutter

#### 2. Radio Preparation

☐ **2.1** Turn off radio
☐ **2.2** Disconnect ALL cables:
   - DC power
   - Antennas
   - USB
   - CAT
   - Microphone
   - ACC (if used)

☐ **2.3** Move to workspace
☐ **2.4** Let sit 30 minutes (capacitor discharge, cool down)
☐ **2.5** Take "before" photos:
   - Front view
   - Rear view
   - Top view
   - Each connector (for reassembly reference)

### B. Disassembly (15 minutes)

#### 3. Case Removal

**⚠️ From this point: WEAR ANTI-STATIC WRIST STRAP**

☐ **3.1** Attach wrist strap (not connected yet - no ground point until case open)

☐ **3.2** Place radio face down on soft cloth (protect display)

☐ **3.3** Remove bottom cover screws:
   - **13 Phillips screws** total on bottom
   - Organize by location (take photo of screw pattern first)
   - **Note:** Some screws different lengths - don't mix up!
     - 4 corner screws: Long
     - Center screws: Medium
     - Handle screws (if present): Short

☐ **3.4** Lift bottom cover carefully:
   - May stick slightly (adhesive gasket)
   - Don't force - work edges gently
   - Set aside on clean surface

☐ **3.5** **NOW connect wrist strap to chassis** (clip to bare metal frame inside)

☐ **3.6** Take photo of internal layout (reference for reassembly)

**What you should see:**
- Main RF board (largest board)
- Power supply section (left side, large transformer)
- Fan and heatsink (rear, aluminum fins)
- Speaker (front right)
- Display cable (ribbon cable from front panel)

#### 4. Initial Internal Inspection (Before Cleaning)

☐ **4.1** Visual inspection without touching:
   - Overall dust level (light / moderate / heavy)
   - Heatsink condition (clean / dusty / caked)
   - Fan blades (clean / dusty)
   - Circuit boards (any discoloration? burn marks?)
   - Capacitors (bulging tops? leaking?)
   - Solder joints on power connectors (cracks? cold joints?)

☐ **4.2** Document findings:
   - Take photos of dusty areas
   - Note any components of concern
   - Record for comparison after cleaning

☐ **4.3** Smell test:
   - Any burned component smell? (sweet, acrid)
   - Any ozone smell? (sharp, metallic - indicates arcing)
   - Should smell like clean electronics or dust

**Red flags (stop and seek professional help):**
- Bulging capacitors
- Burn marks on boards
- Cracked solder joints on power section
- Loose components
- Corrosion (green/white deposits)

### C. Internal Cleaning (30 minutes)

#### 5. Dust Removal - Phase 1 (Loose Dust)

**⚠️ Do this outdoors or in garage - creates dust cloud**

☐ **5.1** Take radio outside (extension cord for wrist strap ground if needed, or disconnect strap briefly)

☐ **5.2** Use compressed air to blow out loose dust:
   - Start at rear, blow toward front (dust exits front)
   - Short bursts (prevent propellant spray)
   - Hold can upright always
   - Keep 6-12" distance from boards
   - **Hold fan blades still** (insert brush or finger through vent)

☐ **5.3** Work systematically:
   - Heatsink fins (blow from multiple angles)
   - Fan area (both sides of fan)
   - Power supply area (transformer, filter caps)
   - RF board (gentle - don't blow directly at components)
   - Corners and edges

☐ **5.4** Blow out vents from inside:
   - Rear vents
   - Side vents
   - Front panel vents (around display)

☐ **5.5** Let dust settle 5 minutes, return to workspace

#### 6. Heatsink and Fan Deep Cleaning

☐ **6.1** Reconnect wrist strap (back at workbench)

☐ **6.2** Fan removal (if accessible and dirty):
   - **Note:** IC-7300 fan is accessed from outside (rear panel)
   - Unplug fan connector from main board (take photo first!)
   - Remove 4 screws holding fan to heatsink
   - Carefully lift fan out
   - **Do not damage wires**

☐ **6.3** Clean heatsink fins:
   - Use soft brush to scrub between fins
   - Brush perpendicular to fins
   - Work brush in and out to loosen compacted dust
   - Follow with compressed air
   - Repeat until fins clean and airflow path clear

☐ **6.4** Clean fan:
   - Hold blades still
   - Brush each blade (both sides)
   - Clean hub area
   - Compressed air blow-off
   - Inspect bearing (spin fan by hand - should spin freely and quietly)
   - If grinding or rough: Replace fan ($15-25)

☐ **6.5** Clean fan mounting area:
   - Wipe with microfiber cloth
   - Remove any dust or debris
   - Check fan screws (should have vibration-dampening washers)

☐ **6.6** Reinstall fan:
   - Align mounting holes
   - Install 4 screws (don't overtighten - can warp fan frame)
   - Reconnect fan connector to main board
   - Verify correct orientation (airflow arrow points out of case)

**Acceptance:** Heatsink fins clear, fan clean, fan spins freely

#### 7. Circuit Board Cleaning

**⚠️ Gentle cleaning only - do not scrub or apply pressure**

☐ **7.1** Main RF board:
   - Use soft brush to gently remove dust
   - Brush along board surface (don't push components)
   - Compressed air follow-up (6-12" distance)
   - Avoid blowing directly at connectors

☐ **7.2** Power supply section:
   - Brush transformer and filter capacitors
   - Compressed air on heatsinks
   - Clean around power connectors
   - **Do not touch high-voltage capacitors** (even with power off)

☐ **7.3** Front panel board (under display):
   - Very gentle brushing
   - Light compressed air only
   - Avoid touching display cable

☐ **7.4** Connectors and cables:
   - Compressed air around all connectors
   - Check for dust in ribbon cable connectors
   - Don't disconnect unless necessary

**Acceptance:** Boards visibly clean, no loose dust, all connectors clean

#### 8. Inspection for Issues

☐ **8.1** Solder joint inspection (use magnifying glass):
   - Power connector solder joints (look for cracks)
   - Voltage regulator heatsink mounting
   - Large component leads (capacitors, transformers)
   - Any previously repaired areas

☐ **8.2** Component inspection:
   - Capacitors: No bulging, no leaking
   - Resistors: No discoloration (burn marks)
   - Connectors: Tight, no bent pins
   - Wires: No fraying, good insulation

☐ **8.3** Encoder inspection:
   - Locate VFO encoder on main board
   - Check solder joints (encoder failure often from cracked solder)
   - Check if encoder loose on board (wiggle test - should be solid)
   - If loose: Needs reflow soldering (professional repair)

☐ **8.4** Document any findings:
   - Take photos of any issues
   - Note for future monitoring
   - If serious issues found: Stop, seek professional help

#### 9. Final Internal Cleaning

☐ **9.1** Final compressed air pass:
   - All areas one more time
   - Blow any dislodged dust out of case

☐ **9.2** Wipe internal case:
   - Damp cloth (isopropyl alcohol) on inside of bottom cover
   - Wipe chassis frame
   - Remove any dust or grime

☐ **9.3** Check for loose screws or parts:
   - Visually scan entire internal
   - No loose hardware
   - No disconnected wires

### D. Reassembly (10 minutes)

#### 10. Case Reinstallation

☐ **10.1** Final internal inspection:
   - All boards clean
   - All connectors seated
   - Fan connected
   - No tools or parts left inside (check!)
   - No loose screws

☐ **10.2** Position bottom cover:
   - Align with case
   - Check gasket (if present) not pinched

☐ **10.3** Install screws:
   - Start all screws finger-tight
   - Tighten in star pattern (prevents warping)
   - Don't overtighten (strip threads)
   - Verify all 13 screws installed

☐ **10.4** Remove wrist strap

☐ **10.5** Turn radio over (upright position)

☐ **10.6** External wipe-down:
   - Clean any fingerprints
   - Check all knobs secure
   - Inspect for any damage

### E. Testing (15 minutes)

#### 11. Power-Up and Function Test

☐ **11.1** Reconnect DC power only (no other cables yet)

☐ **11.2** Power on:
   - Should boot normally
   - Display should light up
   - Listen for fan (should be very quiet at idle)

☐ **11.3** Basic function check:
   - VFO encoder: Rotate (should work normally)
   - All knobs: Test operation
   - All buttons: Press each one
   - Display: Check brightness, no defects

☐ **11.4** Fan test:
   - Listen for normal operation (should be quieter than before)
   - Should run very quietly at idle
   - No grinding, rattling, or unusual sounds

☐ **11.5** If all OK: Power off

#### 12. Full Function Test

☐ **12.1** Reconnect all cables:
   - Antennas or dummy load
   - USB (if used)
   - Microphone
   - Other accessories

☐ **12.2** Power on, full test:
   - Receive: Tune to active band, listen for signals
   - Audio: Test AF gain, verify normal audio
   - VFO: Test throughout tuning range
   - Band switching: Test all bands

☐ **12.3** Transmit test (dummy load):
   - 50W power setting
   - Key for 30 seconds
   - Observe power output (should be normal)
   - Monitor SWR (should be normal)
   - **Listen for fan** (should ramp up, run smoothly)

☐ **12.4** Thermal test:
   - Transmit for 5 minutes at 50W (dummy load)
   - Fan should run steadily
   - Radio should not overheat (no shutdown)
   - After 5 minutes, should not be uncomfortably hot to touch

☐ **12.5** Cool-down test:
   - Stop transmitting
   - Fan should continue for 2-3 minutes (normal)
   - Fan should slow down as radio cools
   - Fan may stop when fully cool (temperature-dependent)

**Acceptance:** All functions normal, fan operates correctly, no overheating

#### 13. Documentation

☐ **13.1** Record in maintenance log:
   - Date performed
   - Performed by (callsign + certification if applicable)
   - Tasks completed:
     - Case opened
     - Internal cleaning performed
     - Dust level found: Light / Moderate / Heavy
     - Heatsink/fan cleaned
     - Solder joints inspected
   - Any issues discovered (encoder wear, fan noise, etc.)
   - Test results: PASS / FAIL
   - Time taken (for future reference)

☐ **13.2** Update tracking spreadsheet:
   - Set "Last Performed" date to today
   - Status auto-updates to "OK"
   - Next due auto-calculates (365 days)
   - Add detailed notes to Performance Log

☐ **13.3** Take "after" photos:
   - Compare to "before" photos
   - Document improvement
   - Keep for records

☐ **13.4** Schedule next annual cleaning:
   - Add to calendar (12 months from now)
   - Good times: January (new year), before Field Day, before contest season

---

## Acceptance Criteria

**PASS if ALL of the following:**
- ✅ Case opened and closed without damage
- ✅ All internal areas cleaned (heatsink, fan, boards)
- ✅ Fan runs quietly and smoothly
- ✅ All components inspected, no issues found
- ✅ All screws reinstalled (count: 13)
- ✅ Radio powers on normally
- ✅ All functions operate correctly
- ✅ Transmit test: 50W output for 5 minutes without overheating
- ✅ Fan operation normal (ramps up during transmit, quiet)
- ✅ No unusual sounds, smells, or behavior

**FAIL if ANY of the following:**
- ❌ Radio doesn't power on after reassembly
- ❌ Missing screws or parts left over
- ❌ Fan not running or grinding noise
- ❌ Overheating during transmit test
- ❌ Any function not working correctly
- ❌ Display damaged or not working
- ❌ Damage to boards or components

---

## Troubleshooting

### Issue: Radio Won't Power On After Reassembly

**Possible causes:**
1. Fan connector not reseated (safety interlock)
2. Ribbon cable to display disturbed
3. Internal connector dislodged during cleaning
4. Screw overtightened (shorts board to case)

**Diagnosis:**
1. Remove power, wait 5 minutes
2. Reopen case
3. Check all connectors visually
4. Reseat fan connector
5. Check display ribbon cable
6. Try power-on with case off (careful - live circuits)

If still not working: Professional repair needed

---

### Issue: Fan Not Running After Cleaning

**Possible causes:**
1. Fan connector not connected
2. Fan damaged during cleaning
3. Fan bearing seized from age

**Diagnosis:**
1. Check fan connector seated on main board
2. Try spinning fan by hand (should spin freely)
3. Check fan power setting in menu (Auto mode?)

**Fix:** If fan damaged, replace before operating at high power

---

### Issue: Radio Overheats During Transmit

**Possible causes:**
1. Fan not running (see above)
2. Heatsink not cleaned well enough
3. Thermal paste dried out (unlikely but possible)

**Actions:**
1. Verify fan runs during transmit
2. Reopen case, re-clean heatsink (may have missed compacted dust)
3. If still overheating: Professional service (thermal paste replacement)

---

### Issue: Unusual Noise After Cleaning

**Possible causes:**
1. Fan bearing damaged (compressed air overspeed)
2. Loose screw inside case
3. Wire touching fan blades

**Actions:**
1. Identify noise source (fan? boards? front panel?)
2. Reopen case, inspect
3. Check fan for damage (replace if grinding)
4. Check for loose parts
5. Secure any loose wires

---

### Issue: VFO Encoder Skipping Steps (Found During Inspection)

**This is normal wear, not caused by cleaning**

**Actions:**
1. See [encoder-failure.md](failure-modes/encoder-failure.md)
2. Apply Deoxit (may extend life 6-12 months)
3. Order replacement encoder
4. Install when failure worsens

---

## When to Perform This MRC

### Mandatory:
- **Annual** if normal use, clean environment
- **Semi-annual** (every 6 months) if:
  - Dusty environment
  - High-duty-cycle operation (>4 hours/day)
  - Contesting or digital modes 24/7

### Optional/As-Needed:
- Fan becomes noisy (bearing failure)
- Radio overheating (despite external cleaning)
- After major spill or environmental exposure
- Before/after long-term storage

### Skip This Year If:
- Radio rarely used (<2 hours/week)
- Last internal cleaning found very little dust
- External cleaning (quarterly) keeps vents clear

---

## Next Maintenance

After completing this MRC:

**Immediate:**
- Resume normal operating schedule
- Monitor for any issues from cleaning

**30 days:** Monthly inspection → [MRC-IC7300-001](MRC-IC7300-001-monthly-inspection.md)

**90 days:** Quarterly cleaning → [MRC-IC7300-002](MRC-IC7300-002-quarterly-cleaning.md)

**365 days (12 months):** Next annual internal cleaning (this MRC)

---

## Related MRCs

- **[MRC-IC7300-001](MRC-IC7300-001-monthly-inspection.md)** - Monthly Inspection
- **[MRC-IC7300-002](MRC-IC7300-002-quarterly-cleaning.md)** - Quarterly Cleaning

## Related Failure Modes

- **[Encoder Failure](failure-modes/encoder-failure.md)** - Often found during internal inspection

---

## Advanced: Thermal Performance Measurement

**Optional but recommended:**

If you have thermal camera or IR thermometer:

☐ **Before cleaning:**
- Transmit 100W for 5 minutes (dummy load)
- Measure heatsink temperature
- Record (typical: 60-80°C)

☐ **After cleaning:**
- Same test (100W, 5 minutes)
- Measure heatsink temperature
- Compare (should be 5-15°C cooler)

**Good cleaning = noticeable temperature drop**

---

## Revision History

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | 2026-01-15 | Initial release | W5EGO |

---

**73 and keep your radio running cool!**

**Remember:** When in doubt, seek professional help. These instructions are guidelines - you assume all risk.
