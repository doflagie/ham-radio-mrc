# Ham Radio Maintenance Requirement Cards (MRC) Repository

Community-maintained preventive maintenance procedures for amateur radio equipment.

## Mission

**Prevent equipment failures through documented preventive maintenance.**

> "Failure points usually imply lack of maintenance." - W5EGO

Most amateur radio equipment failures are preventable with proper maintenance. This repository aggregates community knowledge about:
- Equipment-specific maintenance procedures
- Common failure modes and prevention
- Maintenance intervals backed by real-world experience
- Time-tested troubleshooting techniques

## What Are MRCs?

**Maintenance Requirement Cards (MRCs)** are structured preventive maintenance procedures adapted from the U.S. Navy's OPNAV 4790 system. Each MRC documents:
- **What** to check/maintain
- **How** to perform the task (step-by-step)
- **When** to do it (interval)
- **How long** it takes
- **What tools** are needed
- **Common failure modes** to watch for

## Quick Start

### Find Your Equipment

Browse by category:
- **[Transceivers](transceivers/)** - HF/VHF/UHF radios
- **[Antennas](antennas/)** - Antenna systems and supports
- **[Power Systems](power-systems/)** - Batteries, power supplies, solar
- **[Test Equipment](test-equipment/)** - Analyzers, meters, calibration
- **[Portable Stations](portable-stations/)** - Go-kits, POTA/SOTA setups

### Example: Icom IC-7300

**Monthly** (15 min): [MRC-IC7300-001](transceivers/icom/ic-7300/MRC-IC7300-001-monthly-inspection.md)
- Dust external surfaces
- Check knobs/controls for looseness
- Test encoder response
- Inspect connectors

**Quarterly** (30 min): [MRC-IC7300-002](transceivers/icom/ic-7300/MRC-IC7300-002-quarterly-cleaning.md)
- Deep exterior cleaning
- Deoxit on controls
- Fan and vent cleaning
- Connector maintenance

**Annual** (60-90 min): [MRC-IC7300-003](transceivers/icom/ic-7300/MRC-IC7300-003-annual-internal-cleaning.md)
- Internal case cleaning
- Heatsink/fan deep clean
- Solder joint inspection
- Encoder inspection (common failure point)

## Using This Repository

### For Operators

1. **Find your equipment** in the directory structure
2. **Import into Google Sheets** - Use templates in `/templates`
3. **Set up tracking** - See [MRC_GOOGLE_SHEETS_SETUP.md](../MRC_GOOGLE_SHEETS_SETUP.md)
4. **Follow the schedule** - Perform maintenance on time
5. **Log results** - Track what you find (builds historical data)

### For Contributors

**Have equipment experience? Contribute!**

We need:
- New equipment MRCs (your favorite radio)
- Failure mode documentation (what breaks, how to prevent)
- Maintenance interval refinements (real-world data)
- Photos and diagrams
- Translations

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to help.

## Repository Structure

```
ham-radio-mrc/
├── transceivers/
│   ├── icom/
│   │   ├── ic-7300/
│   │   │   ├── MRC-IC7300-001-monthly-inspection.md
│   │   │   ├── MRC-IC7300-002-quarterly-cleaning.md
│   │   │   ├── MRC-IC7300-003-annual-internal-cleaning.md
│   │   │   └── failure-modes/
│   │   │       └── encoder-failure.md
│   │   ├── ic-705/
│   │   └── ic-9700/
│   ├── yaesu/
│   │   ├── ft-891/
│   │   └── ft-991a/
│   ├── xiegu/
│   │   ├── g90/
│   │   └── x6100/
│   ├── qrp/
│   │   └── (tr)usdx/
│   └── elecraft/
├── antennas/
├── power-systems/
├── test-equipment/
├── portable-stations/
└── templates/
    ├── MRC-template.md
    ├── failure-mode-template.md
    └── google-sheets/
```

## Maintenance Philosophy

### Navy "None of My Gear" Culture

In the U.S. Navy, maintenance techs tracked their equipment on a visual board. When someone asked "What's up?", the best answer was **"None of my gear!"** - meaning all equipment operational, all maintenance current.

**This is the goal.**

### Three-Tier System

1. **MRC Cards** - Step-by-step procedures (this repository)
2. **Visual Board** - Team coordination (plexiglass + dry erase)
3. **Tracking Spreadsheet** - Pattern analysis over time

See [MAINTENANCE_CARDS_SYSTEM.md](../MAINTENANCE_CARDS_SYSTEM.md) for complete system documentation.

## Current Equipment Coverage

### Transceivers
- ✅ Icom IC-7300 (3 MRCs + encoder failure mode)
- ✅ Yaesu FT-891 (1 MRC - monthly inspection)
- ✅ Xiegu G90 (1 MRC - monthly inspection)
- ✅ (TR)uSDX (1 MRC - monthly inspection, kit-build focused)
- 🚧 Icom IC-705 (in progress)
- 🚧 Elecraft KX3 (in progress)

### Test Equipment
- 🚧 NanoVNA (in progress)
- 🚧 TinySA (in progress)

### Power Systems
- 🚧 LiFePO4 maintenance (in progress)
- 🚧 Solar charge controller maintenance (in progress)

**Legend:**
- ✅ Complete documentation
- 🚧 In progress
- ⚠️ Needs research
- 📝 Needs contributor

## Key Features

### Auto-Calculating Spreadsheet Templates

Import CSV templates into Google Sheets:
- Auto-calculates next due dates based on interval
- Color-coded status (OVERDUE, DUE SOON, OK)
- Mobile access (update from field)
- Pattern analysis (find recurring issues)

See: `/templates/google-sheets/`

### Failure Mode Documentation

Learn from collective experience:
- **IC-7300 Encoder Failure** - 15-20% failure rate over 3-5 years
  - Symptoms: Skipping steps, rough feeling
  - Prevention: Monthly inspection + quarterly Deoxit
  - Repair: Deoxit (temporary) or replacement ($20-30)

More in each equipment's `/failure-modes/` directory.

### Real-World Time Estimates

All MRCs include realistic time estimates from operators:
- **Monthly inspections**: 10-15 minutes
- **Quarterly cleaning**: 20-30 minutes
- **Annual deep maintenance**: 60-90 minutes

Plan your maintenance windows accordingly.

## Statistics

**Total MRCs:** 8
**Equipment Types:** 4 transceivers (IC-7300, FT-891, G90, (TR)uSDX)
**Documented Failure Modes:** 1 (IC-7300 encoder)
**Contributors:** 1 (need more!)

**Monthly maintenance burden:**
- 4 transceivers: ~60 minutes/month (15 min each)
- Add quarterly tasks (IC-7300): ~90 minutes every 3 months
- Add annual tasks (IC-7300): ~240 minutes once per year

**Average: 1-2 hours per month** to maintain 4 transceivers in excellent condition.

## Contributing

We need your experience! See [CONTRIBUTING.md](CONTRIBUTING.md).

**Especially needed:**
- Popular QRP transceivers (KX2, KX3, X6100, QCX)
- VHF/UHF gear (mobiles, handhelds)
- Amplifiers (maintenance procedures)
- Antenna systems (weatherproofing, tower climbing)
- Test equipment (NanoVNA, TinySA, oscilloscopes)

## License

This repository is licensed under [CC BY-SA 4.0](LICENSE).

**You are free to:**
- Share - copy and redistribute
- Adapt - remix and build upon
- Use commercially

**Under these terms:**
- Attribution - give credit
- ShareAlike - distribute derivatives under same license

## Support

- **Issues**: Report problems or suggest equipment
- **Discussions**: Ask questions, share experiences
- **Pull Requests**: Contribute MRCs or improvements

## Related Documentation

- [MAINTENANCE_CARDS_SYSTEM.md](../MAINTENANCE_CARDS_SYSTEM.md) - Complete Navy MRC system
- [MRC_GOOGLE_SHEETS_SETUP.md](../MRC_GOOGLE_SHEETS_SETUP.md) - Spreadsheet setup (15-20 min)
- [PORTABLE_SYSTEMS_README.md](../PORTABLE_SYSTEMS_README.md) - Portable station maintenance

## Acknowledgments

**Inspired by:**
- U.S. Navy OPNAV 4790 Maintenance System
- Industrial preventive maintenance best practices
- Amateur radio community collective knowledge

**Special thanks to:**
- Mervyn Martin (W5EGO) - System design and initial documentation
- All contributors (see CONTRIBUTORS.md)

---

**73 and happy maintaining!**

*"An ounce of prevention is worth a pound of cure." - Benjamin Franklin*

*"Failure points usually imply lack of maintenance." - W5EGO*
